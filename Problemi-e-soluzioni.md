# Problemi e soluzioni

Questa pagina presenta alcuni problemi di progettazione emersi durante lo sviluppo e illustra
le soluzioni adottate, con le rispettive motivazioni.

## Statistiche modificate da buff/debuff senza stati incoerenti

**Problema.** Durante il combattimento, le statistiche di un personaggio possono essere alterate da effetti
temporanei (buff/debuff). Mantenere un secondo insieme di statistiche "correnti", aggiornato a ogni
applicazione e scadenza di effetto, è fragile: è facile dimenticare di risincronizzarlo e ritrovarsi
con valori incoerenti (ad esempio un buff che resta applicato dopo essere scaduto).

**Soluzione.** Le statistiche effettive non vengono memorizzate ma **calcolate al volo**: `CombatStats`
è una vista che, ad ogni lettura, somma alle statistiche base i contributi degli effetti attivi.
Non esiste uno stato da tenere sincronizzato, quindi non può diventare incoerente: quando un effetto
scade ed esce dalla lista, il suo contributo sparisce automaticamente.

## Applicare effetti di tipo diverso in modo uniforme

**Problema.** Una mossa o un oggetto possono applicare effetti molto diversi tra loro: una cura è
istantanea, un veleno agisce per più turni, un buff modifica una statistica finché è attivo. Chi
applica l'effetto non dovrebbe dover distinguere tra questi casi con una catena di controlli di tipo.

**Soluzione.** Si usa il **double dispatch**: ogni effetto sa come incorporarsi nel bersaglio
(`IEffect.applyTo`). Un effetto istantaneo agisce subito, un effetto a durata si registra tra quelli
attivi. Chi applica l'effetto chiama semplicemente `applyTo`, senza conoscere la natura concreta
dell'effetto. Aggiungere un nuovo tipo di effetto non richiede di modificare chi lo applica.

## Ordine dei turni influenzato da buff di velocità

**Problema.** Se l'ordine dei turni fosse calcolato una sola volta a inizio combattimento, un
buff/debuff di velocità applicato durante lo scontro non avrebbe effetto sull'ordine, rendendolo di
fatto inutile.

**Soluzione.** `TurnQueue` **ricalcola l'ordine ad ogni round**, ordinando per velocità i soli
combattenti vivi. Così le variazioni di velocità (e le morti) si riflettono nel round successivo. La
coda, inoltre, non conosce il concetto di squadra: si limita a dire chi agisce ora, lasciando la
condizione di fine combattimento a `Encounter`.

## Cosa salvare nella persistenza

**Problema.** Salvare l'intero stato di gioco significherebbe serializzare anche oggetti con
comportamento (mosse, effetti) e l'intera struttura statica del livello. Risulterebbe complesso, 
fragile e inutilmente pesante.

**Soluzione.** Si salva **solo lo stato dinamico** (statistiche/HP/livello dei membri, posizione,
incontri rimanenti) in un record immutabile (`GameState`); la parte statica viene ricostruita dalla
factory in caricamento e lo stato dinamico vi viene sovrapposto. Il dettaglio è nella pagina
[Dati e persistenza](Dati-e-persistenza).

## Disaccoppiare i controller delle schermate

**Problema.** Le diverse schermate (esplorazione, combattimento, negozio, fine partita) devono
susseguirsi, ma se ciascun controller conoscesse direttamente gli altri si creerebbe un intreccio di
dipendenze difficile da estendere.

**Soluzione.** L'`OverworldController` non conosce le altre schermate: notifica gli eventi (incontro,
mercante, uscita, salvataggio) tramite **callback** (`Consumer`/`Runnable`) passate dal
`GameController`, che è l'unico a coordinare le transizioni. Aggiungere una nuova schermata significa
aggiungere una callback e un metodo nel regista, senza toccare i controller esistenti.

## Limiti noti

- **Abbinamento dei membri per nome in caricamento.** In fase di caricamento i membri del party
  salvati vengono riassociati a quelli ricostruiti dalla factory **per nome**. È una soluzione
  semplice e sufficiente per il gioco attuale, ma due personaggi con lo stesso nome non sarebbero
  distinguibili; un'evoluzione naturale è usare un identificatore univoco.
- **`EnemyCharacter` come specializzazione sottile.** La posizione su mappa di un incontro è gestita
  dal `PlacedEncounter`, non dal singolo nemico, quindi `EnemyCharacter` si distingue da
  `CombatCharacter` solo per il fatto di essere controllato dall'IA (`isAiControlled()`). È mantenuto
  come tipo semantico esplicito, usato nelle firme (`List<EnemyCharacter>` in `Encounter` e
  `PlacedEncounter`); con un'astrazione del controllo degli attori (un'interfaccia `ActionSource`
  per attore) la distinzione IA/umano uscirebbe dalla classe, rendendola un candidato
  all'accorpamento in `CombatCharacter`.
