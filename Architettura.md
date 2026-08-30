# Architettura

Il progetto segue il pattern **MVC** (Model-View-Controller) con un layer aggiuntivo per la persistenza dei dati. Qui spiego come è organizzato il tutto.

## Visione d'insieme

L'applicazione è divisa in 4 macro-layer:
- **View**: i file FXML che definiscono l'interfaccia grafica
- **Controller**: i controller JavaFX e la logica di gestione (armamento, musica)
- **Model**: le entità del gioco, il sistema di combattimento, le azioni, gli effetti, la RAM
- **Persistenza**: il salvataggio e caricamento dei dati in JSON

```mermaid
graph TB
    subgraph "🖥️ View Layer (FXML)"
        FXML1["SchermataIniziale.fxml"]
        FXML2["SceltaArmamento.fxml"]
        FXML3["Battaglia.fxml"]
    end

    subgraph "🎮 Controller Layer"
        subgraph "UI Controllers"
            APP["App"]
            SG["SchermataGenerica\n«abstract»"]
            SIF["SchermataInizialeFXML"]
            SAF["SceltaArmamentoFXML"]
            SBF["SchermataBattagliaFXML"]
            SB_I["SchermataBattaglia\n«interface»"]
            RVH["RamViewHelper"]
        end
        subgraph "Logic Controllers"
            GA["GestoreArmamento"]
            GM["GestoreMusica"]
        end
    end

    subgraph "📦 Model Layer"
        SS["SessionState"]
        GF["GameFactory"]
        SC_I["SistemaCombattimento\n«interface»"]
        CAT["CombattimentoATurni"]
        SB_IF["StatoBattaglia\n«interface»"]
        SB1["StatoBattaglia1v1"]
        RAM["RAM"]
        CL["Clock"]
        ENT["Entità"]
        EQ["Equipaggiamento"]
        AZ["Azioni"]
        EFF["Effetti"]
        HA["Hacks"]
        IA["IA"]
    end

    subgraph "💾 Persistenza Layer"
        PA_I["PersistenzaArmamento\n«interface»"]
        PAJ["PersistenzaArmamentoJSON"]
        CC_I["CaricatoreCatalogo\n«interface»"]
        PCAJ["PersistenzaCatalogoArmamentoJSON"]
        GP["GsonProvider"]
        POLY["PolymorphicAdapter"]
    end

    APP -->|avvia| SIF
    APP -->|crea| SS
    APP -->|crea| GA
    APP -->|avvia| GM

    SIF -->|extends| SG
    SAF -->|extends| SG
    SBF -->|extends| SG
    SBF -.->|implements| SB_I

    SIF -->|usa| GF
    SAF -->|usa| GA
    SBF -->|usa| RVH
    SBF -->|osserva| CAT

    GA -->|usa| PA_I
    GA -->|usa| CC_I
    PA_I -.->|impl| PAJ
    CC_I -.->|impl| PCAJ
    PAJ -->|usa| GP
    PCAJ -->|usa| GP
    GP -->|registra| POLY

    GF -->|crea| CAT
    GF -->|crea| SB1
    CAT -->|impl| SC_I
    SB1 -->|impl| SB_IF
    SB1 -->|contiene| RAM

    FXML1 ---|controller| SIF
    FXML2 ---|controller| SAF
    FXML3 ---|controller| SBF

    style APP fill:#ff9800,color:#000
    style SS fill:#e1bee7
    style RAM fill:#ef5350,color:#fff
    style GF fill:#66bb6a,color:#fff
    style CAT fill:#42a5f5,color:#fff
```

## View Layer

Le 3 schermate dell'applicazione sono definite in file FXML:
- `SchermataIniziale.fxml` — il menu principale
- `SceltaArmamento.fxml` — dove si scelgono armi e hack
- `Battaglia.fxml` — la schermata di combattimento

La navigazione tra le schermate funziona così:

