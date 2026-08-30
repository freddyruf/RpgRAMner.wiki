# Funzionalità

Qui sotto le funzionalità principali che sono state implementate nel progetto.

## Combattimento a turni
Il gioco si basa su un sistema di combattimento 1v1 a turni. Il giocatore e l'NPC nemico si alternano: ad ogni turno si può scegliere se sparare o caricare un hack nella RAM. Il clock scandisce i tick e gestisce l'avanzamento dei turni.

## Sistema di Hacking (RAM)
Questa è la meccanica centrale del gioco. La RAM funziona come una coda dove vengono inseriti gli hack. Ogni hack ha una durata (in tick): viene messo in coda, e ad ogni tick il contatore della testa viene decrementato. Le hack possono avere effetti a ogni tick o solo alla fine

Gli effetti possono essere di vario tipo:
- **Danno**: infligge danni al bersaglio
- **Cura**: ripristina punti vita
- **Reverse**: inverte l'ordine della coda nella RAM
- **Sort**: riordina la coda secondo un criterio

Questa meccanica aggiunge un aspetto strategico: bisogna decidere quando caricare un hack, quale caricare e su chi mirare, tenendo conto di cosa c'è già nella RAM. Avendo effetti in tempo reale il tempo che il giocatore impegna per scegliere cosa fare cambia le sorti del gioco

## Scelta dell'armamento
Prima di ogni battaglia il giocatore può scegliere il proprio equipaggiamento dalla schermata di scelta armamento. Si selezionano le armi (pistola, mitragliatrice, ecc.) e gli hack da portare in battaglia. L'equipaggiamento scelto viene salvato in un file JSON.

## IA nemica
Gli NPC hanno una propria strategia di combattimento. Al momento è implementata una strategia casuale (`StrategiaCasuale`) che sceglie in modo random tra sparare e caricare un hack. Gli NPC possono anche effettuare attacchi a sorpresa con una certa probabilità. Il sistema è stato progettato con il pattern Strategy, quindi è facile aggiungere nuove strategie.

## Persistenza JSON
I dati del gioco (catalogo armi, catalogo hack, equipaggiamento scelto dal giocatore) vengono salvati e caricati in formato JSON tramite la libreria Gson. La serializzazione polimorfica è gestita da un adapter custom (`PolymorphicAdapter`) che permette di serializzare e deserializzare correttamente le sottoclassi.

## Interfaccia grafica JavaFX
L'interfaccia è composta da 3 schermate principali:
1. **Schermata iniziale**: menu principale con le opzioni per iniziare la partita o andare alla scelta armamento
2. **Scelta armamento**: selezione delle armi e degli hack
3. **Battaglia**: la schermata di combattimento vera e propria, con visualizzazione della RAM, punti vita, e controlli per sparare/caricare hack

Le schermate sono gestite con file FXML e controller dedicati.

## Musica
C'è un sottofondo musicale gestito dal `GestoreMusica` tramite la libreria JLayer per la riproduzione di file MP3.
