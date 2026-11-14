# Package `gui`

## Responsabilità generale
Il package `gui` contiene l'**interfaccia grafica JavaFX**: le viste (file FXML), i controller che le gestiscono e i componenti grafici disegnati a mano. Segue il pattern **MVC** con FXML. La GUI dipende dal dominio e dai service, ma **nessuna classe di dominio dipende dalla GUI**.

## Avvio e navigazione

### `GuiApp`
Estende `Application` ed è la **radice di composizione**: crea le implementazioni concrete (repository XML, `AccessoService`, `StudioService`) e decide la navigazione tra le schermate, le schermate non si conoscono tra loro e il percorso del gioco si cambia in un punto solo. Gestisce anche la chiusura della finestra (la X riporta alla mappa, che chiede di salvare se serve).

### `CaricatoreFxml`
Carica una vista da un file FXML e la collega al controller **già costruito** da chi chiama, tramite `setControllerFactory`. Così il controller riceve dal costruttore ciò che gli serve (motore di gioco, callback) invece di doverlo cercare da solo.

### `Schermata`
Raccoglie due azioni comuni a quasi tutti i controller: agganciare la schermata all'osservatore del gioco e **sganciarla quando esce di scena** (per non lasciare osservatori morti), e mostrare/nascondere una parte togliendole anche lo spazio. Evita di ripetere questo codice in ogni controller (DRY).

## Controller (`gui.controller`)
Ogni schermata ha un controller sottile, con campi e metodi `@FXML`, che delega al `GameEngine`:
- `TitoloController` — schermata del titolo, attende l'invio;
- `AccessoController` — nuova partita o caricamento, con validazione dei campi;
- `MappaController` — la mappa, gli indicatori (stress, CFU), il pop-up delle regole, salva/esci;
- `BibliotecaController` — scelta corso e argomento, descrizione;
- `StudioController` — quiz di studio, con esito a ogni risposta;
- `UniversitaController` — la torre con i segnaposti dei corsi, prova intermedia ed esame finale;
- `EsameController` — una prova (intermedia o finale): una domanda alla volta, correzione finale, ripasso;
- `RelaxController` — un luogo di relax.

I controller **non contengono regole di gioco**: quanto stress e conoscenza cambiano, e chi supera un esame, lo decidono i service e il dominio. I controller calcolano solo ciò che serve a mostrare: la variazione di stress e conoscenza (differenza tra prima e dopo). Le risposte corrette e le domande sbagliate di una prova non le ricontano: `EsameController` le legge dal `RisultatoEsame` che riceve dal gioco. Cosa lo studente può tentare, e perché no, lo chiedono al `GameEngine` (`statoDelCorso`, `puoTentareLaProvaIntermedia`, `puoTentareLEsameFinale`, `motivoDelRifiutoAllEsameFinale`): `UniversitaController` traduce lo `StatoCorso` nel colore del segnaposto e il motivo del rifiuto in un messaggio, e usa le soglie di `RegoleDiAmmissione` solo per scrivere i numeri nei testi. Per le azioni che cambiano la partita chiamano `GameEngine`, e leggono lo stato dello `Studente` per mostrarlo.

## Componenti grafici disegnati a mano
- `SfondoIllustrato` (e il caso `SfondoMappa`) — mostra un'immagine intera, ridimensionata con la finestra, prolungando i colori del bordo per riempire lo spazio che avanza;
- `SegnapostoLuogo` e `SegnapostoCorso` — i segnaposti su mappa e torre, con `Goccia` (il corpo) e `Lucchetto` (il simbolo "bloccato"); si posizionano e si ingrandiscono in frazioni dell'immagine, così restano giusti a ogni dimensione;
- `BarraStato` — una barra con nome e numero (stress, CFU, conoscenza), eventualmente con il massimo ("12 / 180");
- `TestoContornato` — una scritta con contorno, in stile fumetto, che scala con la finestra;
- `IngrandimentoSegnaposto` — l'ingrandimento comune ai due segnaposti: segue l'immagine su cui stanno e, con un'animazione breve, il passaggio del mouse o la scelta, tenendo fermo lo stesso punto;
- `PulsantiRisposta` — i pulsanti delle opzioni di una domanda, uguali nel quiz di studio e nelle prove d'esame;
- `Variazione` — formatta una variazione con il segno ("+5", "−2");
- `FormattatoreDescrizione` — riunisce in paragrafi le descrizioni spezzate a mano nel file dei corsi (classe di pura logica, testabile senza JavaFX).

## Font e modello di presentazione estendibile
- `Caratteri` registra i font del gioco leggendone il nome dal file stesso; `FamigliaCarattere` è l'enum che permette di scegliere il font da FXML con una parola.
- `Luogo` (enum) porta posizione, colore e un `Predicate<GameEngine>` che decide quando è disponibile: **OCP**, un nuovo luogo è una riga.
- `LuogoDiRelax` (record) elenca i luoghi di relax con i loro testi e l'attività associata: aggiungerne uno è una riga.
- `TestiEsame` compone le frasi della schermata di una prova (introduzione, titolo del risultato, riepilogo, CFU ottenuti, ripasso delle domande sbagliate) dai numeri che riceve: `EsameController` decide solo cosa mostrare in ogni fase. Due frasi le usano anche altre schermate, così sono scritte una volta sola: il titolo "Domanda X di Y" lo usa anche il quiz di studio (`StudioController`), e il messaggio "Stress troppo alto per l'esame finale" anche l'Università (`UniversitaController`). Come `RegoleDelGioco`, non importa JavaFX ed è testato.
- `RegoleDelGioco` costruisce il testo del pop-up delle regole leggendo numeri e nomi dei luoghi **dalle costanti del gioco**, non riscrivendoli (così resta coerente se una regola cambia). Non importa JavaFX, ma usa `Luogo`, che contiene un `Color`: i test non devono avviare l'interfaccia, anche se toccano una classe di JavaFX.

## Il modello avvisa le viste
I controller che mostrano valori che cambiano (`MappaController`, `BibliotecaController`, `StudioController`, `EsameController`, `RelaxController`) si registrano come `AscoltatoreDiPartita` tramite `Schermata`; quando la partita cambia, barre e luoghi bloccati si aggiornano da soli. `TitoloController`, `AccessoController` e `UniversitaController` non si registrano. È il pattern **Observer**.

## Risorse
Le viste `.fxml` e il foglio di stile `stile.css` stanno in `src/main/resources`, nel percorso che ricalca il package (`it/unicam/cs/mpgc/rpg129063/gui/`). I font stanno nella cartella `fonts/`, le immagini (`mappa_camerino.png`, `torre_universita.jpg`) e `corsi.xml`/`corsi.xsd` nella radice delle risorse. Tutto è caricato dal **classpath** (nessun percorso assoluto).

## Collegamenti con altri package
Usa il [Package Service](Package-Service) (`GameEngine`, osservatore) e legge lo stato del [Package Model](Package-Model) per mostrarlo. Usa anche il [Package Relax](Package-Relax) (`LuogoDiRelax` associa ogni luogo alla sua attività) e il [Package Persistence](Package-Persistence) (solo `GuiApp`, che crea i repository XML). Non è usato da nessun altro package: è il livello più esterno.

## Estendibilità
- **Nuova schermata**: un file FXML + un controller, agganciati alla navigazione in `GuiApp`.
- **Nuovo luogo**: una riga nell'enum `Luogo` (e, se ha una schermata propria, un `case` in `GuiApp`).
- Vedi [Estendibilità](Estendibilita) per l'elenco completo.
