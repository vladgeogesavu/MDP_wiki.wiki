# Architettura e responsabilità

Questa pagina descrive come è organizzato il progetto: la suddivisione in package, la
separazione delle responsabilità tra i diversi livelli e il flusso di controllo dell'applicazione.
Il dettaglio classe per classe è nella pagina [Classi e interfacce](Classi-e-interfacce).

## Principio guida: dominio indipendente dall'interfaccia

La scelta architetturale di fondo è la **separazione netta tra la logica di gioco (model) e
l'interfaccia grafica (ui)**. Le classi del model rappresentano le regole del gioco (combattimento, 
statistiche, effetti, mappa) in puro Java e non hanno alcuna dipendenza verso controller e view. 
L'interfaccia grafica osserva e comanda il model, ma il model non conosce l'interfaccia.

Questa separazione è il motivo per cui il progetto è predisposto alle future estensioni richieste
dalla consegna (uso su desktop, mobile, web): per cambiare tecnologia di presentazione si
riscrive il solo package `ui`, lasciando intatto tutto il resto. Lo stesso vale per la
persistenza, isolata dietro un'interfaccia.

## Organizzazione in package

Tutte le classi appartengono al package radice `it.unicam.cs.mpgc.rpg126332`, suddiviso come segue.

| Package | Responsabilità |
|---|---|
| `model` | Stato e regole di gioco: personaggi, statistiche, combattimento, turni. Cuore del dominio. |
| `model.move` | Le mosse (gerarchia di tipi di attacco). |
| `model.effect` | Gli effetti di stato applicabili ai personaggi (buff/debuff, danno nel tempo, cura). |
| `model.world` | Mondo di gioco: mappa, livello, caselle, direzioni, incontri posizionati. |
| `model.item` | Oggetti consumabili e inventario del party. |
| `interfaces` | Le astrazioni (interfacce) su cui si basa il disaccoppiamento del dominio. |
| `ai` | Strategie di intelligenza artificiale per i nemici. |
| `factory` | Costruzione degli oggetti di gioco (personaggi, nemici, livello demo) a partire da template. |
| `persistence` | Salvataggio e caricamento dello stato della partita. |
| `ui` | Interfaccia grafica JavaFX: viste e controller delle varie schermate. |

La direzione delle dipendenze va **dall'esterno verso il dominio**: `ui`, `persistence`, `factory`
e `ai` dipendono dal `model` e dalle `interfaces`, mai il contrario. Il `model` non dipende da
nessuno degli altri package applicativi.

## Il livello model

Il `model` contiene tutta la logica indipendente dalla presentazione. Alcuni punti chiave del
disegno:

- **`Encounter` come orchestratore del combattimento**: è la classe che coordina un incontro.
  Sa quali sono i bersagli validi di un'azione, valida le azioni richieste, le applica, fa
  avanzare i turni e assegna le ricompense. È il principale punto di accesso del livello `ui` alla
  logica di combattimento: il controller non manipola direttamente i personaggi, ma chiede
  all'`Encounter` di eseguire azioni e ne riceve un esito (`CombatLogEntry`).
- **`TurnQueue` separata dalla nozione di squadra**: la coda dei turni sa solo *chi agisce ora*,
  ordinando i combattenti per velocità e ricalcolando l'ordine ad ogni round. Non conosce il
  concetto di "alleato/nemico": la regola di fine combattimento vive in `Encounter`. Questa
  separazione tiene ciascuna classe focalizzata su una sola responsabilità.
- **`CombatStats` come vista calcolata**: le statistiche effettive in combattimento non sono uno
  stato memorizzato e tenuto sincronizzato, ma una *vista* ricalcolata ad ogni lettura sommando
  alle statistiche base i contributi degli effetti attivi. Questo elimina il rischio di stati
  incoerenti (niente da risincronizzare quando un buff scade o un personaggio sale di livello).
