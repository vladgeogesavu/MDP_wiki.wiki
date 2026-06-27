# Dichiarazione sull'uso di strumenti di AI

Questa pagina dichiara in modo dettagliato se e come sono stati utilizzati strumenti di
intelligenza artificiale nella realizzazione del progetto, e con quale livello di intervento
personale. L'AI è stata utilizzata come **supporto** allo sviluppo e alla comprensione, non come
sostituto del lavoro: tutte le decisioni di progetto sono state prese, comprese e riviste
dall'autore.

## Strumento utilizzato

- **Claude** — unico strumento di AI impiegato.

Il livello di intervento dell'AI non è stato uniforme: è variato a seconda dei vari ambiti del
progetto.

## Model — discussione di design e revisione

In questo ambito, l'AI è stata utilizzata come **interlocutore** per discutere le scelte di progetto 
e confrontare le alternative *prima* di decidere quale strada prendere (ad esempio come modellare 
le statistiche e gli effetti in combattimento), e per la **revisione** del codice scritto da me. 

## Persistence — scelta di cosa salvare

Per la persistenza l'AI è stata d'aiuto nel **ricercare e discutere l'approccio migliore al
salvataggio**: in particolare *quali dati* salvare e quali no. Ne è derivata la scelta di
serializzare solo lo stato dinamico e ricostruire quello statico dalla factory in caricamento,
descritta nella pagina [Dati e persistenza](Dati-e-persistenza).

## Interfaccia grafica (UI) — organizzazione e gestione degli eventi

È la parte con il **maggiore contributo dell'AI**. È stata utilizzata per capire come strutturare
l'interfaccia: come separare e far convivere overworld e schermata di combattimento, come
organizzare controller e view, e in particolare **come gestire gli eventi** dell'interfaccia
(input da tastiera nell'esplorazione, interazione a turni nel combattimento, transizioni tra
schermate). Questo confronto mi ha permesso di comprendere il modello a eventi di JavaFX, che ho
poi applicato nel codice.