# Estendibilità

Il progetto è stato pensato per essere facile da estendere senza dover riscrivere codice esistente, seguendo soprattutto il principio Open/Closed di SOLID. Qui elenco i punti principali dove si possono aggiungere cose nuove.

## Nuove armi

Per aggiungere un'arma nuova basta estendere la classe astratta `Arma` e implementare `calcolaDanno()` (e `copy()` per il Prototype). Non serve toccare `Pistola`, `Mitragliatrice` o il resto del codice che usa `Arma` — dato che tutto lavora con il tipo astratto, la nuova arma viene gestita automaticamente da `GestoreArmamento`, dalla UI di scelta armamento e dalla persistenza JSON (basta aggiungerla al catalogo).

## Nuove hack

Per la creazione di nuove `Hack` Basta modificare il catalogo, specificando la giusta combinazione di `Effetti` si possono creare nuove hacks, modificando solo un file di persistenza, che nel caso il catalogo sia un file di "testo" come `JSON` o `XML`, può essere fatto senza avere capacita di programmazione(Quindi senza la creazione di nuove classi o modifiche alla persistenza)

## Nuovi effetti

Gli hack applicano effetti tramite l'interfaccia `Effetto`. Per aggiungere un effetto nuovo (es. un effetto che paralizza il bersaglio per un turno) basta implementare l'interfaccia con `eseguiEffetto()`, `isConclusive()` e `copy()`. Il `PolymorphicAdapter` si occupa già di serializzarlo/deserializzarlo correttamente in JSON, purché il nome della classe segua la convenzione `Effetto<Nome>`.

## Nuove strategie IA

`StrategiaCombattimento` è l'interfaccia del pattern Strategy usata dagli NPC per decidere la mossa. Al momento c'è solo `StrategiaCasuale`, ma si possono aggiungere strategie più elaborate (es. una strategia aggressiva che spara sempre, o una difensiva che carica hack di cura quando la vita è bassa) semplicemente implementando l'interfaccia e assegnandola all'NPC. Non serve toccare la classe `NPC`.

## Nuovi tipi di combattimento

`SistemaCombattimento` è l'interfaccia che definisce le operazioni base di un combattimento (avanzare, controllare la vittoria, eseguire una mossa). L'unica implementazione attuale è `CombattimentoATurni`, pensata per lo scontro 1v1. In teoria si potrebbe implementare un `SistemaCombattimento` diverso per gestire, ad esempio, combattimenti di gruppo o battaglie a squadre, senza dover modificare `StatoBattaglia` o il resto del model.

## Nuove modalità di persistenza

`PersistenzaArmamento` e `CaricatoreCatalogo` sono interfacce, e le uniche implementazioni sono quelle JSON (`PersistenzaArmamentoJSON`, `PersistenzaCatalogoArmamentoJSON`). Se in futuro servisse salvare i dati in un altro formato (XML, database, o anche cloud), basterebbe scrivere una nuova implementazione di queste interfacce. `GestoreArmamento` e il resto dell'applicazione continuerebbero a funzionare senza modifiche, perché dipendono solo dalle interfacce e non dalle classi concrete.

## Un'architettura pensata anche oltre JavaFX

Un aspetto importante è che gran parte della logica (model e persistenza) non dipende da JavaFX. Le classi che rappresentano entità, azioni, effetti, RAM e sistema di combattimento sono indipendenti dall'interfaccia grafica: solo il package `controller.UI` e i file FXML sono legati a JavaFX. Questo vuol dire che, in teoria, si potrebbe costruire un'interfaccia diversa (una versione da riga di comando, o anche un'interfaccia web) riusando tutto il model e la persistenza così come sono, senza modificarli. Non è stato fatto in questo progetto, ma l'architettura a layer separati è stata pensata proprio per rendere possibile questo tipo di estensione in futuro.
