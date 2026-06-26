# Dichiarazione sull'uso di strumenti di AI

Questa pagina dichiara in modo dettagliato se e come sono stati utilizzati strumenti di
intelligenza artificiale nella realizzazione del progetto, e con quale livello di intervento
personale. L'AI è stata usata come **supporto** allo sviluppo e alla comprensione, non come
sostituto del lavoro: tutte le decisioni di progetto sono state prese, comprese e riviste
dall'autore.

## Strumento utilizzato

- **Claude (Anthropic)** — unico strumento di AI impiegato.

Il livello di intervento dell'AI non è stato uniforme: è variato a seconda della parte del
progetto. Le sezioni seguenti lo descrivono area per area, dal contributo minore a quello
maggiore.

## Model — discussione di design e revisione

È la parte realizzata in **maniera più autonoma**. L'AI è stata usata come **interlocutore** per
discutere le scelte di progetto e confrontare le alternative *prima* di decidere quale strada
prendere (ad esempio come modellare le statistiche e gli effetti in combattimento), e per la
**revisione** del codice scritto da me. La scrittura e le decisioni finali sono state mie.

## Interfacce — gerarchia di mosse ed effetti

L'AI è stata usata per discutere il modo migliore di organizzare la **gerarchia e la composizione**
di mosse ed effetti, che è il punto più intrecciato del dominio: mosse che portano effetti, effetti
con o senza durata nel tempo, e oggetti che riusano gli stessi effetti. Il confronto ha riguardato
quando usare l'ereditarietà e quando la composizione, e come tenere le astrazioni piccole e
coerenti (vedi [Principi SOLID](Principi-SOLID) e [Estendibilità](Estendibilita)).

## Persistence — scelta di cosa salvare

Per la persistenza l'AI è stata d'aiuto nel **ricercare e discutere l'approccio migliore al
salvataggio**: in particolare *quali dati* salvare e quali no. Ne è derivata la scelta di
serializzare solo lo stato dinamico e ricostruire quello statico dalla factory in caricamento,
descritta nella pagina [Dati e persistenza](Dati-e-persistenza).

## Interfaccia grafica (UI) — organizzazione e gestione degli eventi

È la parte con il **maggiore contributo dell'AI**. È stata usata per capire come strutturare
l'interfaccia: come separare e far convivere overworld e schermata di combattimento, come
organizzare controller e view, e in particolare **come gestire gli eventi** dell'interfaccia
(input da tastiera nell'esplorazione, interazione a turni nel combattimento, transizioni tra
schermate). Questo confronto mi ha permesso di comprendere il modello a eventi di JavaFX, che ho
poi applicato nel codice.

## Documentazione (Wiki)

Le pagine di questa Wiki sono state **abbozzate dall'AI a partire dall'analisi del codice
sorgente**, e successivamente **riviste, corrette e adattate da me** per verificarne la correttezza
tecnica e renderle coerenti con le scelte di progetto.

