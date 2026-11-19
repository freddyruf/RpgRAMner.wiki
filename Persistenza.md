In questa pagina spiego come vengono gestiti i dati nel progetto: cosa viene salvato, in che formato e come funziona la serializzazione.

## Organizzazione dei dati

I dati persistenti del progetto sono di due tipi:

1. **Cataloghi** — le definizioni di tutte le armi e di tutti gli hack disponibili nel gioco. Sono file JSON che vengono letti all'avvio e non vengono mai modificati dal gioco.
2. **Equipaggiamento scelto** — le armi e gli hack che il giocatore ha selezionato nella schermata di scelta armamento. Questo viene salvato/caricato da un file JSON separato.

## Formato JSON

I dati vengono salvati in formato JSON usando la libreria **Gson**. Il problema principale è che nel progetto ci sono gerarchie di classi (ad esempio `Arma` ha le sottoclassi `Pistola` e `Mitragliatrice`, `Effetto` ha `EffettoDanno`, `EffettoCura`, ecc.), e Gson di default non sa quale classe concreta usare quando deserializza.

Per risolvere questo problema è stato creato il `PolymorphicAdapter`.

## PolymorphicAdapter

Il `PolymorphicAdapter<T>` è un adapter generico per Gson che gestisce la serializzazione polimorfica. Quando serializza un oggetto:
- Salva il tipo concreto della classe in un campo speciale nel JSON
- Salva i dati dell'oggetto normalmente

Quando deserializza:
- Legge il campo tipo per capire quale classe concreta istanziare
- Crea l'oggetto della classe giusta

In questo modo si possono serializzare e deserializzare correttamente le sottoclassi senza perdere informazioni sul tipo.

## Come funziona il caricamento

Il `GsonProvider` crea un'istanza di Gson configurata con i `PolymorphicAdapter` registrati per le classi `Arma` e `Effetto`. Tutti i componenti della persistenza usano questa istanza condivisa.

Il flusso è questo:

1. `PersistenzaCatalogoArmamentoJSON` legge i file JSON dei cataloghi e li deserializza nelle liste di `Arma` e `Hack`
2. `GestoreArmamento`, tramite l'interfaccia `GestoreEquipaggiamento`, usa il catalogo per mostrare le opzioni nella UI
3. Quando il giocatore sceglie il suo equipaggiamento, `PersistenzaArmamentoJSON` lo salva in un file JSON
4. Alla prossima partita, `PersistenzaArmamentoJSON` carica l'equipaggiamento salvato
5. `GestorePartita` combina l'equipaggiamento salvato e i cataloghi con `GameFactory` per configurare il combattimento

## Diagramma classi persistenza

```mermaid
classDiagram
    direction TB

    class CaricatoreCatalogo {
        <<interface>>
        +caricamentoCatalogoArmi() ArrayList~Arma~
        +caricamentoCatalogoHacks() ArrayList~Hack~
    }

    class PersistenzaArmamento {
        <<interface>>
        +getArmi() ArrayList~Arma~
        +getHacks() ArrayList~Hack~
        +salvaEquipaggiamentoScelto(ArrayList~Arma~, ArrayList~Hack~) void
        +getCatalogo() CaricatoreCatalogo
    }

    class PersistenzaCatalogoArmamentoJSON {
        -CATALOGO_ARMI_PATH: String
        -CATALOGO_HACKS_PATH: String
        -gson: Gson
        +caricamentoCatalogoArmi() ArrayList~Arma~
        +caricamentoCatalogoHacks() ArrayList~Hack~
    }

    class PersistenzaArmamentoJSON {
        -FILE: String
        -catalogo: CaricatoreCatalogo
        -gson: Gson
        +salvaEquipaggiamentoScelto(...) void
        +getArmi() ArrayList~Arma~
        +getHacks() ArrayList~Hack~
    }

    class GsonProvider {
        +getGson()$ Gson
    }

    class PolymorphicAdapter~T~ {
        -basePackage: String
        -typeFieldName: String
        +serialize(T, Type, Context) JsonElement
        +deserialize(JsonElement, Type, Context) T
    }

    class GestoreArmamento {
        -catalogoArmi: ArrayList~Arma~
        -catalogoHacks: ArrayList~Hack~
        -gestoreSalvataggi: PersistenzaArmamento
        +salva(ArrayList~String~) void
        +getArmiSalvate() ArrayList~Arma~
        +getHacksSalvati() ArrayList~Hack~
    }

    class GestoreEquipaggiamento {
        <<interface>>
        +salva(ArrayList~String~) void
        +getArmiSalvate() ArrayList~Arma~
        +getHacksSalvati() ArrayList~Hack~
        +getCatalogoArmi() ArrayList~Arma~
        +getCatalogoHacks() ArrayList~Hack~
    }

    class GestorePartita {
        +avviaPartita(SistemaCombattimento) void
    }

    CaricatoreCatalogo <|.. PersistenzaCatalogoArmamentoJSON : implements
    PersistenzaArmamento <|.. PersistenzaArmamentoJSON : implements
    GestoreEquipaggiamento <|.. GestoreArmamento : implements
    PersistenzaArmamentoJSON o-- CaricatoreCatalogo : usa
    PersistenzaArmamentoJSON ..> GsonProvider : usa
    PersistenzaCatalogoArmamentoJSON ..> GsonProvider : usa
    GsonProvider ..> PolymorphicAdapter : registra
    GestoreArmamento o-- PersistenzaArmamento : delega a
    GestoreArmamento o-- CaricatoreCatalogo : carica da
    PolymorphicAdapter ..> Arma : serializza/deserializza
    PolymorphicAdapter ..> Effetto : serializza/deserializza
```

## Interfacce per l'estensione

Un punto importante è che la persistenza è basata su interfacce (`PersistenzaArmamento`, `CaricatoreCatalogo`). Questo vuol dire che se in futuro servisse cambiare il formato di salvataggio (per esempio passare a un database o a XML), basterebbe creare nuove implementazioni delle interfacce senza toccare il resto del codice.
