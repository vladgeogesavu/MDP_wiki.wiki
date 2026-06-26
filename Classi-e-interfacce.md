# Classi e interfacce

Questa pagina elenca le classi e le interfacce sviluppate, raggruppate per package, con la
responsabilità associata a ciascuna. Per la visione d'insieme dei livelli e del flusso di
controllo si veda [Architettura e responsabilità](Architettura-e-responsabilita).

## Interfacce e astrazioni (`interfaces`)

Sono le astrazioni su cui si regge il disaccoppiamento del dominio: definiscono *cosa* fa qualcosa,
lasciando alle implementazioni il *come*.

| Interfaccia | Responsabilità |
|---|---|
| `IDamageable` | Qualcosa che ha punti vita e può subire danno: espone HP correnti, se è morto, e `takeDamage`. È il contratto minimo per essere bersaglio di un attacco. |
| `IMove` | Una mossa utilizzabile in combattimento: ha un nome, sa eseguire il proprio attacco su un `IDamageable` date le statistiche di chi la lancia, e può portare con sé degli effetti. Estende `ITargetable`. |
| `IEffect` | Un effetto applicabile a un personaggio (da una mossa o da un oggetto). Sa come incorporarsi nel bersaglio (`applyTo`) e descriversi (`describe`). |
| `IEnemyAi` | Una strategia di scelta dell'azione per i personaggi controllati dal computer: dato l'attore e gli avversari vivi, restituisce l'azione da eseguire. |
| `ITargetable` | Qualcosa che, in combattimento, ha una regola di bersaglio (alleati o avversari). Implementata sia dalle mosse sia dagli oggetti, così l'`Encounter` ne calcola i bersagli validi in modo uniforme. |

## Dominio – combattimento e personaggi (`model`)

| Classe | Responsabilità |
|---|---|
| `Encounter` | Orchestratore di un incontro di combattimento: calcola i bersagli validi, valida e applica le azioni (mosse e oggetti), fa avanzare i turni, determina vittoria/sconfitta e assegna le ricompense. È il punto di accesso della UI alla logica di combattimento. |
| `TurnQueue` | Ordina i combattenti per velocità e scandisce i turni round per round, ricalcolando l'ordine ad ogni round. Dice solo *chi agisce ora*, senza conoscere il concetto di squadra. |
| `CombatCharacter` | Personaggio in combattimento: nome, HP correnti, statistiche base, mosse ed effetti di stato attivi. Gestisce danno, cura, applicazione e scadenza degli effetti. Implementa `IDamageable`. |
| `PlayableCharacter` | Personaggio giocabile: aggiunge a `CombatCharacter` il livello, l'esperienza, la crescita per livello e la logica di passaggio di livello. Sa ripristinarsi da uno stato salvato. |
| `EnemyCharacter` | Personaggio nemico: aggiunge una posizione sulla mappa e dichiara di essere controllato dall'IA. |
| `Party` | Il gruppo di personaggi giocabili: ne espone i membri, l'inventario condiviso e la posizione corrente; distribuisce l'esperienza e segnala se è stato interamente sconfitto. |
| `Stats` | Insieme immutabile delle statistiche base di un personaggio (HP massimi, forza, difesa, intelligenza, velocità). |
| `CombatStats` | Vista calcolata delle statistiche effettive in combattimento: somma alle statistiche base i contributi degli effetti di stato attivi. Non ha stato proprio, è ricreata ad ogni lettura. |
| `Stat` | Enumerazione delle statistiche modificabili da buff/debuff (forza, difesa, intelligenza, velocità). |
| `CombatAction` | Coppia immutabile (mossa, bersaglio) che rappresenta l'azione scelta — usata in particolare dall'IA. |
| `CombatLogEntry` | Resoconto immutabile di una singola azione (attaccante, mossa, bersaglio, danni, effetti, HP rimasti); sa descriversi come testo per il log. |
| `Position` | Coordinata (x, y) immutabile usata per il posizionamento sulla mappa; con uguaglianza per valore. |
| `NonPlayableCharacter` | Personaggio non giocante con nome e posizione (usato per il mercante). |

## Dominio – mosse (`model.move`)

Gerarchia che applica il pattern *Template Method*: la classe astratta concentra la logica comune,
le sottoclassi scelgono solo su quale statistica scala il danno.

| Classe | Responsabilità |
|---|---|
| `AbstractDamageMove` | Base astratta delle mosse che infliggono danno: gestisce nome, danno base ed effetti; calcola il danno totale come danno base più un contributo che le sottoclassi definiscono (`scalingStat`). |
| `PhysicalMove` | Mossa fisica: il danno scala sulla forza. |
| `MagicMove` | Mossa magica: il danno scala sull'intelligenza. |
| `RangedMove` | Mossa a distanza: il danno scala sulla velocità. |
| `EffectOnlyMove` | Mossa senza danno che esiste solo per applicare effetti di stato (es. un buff difensivo su un alleato). |

