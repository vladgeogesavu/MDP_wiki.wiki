# Dati e persistenza

Questa pagina descrive come è organizzato lo stato della partita e in che modo viene garantita
la persistenza dei dati (salvataggio e caricamento).

## Idea di fondo: separare lo stato statico da quello dinamico

Lo stato di una partita è composto da due parti:

- **Parte statica**: tutto ciò che non cambia durante il gioco e che è già descritto dal codice e
  dai template — la struttura della mappa, le mosse di ogni personaggio, le curve di crescita,
  i nemici di ciascun incontro.
- **Parte dinamica**: ciò che evolve durante la partita — livello/esperienza/HP/statistiche dei
  membri del party, posizione del party sulla mappa, quali incontri sono ancora da affrontare.

La scelta di progetto è **salvare solo la parte dinamica**. La parte statica non viene serializzata:
in fase di caricamento viene **ricostruita dalla factory** (lo stesso livello demo che si crea a
un avvio normale), e su di essa viene **sovrapposto** lo stato dinamico salvato.

Questo ha due vantaggi concreti:

- il file di salvataggio resta **piccolo e leggibile**, contenendo solo l'informazione che cambia;
- non si serializzano comportamenti (le mosse sono oggetti con logica, non dati).

## La fotografia dello stato: `GameState`

`GameState` è un **record immutabile** che rappresenta la "fotografia" dello stato dinamico in un
dato istante. È composto solo da dati semplici (record annidati), pensati per essere serializzati
direttamente:

- `party`: lista di `PartyMemberState` (nome, livello, esperienza, HP corrente, statistiche);
- `partyPosition`: la posizione del party (`PositionState` con x, y);
- `remainingEncounters`: le posizioni degli incontri non ancora affrontati.

Essendo composto da soli record con campi primitivi/stringhe, `GameState` non dipende dal resto del
dominio ed è banale da serializzare in qualunque formato.

## L'astrazione della persistenza: `GameRepository`

Il salvataggio e il caricamento sono nascosti dietro un'interfaccia:

```java
public interface GameRepository {
    void save(GameState state);
    Optional<GameState> load();
}
```

`GameRepository` espone *cosa* si può fare (salvare e caricare uno stato), senza dire *come*. Il
`load()` restituisce un `Optional` per modellare in modo pulito il caso "nessuna partita salvata".

Il resto del codice lavora su questa astrazione, non sull'implementazione concreta: è questo che
rende il meccanismo di storage **sostituibile** (vedi [Estendibilità](Estendibilita)). Per esempio,
per una versione mobile o web basterebbe fornire un'altra implementazione (database, storage del
dispositivo, server remoto) senza toccare il resto dell'applicazione.

## L'implementazione concreta: `JsonGameRepository`

`JsonGameRepository` è l'implementazione attuale: serializza il `GameState` su un **file JSON**
(`savegame.json`) usando la libreria **Gson**.

- `save` scrive il `GameState` come JSON formattato (*pretty printing*) sul file;
- `load` legge il file, se esiste, e lo deserializza in un `GameState`; se il file non esiste
  ritorna `Optional.empty()`.

Poiché `GameState` è fatto solo di record con campi semplici, Gson lo serializza e deserializza
automaticamente, senza bisogno di adattatori personalizzati.

## Il ponte tra dominio e fotografia: `GameStateMapper`

Il dominio (`Level`, `PlayableCharacter`, ...) e la fotografia serializzabile (`GameState`) sono due
rappresentazioni distinte. La conversione tra le due è responsabilità di `GameStateMapper`, che
tiene questa logica **fuori sia dal model sia dal repository**:

- `toState(Level)`: legge il livello corrente e ne costruisce il `GameState` (salvataggio);
- `apply(Level, GameState)`: prende un livello appena ricostruito dalla factory e vi **sovrappone**
  lo stato salvato — ripristina i membri del party (abbinandoli per nome), reimposta la posizione e
  rimuove dal livello gli incontri già affrontati (caricamento).

Da qui una conseguenza importante: il **tipo** del personaggio (con le sue mosse e la crescita per
livello) **non viene salvato**. Quei dati appartengono alla parte statica e vengono ricostruiti
dalla factory all'avvio; il nome del personaggio fa da **chiave di riassociazione** tra il
personaggio ricostruito e lo stato dinamico salvato. Per questo nel JSON non compare alcun
"tipo": ripristinare livello, esperienza, HP e statistiche è sufficiente, perché mosse e crescita
sono già quelle del personaggio creato dalla factory.

## Flusso di salvataggio e caricamento

**Salvataggio** (durante l'esplorazione, tasto **K**):

```
Level  ──GameStateMapper.toState──▶  GameState  ──GameRepository.save──▶  savegame.json
```

**Caricamento** (all'avvio, in `GameApplication`):

```
DemoLevelFactory ▶ Level (statico)
savegame.json ──GameRepository.load──▶ GameState ──GameStateMapper.apply──▶ Level (con stato dinamico ripristinato)
```

All'avvio l'applicazione costruisce sempre il livello dalla factory; se esiste un salvataggio, lo
stato viene caricato e applicato sopra, riportando la partita esattamente al punto in cui era stata
salvata.

## Esempio di file salvato

Il formato è un JSON leggibile, con i soli dati dinamici:

```json
{
  "party": [
    {
      "name": "Gerald",
      "level": 1,
      "currentXp": 0,
      "currentHp": 30,
      "stats": {
        "maxHp": 30,
        "strength": 10,
        "defense": 2,
        "intelligence": 0,
        "speed": 5
      }
    },
    {
      "name": "Ciri",
      "level": 1,
      "currentXp": 0,
      "currentHp": 20,
      "stats": {
        "maxHp": 20,
        "strength": 4,
        "defense": 1,
        "intelligence": 8,
        "speed": 6
      }
    }
  ],
  "partyPosition": {
    "x": 1, "y": 1
  },
  "remainingEncounters": [
    {
      "x": 2, "y": 5
    },
    {
      "x": 13, "y": 8
    }
  ]
}
```
