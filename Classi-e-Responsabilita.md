Qui sotto trovi tutte le classi e interfacce del progetto, raggruppate per package, con una breve descrizione di cosa fa ognuna.

---

## `App`
Entry point dell'applicazione. Avvia JavaFX, crea i gestori dell'equipaggiamento e della partita, inizializza `SessionState`, configura il combattimento e carica la schermata iniziale.

---

## controller.UI

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `SchermataGenerica` | abstract class | Classe base per tutte le schermate. Fornisce metodi comuni per cambiare scena e accedere alla SessionState |
| `SchermataInizialeFXML` | class | Controller della schermata iniziale. Gestisce i pulsanti per avviare la partita o andare alla scelta armamento |
| `SceltaArmamentoFXML` | class | Controller della schermata di scelta equipaggiamento. Permette di selezionare armi e hack dal catalogo |
| `SchermataBattagliaFXML` | class | Controller della schermata di combattimento. Implementa `SchermataBattaglia` e `CombattimentoListener` per reagire agli eventi del combattimento |
| `SchermataBattaglia` | interface | Definisce i metodi che una schermata di battaglia deve esporre (aggiornamento vita, vittoria, ecc.) |
| `RamViewHelper` | class | Helper per la visualizzazione grafica della RAM nella schermata di battaglia |

## controller

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `SessionState` | class | Contiene lo stato condiviso della sessione: sistema di combattimento, clock, gestore dell'equipaggiamento e gestore della partita |

## controller.logica

| Classe | Responsabilità |
|---|---|
| `GestoreArmamento` | Carica i cataloghi di armi e hack, gestisce il salvataggio/caricamento dell'equipaggiamento scelto dal giocatore. Fa da tramite tra la UI e il layer di persistenza |
| `GestoreEquipaggiamento` | Interfaccia che espone cataloghi, configurazione salvata e descrizioni degli oggetti alla UI |
| `GestorePartita` | Prepara una nuova partita combinando equipaggiamento salvato, cataloghi e `GameFactory`, quindi configura il sistema di combattimento |
| `GestoreMusica` | Gestisce la riproduzione della musica di sottofondo con JLayer |

---

## model.Entita

```mermaid
classDiagram
    direction TB

    class Equipaggiamento {
        <<interface>>
        +getNome() String
        +getDescrizione() String
    }

    class Arma {
        <<abstract>>
        #nome: String
        #descrizione: String
        #maxCaricatore: int
        #caricatore: int
        #danno: int
        #critChance: double
        +getCaricatore() int
        +getDanno() int
        +calcolaDanno()* int
        +copy()* Arma
    }

    class Pistola {
        +calcolaDanno() int
        +copy() Arma
    }

    class Mitragliatrice {
        +calcolaDanno() int
        +copy() Arma
    }

    class Entita {
        <<abstract>>
        -nome: String
        -pv: int
        -maxPv: int
        -image: String
        -spazioRAM: int
        -hacks: ArrayList~Hack~
        -arma: Arma
        -fazione: boolean
        +getPv() int
        +setPv(int) void
        +getArma() Arma
        +getHacks() ArrayList~Hack~
        +copy()* Entita
    }

    class Giocatore {
        +copy() Entita
    }

    class CombattenteAutonomo {
        <<interface>>
        +richiediMossa(StatoBattaglia) Azione
    }

    class NPC {
        -dannoAttaccoASorpresa: int
        -chanceAttaccoASorpresa: double
        -strategia: StrategiaCombattimento
        +controllaAttaccoASorpresa() boolean
        +richiediMossa(StatoBattaglia) Azione
        +copy() Entita
    }

    Equipaggiamento <|.. Arma : implements
    Arma <|-- Pistola : extends
    Arma <|-- Mitragliatrice : extends
    Entita <|-- Giocatore : extends
    Entita <|-- NPC : extends
    CombattenteAutonomo <|.. NPC : implements
    Entita *-- Arma : possiede
    Entita *-- "0..*" Hack : possiede
    NPC o-- StrategiaCombattimento : usa
```

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Entita` | abstract class | Classe base per tutti i personaggi. Contiene nome, punti vita, arma equipaggiata, hack disponibili e fazione |
| `Giocatore` | class | Rappresenta il giocatore. Estende `Entita` con il metodo `copy()` per il pattern Prototype |
| `NPC` | class | Rappresenta un nemico. Ha una strategia di combattimento e la possibilità di effettuare attacchi a sorpresa. Implementa `CombattenteAutonomo` |
| `CombattenteAutonomo` | interface | Interfaccia per le entità che possono scegliere autonomamente la propria mossa |

## model.Equipaggiamento

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Equipaggiamento` | interface | Interfaccia base per tutto l'equipaggiamento. Definisce `getNome()` e `getDescrizione()` |
| `Arma` | abstract class | Classe astratta per le armi. Gestisce caricatore, danno base, chance di critico. Il metodo `calcolaDanno()` è astratto |
| `Pistola` | class | Implementazione concreta di Arma. Calcola il danno con la sua logica specifica |
| `Mitragliatrice` | class | Implementazione concreta di Arma con un calcolo del danno diverso dalla pistola |

## model.Azioni