## Dominio – effetti (`model.effect`)

| Classe | Responsabilità |
|---|---|
| `StatusEffect` | Base astratta degli effetti di stato a durata: possiede l'unica logica di durata/scadenza; le sottoclassi scelgono il proprio comportamento ridefinendo solo l'hook che serve (`onTick` o `contributionTo`). |
| `StatModifier` | Buff/debuff a durata: finché è attivo aggiunge un valore a una statistica. |
| `DamageOverTime` | Effetto che infligge danno a ogni turno per una certa durata (es. sanguinamento). |
| `HealEffect` | Effetto di cura istantaneo: ripristina HP nel momento in cui viene applicato e finisce lì (non è un effetto di stato a durata). |

## Dominio – mondo (`model.world`)

| Classe | Responsabilità |
|---|---|
| `Level` | Un livello giocabile: tiene insieme mappa, party, incontri posizionati, mercante e uscita; muove il party validando le caselle e risponde alle interrogazioni su cosa si trova in una data posizione. |
| `GameMap` | La griglia di caselle del livello: espone dimensioni, tipo di una casella e se è calpestabile. |
| `TileType` | Enumerazione dei tipi di casella (pavimento, muro). |
| `Direction` | Enumerazione delle direzioni di movimento, ciascuna con il proprio scostamento (dx, dy). |
| `PlacedEncounter` | Record che associa a una posizione l'insieme di nemici di un incontro e la relativa ricompensa in esperienza. |

## Dominio – oggetti (`model.item`)

| Classe | Responsabilità |
|---|---|
| `Item` | Oggetto consumabile: applica i propri effetti a un bersaglio quando usato, riusando il meccanismo degli `IEffect`. Implementa `ITargetable`. |
| `Inventory` | Inventario del party: tiene gli oggetti con la rispettiva quantità, permette di aggiungerli, consumarli e contarli. |

## Intelligenza artificiale (`ai`)

| Classe | Responsabilità |
|---|---|
| `SimpleEnemyAi` | Implementazione di `IEnemyAi`: sceglie come bersaglio l'avversario con meno punti vita e usa la prima mossa disponibile. |

## Costruzione degli oggetti di gioco (`factory`)

| Classe | Responsabilità |
|---|---|
| `PlayableTemplate` | Enumerazione di archetipi di personaggio giocabile (statistiche, crescita, mosse); crea istanze di `PlayableCharacter`. |
| `EnemyTemplate` | Enumerazione di archetipi di nemico; crea istanze di `EnemyCharacter` a una data posizione. |
| `DemoLevelFactory` | Costruisce il livello demo completo: mappa, party, incontri posizionati, mercante e uscita. |
| `DemoEncounterFactory` | Costruisce un incontro di combattimento isolato (utile per test/dimostrazione). |

## Persistenza (`persistence`)

Descritta in dettaglio nella pagina [Dati e persistenza](Dati-e-persistenza).

| Classe / Interfaccia | Responsabilità |
|---|---|
| `GameRepository` | Astrazione della persistenza: salva e carica uno stato di partita senza esporre il meccanismo concreto. |
| `JsonGameRepository` | Implementazione che persiste lo stato su file JSON tramite Gson. |
| `GameState` | Record immutabile che fotografa lo stato dinamico della partita (party, posizione, incontri rimanenti). |
| `GameStateMapper` | Converte tra il dominio (`Level`) e la fotografia serializzabile (`GameState`), in entrambe le direzioni. |

## Interfaccia grafica (`ui`)

Descritta in dettaglio nella pagina [Architettura e responsabilità](Architettura-e-responsabilita).

| Classe | Responsabilità |
|---|---|
| `GameApplication` | Classe `Application` di JavaFX e composition root: assembla le dipendenze concrete e avvia il gioco. |
| `GameController` | Regista delle schermate: gestisce le transizioni tra esplorazione, combattimento, negozio e fine partita. |
| `OverworldController` | Game loop dell'esplorazione: legge l'input da tastiera, muove il party e notifica gli eventi (incontro, mercante, uscita, salvataggio). |
| `OverworldView` | Disegna la mappa del livello e le entità su un canvas. |
| `CombatController` | Gestisce l'interazione di combattimento: selezione di mosse/oggetti e bersagli, esecuzione dei turni IA, aggiornamento della vista e delle ricompense. |
| `CombatantView` | Riquadro di un singolo combattente: nome, HP, statistiche e stato di selezione/attività. |
| `ShopView` | Schermata del negozio: mostra il catalogo e aggiorna l'inventario del party. |
| `EndGameView` | Schermata di fine livello mostrata al raggiungimento dell'uscita. |

## Package radice (`it.unicam.cs.mpgc.rpg126332`)

| Classe | Responsabilità |
|---|---|
| `Launcher` | Punto di ingresso dell'applicazione che avvia `GameApplication`. |
