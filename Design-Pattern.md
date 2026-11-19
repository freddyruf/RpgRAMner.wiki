Nel progetto sono stati utilizzati diversi design pattern. Qui spiego dove e perché sono stati applicati.

```mermaid
mindmap
    root((RpgRAMner<br/>Design Patterns))
        Command
            Azione «interface»
            AzioneSparo
            AzioneCaricaHack
        Strategy
            StrategiaCombattimento «interface»
            StrategiaCasuale
            Effetto «interface»
            EffettoDanno / EffettoCura
            EffettoReverse / EffettoSort
        Observer
            CombattimentoListener «interface»
            CombattimentoATurni «Subject»
            SchermataBattagliaFXML «Observer»
        Prototype
            Entita.copy
            Arma.copy
            Hack.copy
            Effetto.copy
            StatoBattaglia.copy
        Factory
            GameFactory
            GsonProvider
        Memento
            CombattimentoATurni.backup
            ripristina
        MVC
            View: FXML files
            Controller: SchermataGenerica hierarchy
            Model: Entita, Azioni, Sistema
        Repository / DAO
            PersistenzaArmamento «interface»
            PersistenzaArmamentoJSON
            CaricatoreCatalogo «interface»
            PersistenzaCatalogoArmamentoJSON
        Adapter
            PolymorphicAdapter
            QueuedHack
```

---

## Command

L'interfaccia `Azione` è il pattern Command: ogni azione di combattimento (sparare, caricare un hack) è un oggetto con un metodo `esegui()`. Questo permette di trattare le azioni in modo uniforme, di passarle come parametri e di gestirle senza sapere il tipo concreto.

- `AzioneSparo` — il comando per sparare al bersaglio
- `AzioneCaricaHack` — il comando per inserire un hack nella RAM

## Strategy

Il pattern Strategy è usato in due punti:

**IA nemica**: `StrategiaCombattimento` è l'interfaccia che definisce come un NPC sceglie la sua mossa. `StrategiaCasuale` è l'implementazione concreta. L'NPC delega la scelta della mossa alla sua strategia, quindi si possono aggiungere nuove strategie (aggressiva, difensiva, ecc.) senza modificare la classe NPC.

**Effetti**: anche `Effetto` funziona in modo simile — ogni tipo di effetto (`EffettoDanno`, `EffettoCura`, `EffettoReverse`, `EffettoSort`) implementa l'interfaccia `Effetto` con la sua logica specifica.

## Observer

`CombattimentoATurni` è il Subject che notifica i suoi `CombattimentoListener` quando succede qualcosa durante il combattimento: un tick del clock, un aggiornamento dei punti vita, una vittoria, il turno del giocatore, un aggiornamento della RAM. La `SchermataBattagliaFXML` implementa `CombattimentoListener` per aggiornare la UI in tempo reale.

## Prototype

Il metodo `copy()` è presente su `Entita`, `Arma`, `Hack`, `Effetto` e `StatoBattaglia`. Serve per creare copie profonde degli oggetti, cosa che è utile ad esempio per il backup dello stato (pattern Memento) o per non modificare i dati del catalogo quando si crea una nuova partita.

## Factory

`GameFactory` configura e crea una nuova partita. Riceve lo `StatoBattaglia`, può usare entità o equipaggiamenti predefiniti e cataloghi, crea copie profonde degli oggetti assegnati e collega lo stato al sistema di combattimento. Se il nemico non ha equipaggiamento impostato, arma e hack vengono scelti casualmente dai cataloghi.

`GsonProvider` funziona come factory per le istanze di Gson configurate con gli adapter corretti.

## Memento

`CombattimentoATurni` mantiene un riferimento a un backup di sé stesso. Il metodo `ripristina()` permette di tornare a uno stato precedente del combattimento. Questo è il pattern Memento: lo stato viene salvato e può essere ripristinato.

## MVC

L'architettura generale del progetto segue il pattern MVC:
- **Model**: tutto il package `model` (entità, azioni, effetti, sistema di combattimento, RAM)
- **View**: i file FXML che definiscono le schermate
- **Controller**: le classi del package `controller` che collegano View e Model

## Repository / DAO

Le interfacce `PersistenzaArmamento` e `CaricatoreCatalogo` funzionano come pattern Repository/DAO: isolano la logica di accesso ai dati dal resto dell'applicazione. Le implementazioni concrete (`PersistenzaArmamentoJSON`, `PersistenzaCatalogoArmamentoJSON`) gestiscono i dettagli del formato JSON, ma il resto del codice lavora solo con le interfacce.

## Adapter

`PolymorphicAdapter` è un adapter che adatta l'interfaccia di serializzazione di Gson per gestire il polimorfismo. `QueuedHack` può essere visto come un adapter/wrapper che adatta un `Hack` aggiungendo le informazioni necessarie per stare nella coda della RAM (tick rimanenti, lanciatore, bersaglio).
