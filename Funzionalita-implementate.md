# Funzionalità implementate

Questa pagina descrive le funzionalità disponibili in *The Descent* dal punto di vista
del giocatore, indicando per ognuna le componenti del progetto coinvolte.

## Esplorazione dell'overworld

Il party si muove su un **livello a griglia** (`Level`, `GameMap`) composto da caselle
calpestabili (`FLOOR`) e muri (`WALL`). Il movimento avviene in tempo reale tramite tastiera:
ad ogni passo, il gioco verifica che la casella di destinazione sia calpestabile prima di
spostare il party. Sulla mappa sono posizionati:

- gli **incontri** (`PlacedEncounter`), associati a una posizione;
- un **mercante** (`NonPlayableCharacter`), che apre la schermata del negozio;
- una casella di **uscita**, che conclude il livello.

Quando il party entra in una casella che contiene un incontro, il gioco passa automaticamente
dalla schermata di esplorazione a quella di combattimento.

## Combattimento a turni

Il cuore del gioco è il combattimento a turni, gestito dalla classe `Encounter`.

- **Ordine dei turni**: determinato dalla statistica di *velocità* dei combattenti e ricalcolato
  a ogni round, così che buff e debuff di velocità abbiano effetto immediato (`TurnQueue`).
- **Azioni del giocatore**: ad ogni turno il personaggio attivo può usare una **mossa** oppure
  un **oggetto** dell'inventario su un bersaglio valido (nemico o alleato, a seconda dell'azione).
- **Nemici controllati dall'IA**: i nemici scelgono automaticamente la loro azione tramite una
  strategia di intelligenza artificiale (`IEnemyAi` / `SimpleEnemyAi`), che attualmente prende di
  mira l'avversario con meno punti vita.
- **Fine del combattimento**: l'incontro termina quando tutti i nemici sono stati sconfitti (vittoria)
  oppure quando l'intero party viene messo fuori combattimento (sconfitta). In caso di vittoria
  l'incontro viene rimosso dal livello e il party riceve le ricompense; in caso di sconfitta il
  party torna alla mappa con i punti vita ripristinati e l'incontro resta disponibile, così può
  essere riaffrontato da capo.
- **Log di combattimento**: ogni azione produce una voce di log leggibile (`CombatLogEntry`) con
  attaccante, mossa, bersaglio, danni inflitti ed effetti applicati.

## Mosse ed effetti

Ogni personaggio dispone di un insieme di **mosse**. Sono presenti più tipologie, che scalano il
danno su statistiche diverse:

| Tipo di mossa | Statistica di scaling | Esempio |
|---|---|---|
| Fisica (`PhysicalMove`) | Forza | Slash, Bite |
| Magica (`MagicMove`) | Intelligenza | Fireball, Spark |
| A distanza (`RangedMove`) | Velocità | Arrow Shot |
| Solo effetto (`EffectOnlyMove`) | (nessun danno) | Iron Skin |

Le mosse possono inoltre applicare **effetti di stato** (`IEffect`):

- **Modificatori di statistica** (`StatModifier`): buff/debuff temporanei (es. +difesa per N turni);
- **Danno nel tempo** (`DamageOverTime`): infligge danno ad ogni turno per una durata (es. sanguinamento);
- **Cura** (`HealEffect`): ripristino istantaneo di punti vita, tipicamente usato dagli oggetti.

## Inventario e oggetti

Il party possiede un **inventario** condiviso (`Inventory`) che contiene gli oggetti consumabili
(`Item`) con la relativa quantità. Un oggetto, una volta usato in combattimento, applica i propri
effetti a un bersaglio e viene consumato (la quantità diminuisce). Gli oggetti riutilizzano lo
stesso meccanismo degli effetti delle mosse (es. una pozione contiene un `HealEffect`).

## Negozio / mercante

Raggiungendo il mercante sulla mappa si apre la schermata del negozio (`ShopView`), dove è
possibile prendere oggetti da un catalogo definito all'avvio dell'applicazione. Gli oggetti
acquisiti vengono aggiunti all'inventario del party.

Nella release attuale il mercante consegna gli oggetti senza un sistema di valuta: l'architettura
è però predisposta per introdurre prezzi e un saldo del party con modifiche localizzate, come
descritto nella pagina [Estendibilità](Estendibilita).

## Progressione dei personaggi

Superando un incontro il party riceve **punti esperienza** (`xpReward`). L'esperienza viene
distribuita ai membri del party; al raggiungimento della soglia necessaria, un personaggio
**sale di livello** (`PlayableCharacter`), aumentando le proprie statistiche secondo una
crescita predefinita e recuperando punti vita. Gli eventuali passaggi di livello vengono
segnalati al termine del combattimento.

## Salvataggio e caricamento

La partita può essere **salvata** in qualsiasi momento durante l'esplorazione (tasto **K**).
Lo stato dinamico (membri del party con livello/esperienza/HP/statistiche, posizione sulla mappa,
incontri ancora da affrontare) viene serializzato su file JSON. All'avvio, se è presente un
salvataggio, lo stato viene **ricaricato** e sovrapposto al livello. I dettagli sono descritti
nella pagina [Dati e persistenza](Dati-e-persistenza).

## Fine del livello

Quando il party raggiunge la casella di uscita, a condizione che tutti gli incontri siano stati superati, 
il livello si conclude e viene mostrata una schermata di fine partita (`EndGameView`).

## Interfaccia grafica

L'intera esperienza è fruibile tramite **interfaccia grafica JavaFX**, organizzata in schermate
distinte (esplorazione, combattimento, negozio, fine partita) gestite secondo il pattern
Model–View–Controller. Il dettaglio è nella pagina
[Architettura e responsabilità](Architettura-e-responsabilita).
