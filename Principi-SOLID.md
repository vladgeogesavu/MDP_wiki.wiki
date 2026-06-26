# Principi SOLID

Questa pagina raccoglie esempi concreti, presi dal codice del progetto, di come sono stati
applicati i cinque principi SOLID. L'obiettivo non è citare i principi in astratto, ma mostrare
*dove* e *perché* hanno guidato le scelte di progetto.

## S — Single Responsibility Principle

Ogni classe ha una sola ragione per cambiare. Alcuni esempi:

- **`TurnQueue`** si occupa solo dell'ordine dei turni (ordina per velocità, scandisce i round).
  Non conosce il concetto di squadra né la condizione di fine combattimento: quella vive in
  `Encounter`. Se cambiasse la regola dell'ordine dei turni si toccherebbe solo `TurnQueue`.
- **`GameStateMapper`** ha l'unica responsabilità di convertire tra dominio e fotografia
  serializzabile; non salva su disco (lo fa `JsonGameRepository`) e non è logica di gioco (sta
  fuori dal `model`).
- **Viste e controller** sono separati: una `View` disegna e raccoglie input, un `Controller`
  coordina il model. Per esempio `CombatantView` mostra un combattente, `CombatController` decide
  cosa fare delle azioni dell'utente.
- **`CombatLogEntry`** ha la sola responsabilità di rappresentare e descrivere l'esito di un'azione,
  separando la formattazione del log dalla logica di combattimento.

## O — Open/Closed Principle

Le entità sono aperte all'estensione ma chiuse alla modifica: si aggiungono comportamenti con
nuove classi, senza toccare quelle esistenti.

- La gerarchia delle **mosse** (`IMove` / `AbstractDamageMove`): una nuova mossa è una nuova
  sottoclasse che definisce solo `scalingStat`. `Encounter`, che lavora sull'interfaccia `IMove`,
  non cambia.
- La gerarchia degli **effetti** (`IEffect` / `StatusEffect`): un nuovo effetto ridefinisce solo
  l'hook che gli serve (`onTick` o `contributionTo`). `CombatCharacter` e `CombatStats` restano
  invariati.
- Le **strategie di IA** (`IEnemyAi`): una nuova IA è un'altra implementazione, senza modifiche al
  combattimento.

Il dettaglio di questi scenari è nella pagina [Estendibilità](Estendibilita).

## L — Liskov Substitution Principle

Le sottoclassi sono utilizzabili ovunque sia atteso il tipo base, senza sorprese.

- `PhysicalMove`, `MagicMove`, `RangedMove`, `EffectOnlyMove` sono usate uniformemente come `IMove`
  da `Encounter`: ognuna rispetta il contratto (`executeAttack`, `getEffects`) e si differenzia solo
  nel calcolo del danno, senza alterare il comportamento atteso.
- `PlayableCharacter` ed `EnemyCharacter` sono trattati uniformemente come `CombatCharacter` nella
  coda dei turni e nel calcolo dei bersagli; la distinzione (controllo umano vs IA) passa per un
  metodo del tipo base (`isAiControlled`), non per controlli di tipo sparsi.
- `StatModifier` e `DamageOverTime` sono entrambi `StatusEffect` validi: chi li gestisce
  (`CombatCharacter.tickEffects`) non ha bisogno di sapere di quale sottoclasse si tratti.

## I — Interface Segregation Principle

Le interfacce sono piccole e mirate, così chi le implementa non è costretto a dipendere da metodi
che non usa.

- **`IDamageable`** espone solo ciò che serve per essere bersaglio di danno (HP, morte, subire
  danno). Una mossa può colpire qualsiasi `IDamageable` senza dipendere dall'intera classe
  `CombatCharacter`.
- **`ITargetable`** isola la sola regola di bersaglio (alleati/avversari) ed è implementata sia dalle
  mosse sia dagli oggetti: `Encounter` calcola i bersagli validi in modo uniforme senza conoscere il
  tipo concreto.
- **`GameRepository`** espone solo `save` e `load`: il minimo necessario alla persistenza.
- **`IEnemyAi`** espone il solo metodo `chooseAction`.

Le interfacce non accorpano responsabilità eterogenee: ciascuna rappresenta una singola capacità.

## D — Dependency Inversion Principle

I moduli di alto livello non dipendono dai dettagli, ma da astrazioni; i dettagli concreti sono
scelti in un unico punto.

- Il gioco dipende da **`GameRepository`**, non da `JsonGameRepository`: il file JSON è un dettaglio
  sostituibile (database, server, storage mobile).
- Il combattimento dipende da **`IEnemyAi`**, non da `SimpleEnemyAi`.
- Le classi del `model` dipendono dalle astrazioni `IMove`/`IEffect`, non dalle mosse o dagli
  effetti concreti.
- Le scelte concrete sono tutte assemblate nel **composition root** (`GameApplication`), che
  istanzia le implementazioni e le **inietta** tramite costruttore nel `GameController` e, a
  cascata, nel resto del sistema. Il resto del codice riceve le proprie dipendenze invece di
  crearle, e quindi resta agganciato solo alle astrazioni.

Questo è il principio che, più di tutti, rende il progetto predisposto alle estensioni multi-
piattaforma richieste dalla consegna: cambiare un dettaglio (storage, IA, presentazione) significa
fornire un'altra implementazione e iniettarla, senza modificare i moduli che la usano.