```mermaid
flowchart LR
    A["🚀 App.start()"] --> B["📋 SchermataIniziale"]
    B -->|"goSceltaSetup()"| C["⚔️ SceltaArmamento"]
    C -->|"PulsanteEsci()"| B
    B -->|"goBattaglia()"| D["💥 SchermataBattaglia"]
    D -->|"onVittoria()"| B

    style A fill:#ff9800,color:#000
    style B fill:#2196f3,color:#fff
    style C fill:#9c27b0,color:#fff
    style D fill:#f44336,color:#fff
```

## Controller Layer

I controller si dividono in due gruppi:

**Controller UI** — gestiscono le schermate JavaFX:
- `SchermataGenerica` è la classe astratta base che tutte le schermate estendono, con metodi comuni per il cambio scena
- `SchermataInizialeFXML`, `SceltaArmamentoFXML`, `SchermataBattagliaFXML` sono i controller specifici
- `RamViewHelper` è una classe di supporto per la visualizzazione della RAM nella schermata di battaglia

**Controller logica**:
- `GestoreArmamento` si occupa di caricare i cataloghi e gestire il salvataggio dell'equipaggiamento scelto
- `GestoreMusica` gestisce la riproduzione della musica di sottofondo

## Model Layer

Qui c'è tutta la logica del gioco. È il layer più grosso e comprende:
- Le entità (`Giocatore`, `NPC`) con il loro equipaggiamento
- Il sistema di combattimento a turni (`CombattimentoATurni`) con il `Clock` che scandisce i tick
- Le azioni (`AzioneSparo`, `AzioneCaricaHack`)
- Gli effetti degli hack
- La `RAM` che funziona come coda per gli hack
- L'IA nemica con le strategie di combattimento
- `GameFactory` per creare nuove partite e `SessionState` per lo stato della sessione

## Persistenza Layer

Gestisce il salvataggio e caricamento dei dati in JSON. Usa Gson con un adapter custom (`PolymorphicAdapter`) per la serializzazione polimorfica. Più dettagli nella pagina [Persistenza](Persistenza).

## Dipendenze tra package

```mermaid
graph TD
    APP["🏠 App\n(Entry Point)"]
    UI["🖥️ controller.UI"]
    LOGIC["⚙️ controller.logica"]
    PERS["💾 persistenza"]
    SIS["🎯 model.Sistema"]
    ENT["👤 model.Entita"]
    AZ["⚡ model.Azioni"]
    EFF["✨ model.Effetti"]
    EQ["🔫 model.Equipaggiamento"]
    HA["🧩 model.Hacks"]
    IA_P["🤖 model.IA"]
    MOD_R["📊 model (RAM, GameFactory)"]

    APP --> UI
    APP --> LOGIC
    APP --> PERS
    APP --> SIS

    UI --> SIS
    UI --> ENT
    UI --> HA
    UI --> EQ
    UI --> MOD_R
    UI --> LOGIC

    LOGIC --> PERS
    LOGIC --> EQ
    LOGIC --> HA

    PERS --> EQ
    PERS --> HA
    PERS --> EFF

    SIS --> ENT
    SIS --> AZ
    SIS --> EFF
    SIS --> HA
    SIS --> MOD_R

    AZ --> ENT
    AZ --> EFF
    AZ --> HA
    AZ --> SIS

    EFF --> ENT
    EFF --> HA
    EFF --> SIS

    ENT --> EQ
    ENT --> HA
    ENT --> IA_P
    ENT --> AZ

    IA_P --> AZ
    IA_P --> ENT
    IA_P --> SIS

    MOD_R --> HA
    MOD_R --> ENT
    MOD_R --> SIS

    style APP fill:#ff9800,color:#000
    style UI fill:#2196f3,color:#fff
    style LOGIC fill:#9c27b0,color:#fff
    style PERS fill:#607d8b,color:#fff
    style SIS fill:#f44336,color:#fff
    style ENT fill:#4caf50,color:#fff
    style AZ fill:#ff5722,color:#fff
    style EFF fill:#00bcd4,color:#fff
    style EQ fill:#795548,color:#fff
    style HA fill:#e91e63,color:#fff
    style IA_P fill:#3f51b5,color:#fff
    style MOD_R fill:#ffc107,color:#000
```
