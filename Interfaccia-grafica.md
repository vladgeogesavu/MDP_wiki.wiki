# Interfaccia grafica

L'applicazione fornisce un'interfaccia grafica realizzata con **JavaFX**, che dà accesso a tutte le
funzionalità del gioco. Questa pagina descrive le schermate, le viste e i controller e il modo in
cui vengono gestiti gli eventi. L'inquadramento architetturale (pattern MVC, composition root) è
nella pagina [Architettura e responsabilità](Architettura-e-responsabilita).

## Schermate

L'interfaccia è organizzata in schermate distinte, ciascuna mostrata nella stessa finestra al
momento opportuno:

| Schermata | Vista | Quando appare |
|---|---|---|
| Esplorazione (overworld) | `OverworldView` | All'avvio e dopo ogni transizione, per muoversi nel livello |
| Combattimento | `combat-view.fxml` + `CombatController` | All'ingresso in una casella con un incontro |
| Negozio | `ShopView` | Raggiungendo il mercante |
| Fine livello | `EndGameView` | Raggiungendo la casella di uscita |

Le transizioni tra schermate sono coordinate dal `GameController`, che cambia la scena della
finestra in base agli eventi di gioco.

## Viste e controller

L'interfaccia separa le **viste** (disegno e raccolta dell'input) dai **controller** (coordinamento
con il model). Le viste sono passive: vengono aggiornate dai controller dopo ogni modifica al model.

### Esplorazione

- **`OverworldView`** estende un `Canvas` JavaFX e disegna il livello, con il terreno (pavimento/muri) e
  le entità (party, incontri, mercante, uscita) rappresentate da marcatori colorati. Espone un metodo `render()`
  che ridisegna l'intera scena.
- **`OverworldController`** gestisce il movimento. Usa un `AnimationTimer` (game loop) che, a
  intervalli regolari, legge i tasti premuti e muove il party nella direzione richiesta, ridisegnando
  la vista. Quando il party arriva su un incontro, sul mercante o sull'uscita, ferma il loop e
  notifica l'evento al `GameController` tramite *callback*.

### Combattimento

- La schermata di combattimento è l'unica definita in modo **dichiarativo** con un file **FXML**
  (`combat-view.fxml`): il layout (riquadri del party, dei nemici, area del log, bottoni) è descritto
  nel file e collegato al controller tramite annotazioni `@FXML`.
- **`CombatController`** gestisce l'interazione a turni: costruisce i riquadri dei combattenti
  (`CombatantView`), mostra i bottoni delle mosse e dell'uso oggetti per il personaggio di turno,
  raccoglie la scelta di mossa/oggetto e di bersaglio, e chiede all'`Encounter` di eseguire l'azione.
  Dopo ogni azione aggiorna le viste e fa giocare automaticamente i turni dei nemici (con una breve
  pausa per leggibilità).
- **`CombatantView`** è il riquadro di un singolo combattente: mostra nome e HP, evidenzia chi è di
  turno o selezionabile come bersaglio, e mostra le statistiche effettive in un tooltip.

### Negozio e fine partita

- **`ShopView`** mostra il catalogo del mercante con un bottone per ciascun oggetto e aggiorna a
  schermo lo stato dell'inventario del party.
- **`EndGameView`** mostra l'esito al raggiungimento dell'uscita (livello completato oppure presenza
  di nemici non ancora sconfitti).

## Gestione degli eventi

L'interfaccia gestisce due tipi di interazione, con due meccanismi diversi e adatti a ciascuno:

- **Input continuo (esplorazione)**: nell'overworld il movimento richiede di reagire in base ai tasti premuti.
  Si usa quindi un `AnimationTimer` che ad ogni frame consulta l'insieme dei tasti
  attualmente premuti (popolato dai gestori `setOnKeyPressed`/`setOnKeyReleased`) e muove il party a
  cadenza regolare. Il salvataggio (tasto **K**) è invece gestito come azione discreta, fuori dal
  loop.
- **Input discreto (combattimento, negozio)**: qui l'interazione è "a scatti" (scegli una mossa, poi
  un bersaglio), quindi si usano i normali gestori di evento dei bottoni e dei riquadri
  (`setOnAction`, `setOnMouseClicked`). Le pause tra i turni dei nemici sono ottenute con una
  `PauseTransition`, così l'utente può seguire l'evolversi del combattimento.

## Transizioni tra schermate

Il `GameController` fa da regista: mantiene la scena dell'esplorazione e, alla ricezione di un
evento (incontro, mercante, uscita), costruisce la schermata corrispondente e la imposta nella
finestra; al termine (es. fine combattimento) ripristina l'esplorazione. In questo modo le singole
viste e i loro controller non hanno bisogno di conoscersi tra loro: comunicano solo con il
`GameController` tramite callback.
