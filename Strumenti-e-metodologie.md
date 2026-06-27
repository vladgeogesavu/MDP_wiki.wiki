# Strumenti e metodologie

Questa pagina riassume gli strumenti e le metodologie utilizzati nello sviluppo del progetto.

## Linguaggio e librerie

- **Java** — linguaggio di sviluppo; tutte le classi appartengono al package
  `it.unicam.cs.mpgc.rpg126332`.
- **JavaFX** — libreria per l'interfaccia grafica (moduli `javafx.controls` e `javafx.fxml`).
- **Gson** — libreria per la serializzazione/deserializzazione JSON, usata per la persistenza della
  partita.

## Build e esecuzione: Gradle

Il progetto usa **Gradle** per la compilazione, la gestione delle dipendenze e l'esecuzione. 
Sono configurati:

- il plugin `application`, con la classe di avvio (`Launcher`);
- il plugin JavaFX, con i moduli necessari;
- le dipendenze (Gson, JUnit);
- il task di test su piattaforma JUnit 5.

L'intero progetto è scaricabile, compilabile ed eseguibile con due soli comandi:

```bash
./gradlew build
./gradlew run
```

## Versionamento: Git e GitHub

Il progetto è versionato con **Git** e ospitato su **GitHub**. Lo sviluppo è stato organizzato in
**commit incrementali**, ciascuno corrispondente a un passo coerente di avanzamento (ad esempio:
introduzione del sistema di item, persistenza con salvataggio/caricamento, interfaccia
dell'overworld). Questo rende la storia del progetto leggibile e mostra l'evoluzione del lavoro.

La documentazione del progetto è gestita tramite la **Wiki di GitHub** associata al repository, come
richiesto dalla consegna.

## Testing: JUnit 5

La logica di dominio è verificata con test automatici scritti in **JUnit 5**. I test si concentrano
sul `model`, cioè sulla parte di logica indipendente dall'interfaccia grafica, che è quella in cui
la correttezza è più critica e più facilmente verificabile in isolamento.

## Metodologie di progettazione

- **Separazione in layer** con dipendenze rivolte verso il dominio (vedi
  [Architettura e responsabilità](Architettura-e-responsabilita)).
- **Principi SOLID** applicati alle scelte di progetto (vedi [Principi SOLID](Principi-SOLID)).
- **Programmazione verso le interfacce**, per rendere sostituibili i dettagli concreti (persistenza,
  IA, presentazione).