```mermaid
classDiagram
    direction TB

    class Azione {
        <<interface>>
        +esegui(StatoBattaglia) void
        +getEffectTypes() Set~EffectType~
    }

    class AzioneSparo {
        -lanciatore: Entita
        -bersaglio: Entita
        +esegui(StatoBattaglia) void
    }

    class AzioneCaricaHack {
        -lanciatore: Entita
        -bersaglio: Entita
        -hack: Hack
        +esegui(StatoBattaglia) void
        +getHack() Hack
    }

    Azione <|.. AzioneSparo : implements
    Azione <|.. AzioneCaricaHack : implements
```

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Azione` | interface | Interfaccia per i comandi di combattimento (pattern Command). Definisce `esegui()` |
| `AzioneSparo` | class | Azione concreta: il lanciatore spara al bersaglio usando la propria arma |
| `AzioneCaricaHack` | class | Azione concreta: carica un hack nella RAM indirizzato al bersaglio |

## model.Effetti

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Effetto` | interface | Interfaccia per gli effetti degli hack. Definisce `eseguiEffetto()`, `isConclusive()`, `copy()` |
| `EffettoDanno` | class | Infligge una quantità fissa di danni al bersaglio |
| `EffettoCura` | class | Ripristina punti vita al bersaglio |
| `EffettoReverse` | class | Inverte l'ordine degli hack nella coda della RAM |
| `EffettoSort` | class | Riordina gli hack nella RAM secondo un comparatore |
| `EffectType` | enum | Classifica i tipi di effetto: `DAMAGE`, `HEAL`, `RAM` |

## model.Hacks

| Classe | Responsabilità |
|---|---|
| `Hack` | Rappresenta un hack con nome, descrizione, durata e lista di effetti. Supporta `copy()` per il Prototype |
| `QueuedHack` | Wrapper che contiene un hack in coda nella RAM, con il contatore dei tick rimanenti e i riferimenti al lanciatore e al bersaglio |

## model.IA

```mermaid
classDiagram
    direction LR

    class StrategiaCombattimento {
        <<interface>>
        +scegliMossa(Entita, StatoBattaglia) Azione
    }

    class StrategiaCasuale {
        +scegliMossa(Entita, StatoBattaglia) Azione
    }

    class NPC {
        -strategia: StrategiaCombattimento
        +richiediMossa(StatoBattaglia) Azione
    }

    class CombattenteAutonomo {
        <<interface>>
        +richiediMossa(StatoBattaglia) Azione
    }

    StrategiaCombattimento <|.. StrategiaCasuale : implements
    NPC o-- StrategiaCombattimento : delega a
    CombattenteAutonomo <|.. NPC : implements
    NPC ..> AzioneSparo : può creare
    NPC ..> AzioneCaricaHack : può creare
    StrategiaCasuale ..> AzioneSparo : sceglie
    StrategiaCasuale ..> AzioneCaricaHack : sceglie
```

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `StrategiaCombattimento` | interface | Interfaccia del pattern Strategy. Definisce `scegliMossa()` per decidere cosa fa un NPC nel suo turno |
| `StrategiaCasuale` | class | Strategia concreta che sceglie casualmente tra sparare e caricare un hack |

## model.Sistema

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `SistemaCombattimento` | interface | Interfaccia principale del sistema di combattimento. Definisce `avanza()`, `checkVittoria()`, `eseguiMossa()`, ecc. |
| `CombattimentoATurni` | class | Implementazione del sistema di combattimento. Gestisce i turni, processa la RAM, notifica i listener, mantiene un backup per il pattern Memento |
| `StatoBattaglia` | interface | Interfaccia per lo stato corrente di una battaglia. Espone RAM, giocatore, fazioni |
| `StatoBattaglia1v1` | class | Stato battaglia per il combattimento 1v1: contiene giocatore, avversario NPC e la RAM condivisa |
| `CombattimentoListener` | interface | Pattern Observer: definisce i callback per gli eventi del combattimento (tick, vita aggiornata, vittoria, turno giocatore) |
| `Clock` | class | Gestisce il timer del gioco. Chiama `onTick()` sul sistema di combattimento ad intervalli regolari su un thread separato |
| `StatoTurni` | class | Traccia il numero di turni di alleati e nemici e gestisce l'avanzamento dei turni |

## model (root)

| Classe | Responsabilità |
|---|---|
| `RAM` | La coda degli hack. Gestisce inserimento, rimozione, decremento dei tick, sort e reverse. È la struttura dati centrale della meccanica di gioco |
| `GameFactory` | Factory configurabile per creare una partita. Imposta entità, equipaggiamento e stato della battaglia nel sistema di combattimento |
| `RandomNumbersGenerator` | Isola la generazione di numeri casuali rendendola sostituibile nei test e utilizzabile dalla factory e dalle strategie |

## persistenza

| Classe/Interfaccia | Tipo | Responsabilità |
|---|---|---|
| `PersistenzaArmamento` | interface | Interfaccia per il salvataggio/caricamento dell'equipaggiamento del giocatore |
| `PersistenzaArmamentoJSON` | class | Implementazione che salva e carica l'equipaggiamento scelto in un file JSON |
| `CaricatoreCatalogo` | interface | Interfaccia per il caricamento dei cataloghi di armi e hack |
| `PersistenzaCatalogoArmamentoJSON` | class | Carica i cataloghi da file JSON |
| `GsonProvider` | class | Fornisce un'istanza di Gson configurata con il `PolymorphicAdapter` per la serializzazione polimorfica |
| `PolymorphicAdapter` | class | Adapter generico per Gson che gestisce la serializzazione/deserializzazione di gerarchie di classi, salvando il tipo concreto nel JSON |
