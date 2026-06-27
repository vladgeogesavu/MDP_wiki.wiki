# The Descent

**The Descent** è un gioco di ruolo (RPG) a turni in stile *dungeon-crawler*, sviluppato in Java
come progetto per il corso di Metodologie di Programmazione.

Il giocatore controlla un gruppo di personaggi (*party*) che esplora un livello a griglia,
affronta incontri con i nemici in combattimenti a turni, ottiene punti esperienza, sale di livello
e può acquistare oggetti da un mercante. La partita può essere salvata e ripresa in un secondo momento.

## Loop di gioco

```
Esplorazione (overworld)  →  Incontro  →  Combattimento a turni  →  Ricompensa (XP / level-up)
        ↑                                                                      │
        └──────────────────────────────────────────────────────────────────────┘
                                  →  Uscita dal livello (endgame)
```

Durante l'esplorazione il party si muove sulla mappa: entrando in una casella con un incontro,
si avvia un combattimento a turni. In caso di vittoria, il party riceve esperienza (con eventuale
passaggio di livello) e torna a esplorare. Un mercante permette di acquistare oggetti consumabili;
una casella di uscita conclude il livello.

## Caratteristiche principali

- Esplorazione di un livello su mappa a griglia con caselle calpestabili e muri
- Combattimento a turni con ordine determinato dalla velocità dei personaggi
- Mosse di tipo diverso (fisiche, magiche, a distanza) ed effetti di stato (buff/debuff, danno nel tempo, cura)
- Inventario e oggetti consumabili acquistabili da un mercante
- Progressione dei personaggi tramite esperienza e passaggio di livello
- Salvataggio e caricamento della partita su file

## Stack tecnologico

| Ambito | Tecnologia |
|---|---|
| Linguaggio | Java |
| Interfaccia grafica | JavaFX (`javafx.controls`, `javafx.fxml`) |
| Persistenza | JSON tramite la libreria Gson |
| Build & esecuzione | Gradle (`build.gradle.kts`) |
| Test | JUnit 5 |

Tutte le classi appartengono al package `it.unicam.cs.mpgc.rpg126332`.

## Come eseguire

Due soli comandi sono sufficienti per compilare ed eseguire il progetto:

```bash
./gradlew build
./gradlew run
```

### Comandi di gioco

- **Frecce direzionali / WASD**: movimento del party sulla mappa
- **K**: salvataggio della partita

## Indice della Wiki

- [Requisiti e traccia](Requisiti-e-traccia)
- [Funzionalità implementate](Funzionalita-implementate)
- [Architettura e responsabilità](Architettura-e-responsabilita)
- [Classi e interfacce](Classi-e-interfacce)
- [Interfaccia grafica](Interfaccia-grafica)
- [Dati e persistenza](Dati-e-persistenza)
- [Principi SOLID](Principi-SOLID)
- [Estendibilità](Estendibilita)
- [Problemi e soluzioni](Problemi-e-soluzioni)
- [Miglioramenti futuri](Miglioramenti-futuri)
- [Strumenti e metodologie](Strumenti-e-metodologie)
- [Dichiarazione sull'uso di strumenti di AI](Uso-AI)
