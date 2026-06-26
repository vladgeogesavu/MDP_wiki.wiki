# Estendibilità

Questa pagina raccoglie i principali **punti di estensione** del progetto, indicando per ognuno
cosa si toccherebbe e perché il resto del codice resta intatto.

## Aggiungere un nuovo tipo di mossa

Le mosse sono una gerarchia con la logica comune nella classe astratta `AbstractDamageMove`; ogni
sottoclasse definisce soltanto su quale statistica scala il danno (`scalingStat`). Per aggiungere
una nuova mossa che infligge danno basta una nuova sottoclasse:

```java
public class TrueDamageMove extends AbstractDamageMove {
    public TrueDamageMove(String name, int baseDamage) { super(name, baseDamage); }
    @Override
    protected int scalingStat(CombatStats casterStats) { return 0; } // danno puro
}
```

Nessuna modifica a `Encounter`, ai personaggi o alla UI: il combattimento conosce solo
l'interfaccia `IMove`. Questo è un esempio diretto del principio Open/Closed.

## Aggiungere un nuovo effetto di stato

Gli effetti di stato a durata derivano da `StatusEffect`, che possiede l'unica logica di
durata/scadenza. Una nuova sottoclasse ridefinisce solo l'hook che le serve: `onTick` per un
effetto attivo a ogni turno, `contributionTo` per un modificatore di statistica. Ad esempio un
effetto di rigenerazione (cura nel tempo):

```java
public class RegenOverTime extends StatusEffect {
    private final int amount;
    public RegenOverTime(int amount, int duration) { super(duration); this.amount = amount; }
    @Override public void onTick(CombatCharacter target) { target.heal(amount); }
    @Override public String describe() { return "+" + amount + " HP/turno"; }
}
```

`CombatCharacter` e `CombatStats` lo gestiscono senza modifiche, perché lavorano sull'astrazione
`StatusEffect`/`IEffect`.

## Aggiungere personaggi o nemici

Personaggi giocabili e nemici sono definiti tramite enumerazioni-template (`PlayableTemplate`,
`EnemyTemplate`) che raccolgono statistiche, crescita e mosse. Aggiungere un nuovo archetipo
significa aggiungere una voce all'enum, senza scrivere nuove classi:

```java
PALADIN("Paladin", new Stats(35, 9, 4, 2, 4), new Stats(8, 2, 2, 1, 1),
        List.of(new PhysicalMove("Smite", 6)));
```

## Sostituire la strategia dei nemici (IA)

La scelta dell'azione dei nemici è dietro l'interfaccia `IEnemyAi`, con un'unica implementazione
attuale (`SimpleEnemyAi`, che colpisce l'avversario più debole). Una nuova strategia (ad esempio
che dia priorità alle cure quando un alleato è in difficoltà, o che scelga la mossa più efficace)
è semplicemente un'altra implementazione di `IEnemyAi`, iniettata nel composition root. L'`Encounter`
non cambia.

## Sostituire o aggiungere un meccanismo di persistenza

Il salvataggio è dietro l'interfaccia `GameRepository`; l'implementazione attuale (`JsonGameRepository`)
usa un file JSON. Per una versione mobile o web basterebbe fornire un'altra implementazione
(database locale, storage del dispositivo, server remoto) e iniettarla in `GameApplication`. Il
resto del codice, che dipende solo dall'astrazione, non se ne accorge. Vedi
[Dati e persistenza](Dati-e-persistenza).

## Cambiare tecnologia di interfaccia (desktop → mobile → web)

Il livello `model` non dipende da JavaFX: contiene solo regole di gioco in puro Java. Tutta la
parte grafica è confinata nel package `ui`. Portare il gioco su una tecnologia diversa (un'app
mobile, una web app) significa **riscrivere il solo package `ui`** contro lo stesso model, senza
toccare la logica di combattimento, di mondo o di persistenza. È la ragione principale della
separazione netta descritta in [Architettura e responsabilità](Architettura-e-responsabilita).

## Caso guida: introdurre un sistema di valuta nel negozio

A differenza dei punti precedenti — dove si aggiunge una classe senza modificarne altre
(Open/Closed) — introdurre la valuta richiede di *modificare* alcune classi esistenti. È comunque
un buon esempio di estendibilità perché le modifiche restano **poche e localizzate**, concentrate
dove il nuovo concetto si innesta.

Nella release attuale il mercante consegna gli oggetti gratuitamente. I passi sarebbero:

1. aggiungere un saldo (es. `gold`) al `Party`, con metodi per aggiungerlo e spenderlo;
2. associare un prezzo agli oggetti acquistabili — aggiungendo un campo `price` all'`Item`, oppure
   introducendo un piccolo tipo `ShopEntry(Item, int price)` che tiene il prezzo fuori dal dominio
   dell'oggetto;
3. far sì che `ShopView`, prima di chiamare `Inventory.add`, verifichi e scali il saldo del party;
4. (opzionale) far assegnare agli incontri una ricompensa in valuta, accanto a quella in esperienza.

Nessuna di queste modifiche tocca il combattimento, gli effetti o la persistenza del resto del
dominio: la valuta entrerebbe come una preoccupazione aggiuntiva e isolata. Le ricompense degli
incontri, inoltre, passano già da un unico punto (`Encounter.grantRewards`), che sarebbe il posto
naturale dove aggiungere l'assegnazione di valuta.

## Mosse acquisibili e confine della persistenza

Oggi le mosse di un personaggio sono **statiche**: ogni personaggio nasce con le mosse del proprio
template e non cambiano mai. È per questo che non vengono salvate — in caricamento il personaggio
viene ricostruito dal template (mosse incluse) e su di esso si sovrappone solo lo stato dinamico
(livello, esperienza, HP, statistiche). Le mosse "tornano da sole".

Se si introducesse la possibilità di **acquisire nuove mosse** durante il gioco (imparandole salendo
di livello, o comprandole), il set di mosse diventerebbe **stato dinamico**: due personaggi dello
stesso template potrebbero averne di diversi, e la ricostruzione dal solo template non basterebbe
più. Bisognerebbe quindi salvarlo.

La soluzione coerente con l'impostazione attuale è **non serializzare gli oggetti-mossa** (che sono
comportamento, non dati), ma serializzare i loro **identificatori** e ricostruire le istanze in
caricamento da un **registro/catalogo di mosse** indicizzato per id:

- nel salvataggio, ogni membro porterebbe una lista di id di mossa (es. `["SLASH", "FIREBALL"]`);
- in caricamento, un registro tradurrebbe ciascun id nella corrispondente istanza `IMove`.

È lo stesso principio già usato per il livello (si salva *quali* incontri restano, non *come*
funzionano): si salva il "cosa", si ricostruisce il "come" da una sorgente nota. L'unica aggiunta
sarebbe il registro delle mosse, che oggi non esiste perché le mosse sono create direttamente nei
template. Questo mostra dove passa il confine tra stato statico e dinamico nella
[persistenza](Dati-e-persistenza), e come spostarlo in modo controllato.

## Altri punti di estensione

- **Più livelli**: oggi esiste un solo livello demo costruito da `DemoLevelFactory`. La struttura
  (`Level`, `GameMap`, `PlacedEncounter`) supporta più livelli; servirebbe una sorgente di livelli
  (altre factory o il caricamento di mappe da file) e la gestione del passaggio da un livello al
  successivo.
- **Nuovi tipi di oggetto**: `Item` riusa il meccanismo degli `IEffect`, quindi nuovi oggetti
  (es. una bomba che infligge danno, un antidoto) si ottengono combinando effetti esistenti o
  nuovi, senza modificare l'inventario o il combattimento.