- **Doppio dispatch per gli effetti**: un `IEffect` sa come "incorporarsi" nel bersaglio
  (`applyTo`), invece di lasciare al chiamante il compito di distinguere tra effetto istantaneo
  ed effetto di stato. La logica di applicazione vive nell'effetto, non in chi lo applica.

## Il livello ui (Model–View–Controller)

L'interfaccia grafica segue il pattern **MVC con View passiva**, con la separazione tra **viste** (rendering e
input) e **controller** (coordinamento col model):

- **Viste**: `OverworldView` (canvas della mappa), `CombatantView` (riquadro di un combattente),
  `ShopView`, `EndGameView`. Si occupano solo di disegnare lo stato e raccogliere input
  dell'utente. La schermata di combattimento è definita in modo dichiarativo con un file
  **FXML** (`combat-view.fxml`).
- **Controller**: `OverworldController` (game loop dell'esplorazione e input da tastiera),
  `CombatController` (interazione di combattimento), e `GameController` come regista d'insieme.

Le **View sono passive**: non osservano il model, ma vengono aggiornate dai Controller, che dopo
ogni modifica al model invocano esplicitamente il refresh della vista (es. `CombatController`
chiama `refreshView()` dopo ogni azione). Si è scelto deliberatamente di **non introdurre il
pattern Observer**: questo mantiene il model completamente indipendente da JavaFX (non deve
conoscere né gestire osservatori), che è l'obiettivo prioritario di estendibilità multi-piattaforma
del progetto. Il prezzo è un aggiornamento esplicito della UI nei Controller, costo basso e ben
localizzato dato che in un gioco a turni i cambiamenti avvengono in momenti discreti.

### GameController come regista delle schermate

`GameController` è responsabile delle **transizioni tra schermate**: parte dall'esplorazione e,
in base agli eventi che riceve dall'`OverworldController` (incontro, mercante, uscita, salvataggio),
costruisce e mostra la schermata adeguata (combattimento, negozio, fine partita), per poi tornare
all'overworld. L'`OverworldController` non sa nulla di queste schermate: notifica gli eventi
tramite *callback* (`Consumer`/`Runnable`) passate dal `GameController`. In questo modo il
controller dell'esplorazione resta disaccoppiato dal resto dell'interfaccia.

## Composition root: GameApplication

`GameApplication` (la classe `Application` di JavaFX) è il **composition root**: il punto unico in
cui le scelte concrete del gioco vengono assemblate. Qui vengono creati:

- il repository di persistenza concreto (`JsonGameRepository` su file `savegame.json`);
- il livello di gioco tramite la `DemoLevelFactory`, con l'eventuale stato salvato sovrapposto;
- il catalogo del negozio e la strategia di IA dei nemici;
- il `GameController`, a cui vengono iniettate tutte queste dipendenze.

Concentrare qui le scelte concrete significa che il resto del codice lavora su astrazioni
(`GameRepository`, `IEnemyAi`, ...): è la realizzazione pratica dell'inversione delle dipendenze.
Il dettaglio dei benefici è ripreso nelle pagine [Principi SOLID](Principi-SOLID) ed
[Estendibilità](Estendibilita).

## Flusso di controllo (avvio → gioco)

1. **Avvio**: `Launcher` lancia `GameApplication`, che assembla le dipendenze e avvia il
   `GameController`.
2. **Caricamento**: se esiste un salvataggio, viene sovrapposto al livello appena costruito.
3. **Esplorazione**: l'`OverworldController` esegue il game loop, muove il party e rileva
   l'arrivo su incontri, mercante o uscita.
4. **Combattimento**: al verificarsi di un incontro, il `GameController` crea un `Encounter` e
   mostra la schermata di combattimento gestita dal `CombatController`, che dialoga col model.
5. **Ricompensa e ritorno**: a vittoria avvenuta vengono assegnate XP/level-up, l'incontro viene
   rimosso dal livello e si torna all'esplorazione.
6. **Salvataggio**: su richiesta dell'utente, lo stato dinamico viene serializzato su file (vedi
   [Dati e persistenza](Dati-e-persistenza)).
