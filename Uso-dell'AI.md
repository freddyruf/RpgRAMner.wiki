# Uso dell'AI

In questa pagina spiego in dettaglio come ho usato l'AI durante lo sviluppo del progetto, come richiesto dalla specifica del corso.

## Strumenti usati

Non ho usato un solo strumento per tutto il progetto, ma un po' di cose diverse a seconda del momento:

- **GitHub Copilot**, integrato nell'IDE, per l'autocompletamento mentre scrivevo codice — soprattutto per velocizzare parti ripetitive (getter/setter, boilerplate, struttura dei test)
- **Gemini 3.1**, **Claude Opus 4.7** e **Antigravity**, usati in chat come assistenti per discutere scelte di design, fare debugging quando qualcosa non funzionava, capire meglio dei pattern e avere un secondo parere sul codice

## Dove l'uso è stato più intenso

Nel codice ho segnato direttamente con un commento Javadoc le classi dove il contributo dell'AI è stato più consistente, non solo di supporto. Sono due, entrambe nel package `persistenza`:

- **`PolymorphicAdapter`** — la classe che gestisce la serializzazione/deserializzazione polimorfica per Gson. È la parte più "ostica" del progetto dal punto di vista tecnico (reflection, generics, gestione dinamica dei tipi), e mi sono fatto aiutare parecchio a capire come strutturarla e a scriverla
- **`GsonProvider`** — la classe che configura l'istanza di Gson con gli adapter registrati, strettamente legata alla precedente

Per queste due classi il contributo dell'AI è andato oltre il semplice supporto: ho chiesto aiuto sia per capire il problema (Gson non gestisce bene le gerarchie di classi) sia per arrivare alla soluzione. Ho comunque letto e capito tutto il codice prima di tenerlo, e l'ho testato per verificare che funzionasse come previsto.

## Test

**Tutti i file di test** del progetto sono stati scritti con l'aiuto dell'AI. Per i test ho lavorato descrivendo cosa volevo verificare (i casi limite, i comportamenti attesi delle classi) e facendomi generare la struttura JUnit, che poi ho controllato e adattato dove serviva. Anche qui, ogni test è stato eseguito e verificato che passasse per il motivo giusto, non solo copiato e incollato.

## Il resto del codice

Per tutto il resto del progetto (entità, azioni, effetti, sistema di combattimento, controller UI, ecc.) l'AI è stata usata soprattutto come:

- **Assistente di scrittura** — Copilot per velocizzare la scrittura mentre pensavo già alla soluzione
- **Confronto sui principi SOLID** — per capire se una classe stava facendo troppe cose, se un'interfaccia aveva senso, se conveniva estrarre qualcosa
- **Debugging** — quando un test falliva o il gioco si comportava in modo strano, ho chiesto aiuto per capire dove fosse il problema
- **Comprensione di concetti** — chiarimenti su design pattern che non conoscevo bene prima di questo corso (es. Memento, Adapter)
- **Documentazione** — supporto nella stesura di README e Wiki

Le scelte architetturali di fondo (come strutturare i package, quali pattern usare dove, come dividere le responsabilità tra le classi) sono state mie. L'AI ha aiutato a raffinarle e a discuterle, ma le decisioni sono state prese da me.

## Come ho verificato i suggerimenti

Non ho mai copiato codice senza capirlo. Il flusso che ho seguito più o meno è sempre stato:

1. Capire il problema o cosa volevo ottenere
2. Chiedere un suggerimento o un confronto all'AI
3. Leggere e capire il codice/la spiegazione ottenuta
4. Adattarla al progetto (spesso il primo suggerimento non si integrava bene così com'era)
5. Testare che funzionasse (con i test JUnit o eseguendo il gioco)

Se qualcosa non mi convinceva o non capivo perché funzionava, ho chiesto ulteriori spiegazioni prima di tenerlo nel codice.

## WIKI e README

Anche durante la scrittura DELLA WIKI e del README sono stati usati strumenti AI per aiutarmi con la scrittura
