# Uso dell'AI

## Introduzione
Durante lo sviluppo di "*La Torre degli Appelli*" ho usato strumenti di intelligenza artificiale come supporto alla progettazione, all'implementazione, alla revisione, ai test e alla documentazione.

## Strumenti usati
**Claude (Anthropic)**, come assistente di programmazione, per architettura, interfaccia grafica, persistenza, revisione, test e correzione della Wiki.

**Gemini (Google)**, come generatore di immagini, per le illustrazioni del gioco.

## Come è stata utilizzata

Il ruolo principale dell'AI è stato quello di confronto: l'ho usata per ottenere alternative a un problema di progettazione, con i relativi vantaggi e svantaggi. Ogni proposta è stata riletta, valutata e adattata al resto del codice. Claude ha proposto modifiche direttamente ai file del progetto; ho rivisto ogni modifica prima di accettarla.

**Progettazione.** Mi è stata d’aiuto nel riorganizzare il progetto in package, nel definire le responsabilità di ogni classe e nell’applicare i principi SOLID.

**Codice.** Per parte del codice ho usato le proposte dell'AI come punto di partenza: le ho implementate, adattate al resto del progetto e corrette.

**Interfaccia grafica.** Per JavaFX mi ha aiutato a organizzare controller, componenti riutilizzabili, file FXML e CSS. In particolare mi ha aiutato a separare la logica della grafica da quella del dominio, in modo che le regole del gioco non dipendano da JavaFX (vedi [Package GUI](Package-GUI)).
- *CSS (`stile.css`)*: l'AI lo ha scritto interamente su mie richieste. Io l'ho visionato, modificato e adattato alle esigenze del gioco.
- *Componenti FXML custom*: l'AI ha scritto la prima versione di `BarraStato`, `TestoContornato` e `SfondoIllustrato`.

**Persistenza.** Mi ha aiutato a scegliere il formato giusto per ogni tipo di dato: i corsi, che sono contenuti fissi, in un file XML controllato con uno schema; le partite, che cambiano a ogni mossa, in un file di salvataggio scritto in modo sicuro (vedi [Package Persistence](Package-Persistence) e [Organizzazione dei Dati](Organizzazione-dei-Dati)).

**Revisione del codice.** L’ho usata per fare revisioni periodiche del progetto: segnalare codice non più usato, controlli mancanti e piccole incoerenze, che ho poi verificato e corretto.

**Test.** I test JUnit sono stati scritti dall’AI su mie richieste. Mi ha anche aiutato a individuare errori e casi limite da verificare. Io li ho visionati, modificati e adattati, verificando che descrivessero le regole giuste (vedi [Testing](Testing)).

**Wiki.** L'AI è stata usata solo per migliorare leggibilità, punteggiatura e ortografia dei testi.

**Immagini.** Con Gemini ho generato le grafiche del gioco: la mappa di Camerino (`mappa_camerino.png`) e l'illustrazione della torre dell'università (`torre_universita.jpg`).

## Come NON è stata utilizzata

L'AI non è stata utilizzata per:
- le decisioni finali su architettura, meccaniche di gioco e regole;
- l'integrazione del codice nel progetto e la verifica della sua coerenza con il resto;
- l'esecuzione dei test con Gradle e la prova del gioco dall'interfaccia grafica;
- i contenuti, la struttura e la scelta di cosa documentare nella Wiki, e la revisione dei contenuti.

Non ho usato l'AI per sostituire lo studio degli argomenti del corso: gli appunti, i libri e le slide delle lezioni sono stati il riferimento per ogni scelta di progettazione. L'AI è stata per me uno strumento di supporto e di apprendimento, come la documentazione ufficiale e il materiale del corso: utile per confrontare soluzioni, velocizzare le parti ripetitive e controllare il lavoro.


