# Miglioramenti futuri

Questa pagina raccoglie le funzionalità e i miglioramenti che non fanno parte della prima release ma
che il progetto è predisposto ad accogliere. Per ciascuno si indica il *cosa* e il *perché*; il
*come* (i punti di aggancio nel codice) è trattato nella pagina [Estendibilità](Estendibilita).

La distinzione tra le due pagine: *Estendibilità* descrive **come** l'architettura regge le
estensioni; questa pagina elenca **quali** evoluzioni sarebbero più interessanti per il gioco.

## Sistema di valuta nel negozio

Attualmente il mercante consegna gli oggetti gratuitamente. Introdurre una valuta (un saldo del
party, prezzi sugli oggetti, ricompense in valuta dagli incontri) renderebbe significativa la
gestione delle risorse e darebbe un senso strategico alla progressione. È il candidato più naturale
come prossima funzionalità; il dettaglio di come si innesterebbe nel codice è descritto come caso
guida nella pagina [Estendibilità](Estendibilita#caso-guida-introdurre-un-sistema-di-valuta-nel-negozio).

## Più livelli e progressione tra livelli

Oggi esiste un singolo livello demo. La struttura del mondo (`Level`, `GameMap`, `PlacedEncounter`)
è già pensata per ospitare più livelli: un'evoluzione naturale è introdurre una sequenza di livelli
con difficoltà crescente e il passaggio dall'uno all'altro, eventualmente caricando le mappe da file
esterni invece di costruirle nel codice.

## Intelligenza artificiale dei nemici più ricca

L'IA attuale (`SimpleEnemyAi`) colpisce sempre l'avversario più debole con la prima mossa. Strategie
più elaborate — scegliere la mossa più efficace contro un dato bersaglio, curarsi o potenziarsi
quando conviene, coordinarsi tra più nemici — migliorerebbero la profondità del combattimento.

Questo miglioramento è particolarmente **a basso costo architetturale**: la scelta dell'azione è già
isolata dietro l'interfaccia `IEnemyAi`, quindi una nuova strategia è semplicemente un'altra
implementazione da iniettare, senza modifiche al resto del combattimento.

## Varietà di oggetti

Il meccanismo degli oggetti (`Item` che riusa gli `IEffect`) consente di introdurre facilmente nuovi
consumabili — bombe che infliggono danno, antidoti che rimuovono effetti negativi, elisir che
applicano buff — combinando effetti esistenti o nuovi, senza modificare l'inventario o la logica di
combattimento.

## Contenuti di gioco aggiuntivi

Sulla stessa base si possono ampliare i contenuti senza interventi strutturali: nuovi archetipi di
personaggio e di nemico (basta aggiungere voci alle enumerazioni-template), nuove mosse ed effetti
(nuove sottoclassi delle rispettive gerarchie). Si tratta di estensioni di contenuto più che di
architettura.

## Identificatore univoco dei personaggi

Come osservato nei [limiti noti](Problemi-e-soluzioni#limiti-noti), il caricamento riabbina i membri
del party per nome. Introdurre un identificatore univoco renderebbe la persistenza robusta anche in
presenza di personaggi omonimi.
