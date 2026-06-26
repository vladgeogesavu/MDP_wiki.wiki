# Requisiti e traccia

Questa pagina riassume la traccia del progetto e i requisiti richiesti, e indica dove ciascun
requisito è soddisfatto e documentato.

La traccia richiede un applicativo Java che implementi un gioco di ruolo a scelta dello studente,
con interfaccia grafica e persistenza dei dati, e progettato per garantire future estensioni
(uso su più dispositivi, integrazione di nuove funzionalità). Non è richiesto che tutte le
funzionalità siano presenti nella prima release, ma che sia chiaro come integrarle in futuro.

Le tabelle seguenti indicano dove ciascun
requisito è soddisfatto e dove ogni criterio di valutazione è affrontato nella Wiki.

## Requisiti tecnici e dove sono soddisfatti

| Requisito | Come è soddisfatto |
|---|---|
| Package `it.unicam.cs.mpgc.rpg<matricola>` | Tutte le classi sono in `it.unicam.cs.mpgc.rpg126332`. |
| Build ed esecuzione con Gradle | `build.gradle.kts` con plugin `application` e JavaFX; `./gradlew build` e `./gradlew run`. |
| Scaricabile/compilabile/eseguibile ovunque | Gradle wrapper incluso; due comandi sufficienti. |
| Interfaccia grafica | UI in JavaFX (vedi [Interfaccia grafica](Interfaccia-grafica)). |
| Persistenza dei dati | Salvataggio/caricamento su JSON (vedi [Dati e persistenza](Dati-e-persistenza)). |
| Predisposizione a estensioni future | Separazione in livelli e programmazione verso interfacce (vedi [Estendibilità](Estendibilita)). |
| README minimale + dichiarazione uso AI | Presente nel repository del codice. |
| Wiki di documentazione | Questa Wiki. |
| Dichiarazione dettagliata uso di AI | Pagina [Dichiarazione uso AI](Uso-AI). |

## Criteri di valutazione e dove sono affrontati

La consegna indica i criteri di valutazione del progetto. La Wiki li affronta nelle pagine indicate:

| Criterio di valutazione | Pagina di riferimento |
|---|---|
| Definizione delle responsabilità delle classi | [Classi e interfacce](Classi-e-interfacce), [Architettura e responsabilità](Architettura-e-responsabilita) |
| Metodi coerenti con le responsabilità | [Classi e interfacce](Classi-e-interfacce) |
| Principi SOLID rispettati | [Principi SOLID](Principi-SOLID) |
| Estendibilità del progetto | [Estendibilità](Estendibilita) |
| Pulizia e stile del codice | Codice sorgente; scelte descritte in [Architettura e responsabilità](Architettura-e-responsabilita) |
| Efficienza | [Architettura e responsabilità](Architettura-e-responsabilita) (es. statistiche calcolate, niente stato ridondante) |
| Uso di strumenti e metodologie (incl. Git+GitHub) | [Strumenti e metodologie](Strumenti-e-metodologie) |
| Relazione (sotto forma di Wiki) | L'intera Wiki |
