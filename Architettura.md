# Architettura

## I livelli

```
it.unicam.cs.mpgc.rpg129063
├── model         entità e regole di dominio
├── relax         attività di relax (Strategy)
├── service       logica di gioco e coordinamento (facciata GameEngine, Observer)
├── persistence   repository XML (astrazioni + implementazioni)
└── gui           JavaFX; gui.controller = controller delle schermate
```

- **model** — `Studente`, `Corso`, `Argomento`, `Domanda` (+ enum `Difficolta`), `DomandaMescolata`, `Esame` con `EsameIntermedio`/`EsameFinale`, `EsitoEsame`, `RisultatoEsame`, `StatoCorso`, `RegoleDiAmmissione`.
- **relax** — l'interfaccia `AttivitaRelax` e le strategie `Sport`, `UscitaConAmici`, `Videogiochi`.
- **service** — `GameEngine`, `VerificaService`, `EsameService`, `StudioService`, `RelaxService`, `AccessoService`, la factory `GameEngineFactory` e l'osservatore `AscoltatoreDiPartita`.
- **persistence** — le astrazioni `ReadRepository`/`Repository` e le implementazioni `XmlCorsoRepository` (sola lettura, validata con XSD) e `XmlStudenteRepository` (lettura/scrittura).
- **gui** — le viste FXML, i controller e i componenti grafici.

## La regola delle dipendenze
I livelli dipendono l'uno dall'altro **in una sola direzione**, dall'esterno verso l'interno, e senza cicli.

- `model` non importa nessun altro package.
- `relax` e `persistence` importano solo `model`.
- `service` importa `model`, `relax` e `persistence`.
- `gui` importa tutti gli altri ed è l'**unico** che usa JavaFX.

Questa regola si controlla: basta cercare gli `import` di ogni package, e nessun package diverso da `gui` importa nulla di JavaFX.

Il vantaggio è pratico. Poiché il dominio e i service non conoscono la grafica né i file, si possono usare e testare senza aprire una finestra e senza toccare il disco. Per lo stesso motivo si può cambiare l'interfaccia, o il formato dei salvataggi, senza modificare le regole del gioco.

## Come parte il gioco
1. `GuiApp` (la classe con il `main`) crea i due repository: quello dei corsi, che legge e controlla `corsi.xml`, e quello dei salvataggi. Se `corsi.xml` non è valido, il gioco non parte e l'errore, con il messaggio che dice cosa correggere, compare nella console;
2. mostra la schermata del titolo, dandole l'azione da eseguire quando si preme Invio: aprire l'accesso;
3. dall'accesso, il giocatore inizia una partita nuova o ne carica una, e `GuiApp` prepara un `GameEngine` con lo studente e i corsi;
4. da lì il giocatore si muove tra mappa, biblioteca, università e luoghi di relax. Ogni cambio di schermata è deciso da `GuiApp`.

## Il modello avvisa le viste

Le schermate mostrano valori che cambiano mentre si gioca (stress, CFU, conoscenza, luoghi sbloccati). Il problema è come fanno ad accorgersene senza che la logica di gioco debba conoscere la grafica.

La soluzione è il pattern Observer, che funziona come un'iscrizione alle notifiche:

- `GameEngine` mantiene una lista di "iscritti": oggetti che implementano l'interfaccia `AscoltatoreDiPartita`, un solo metodo `partitaCambiata()`. Non sa chi siano né cosa faranno quando vengono avvisati.
- I controller che mostrano valori che cambiano (mappa, biblioteca, studio, esame, relax) si iscrivono quando la loro schermata viene caricata, tramite `Schermata.seguiLaPartita`, passando un metodo che rilegge i dati dello studente e aggiorna le barre. Titolo, accesso e università non si iscrivono: non hanno valori da aggiornare mentre sono aperte.
- Quando il giocatore compie un'azione che cambia lo stato (rispondere a una domanda, rilassarsi, svolgere una prova o un esame), `GameEngine` esegue l'azione e chiama `partitaCambiata()` su tutti gli iscritti. Le barre si aggiornano da sole, senza che nessuno debba ricordarsi di farlo. Una prova non svolta (per esempio per stress troppo alto) non cambia nulla e quindi non avvisa nessuno.
- Quando la schermata viene sostituita da un'altra, il controller si cancella dalla lista. `GameEngine` vive per tutta la partita, mentre i controller vengono ricreati a ogni cambio di schermata: senza la cancellazione la lista accumulerebbe controller di schermate non più visibili, avvisati inutilmente e mai liberati dalla memoria. `Schermata` gestisce tutto questo in un punto solo, rimuovendo l'iscrizione non appena il nodo radice esce dalla finestra.

Il vantaggio è che la dipendenza va in un solo verso: la grafica conosce il gioco, mentre il gioco conosce soltanto l'interfaccia `AscoltatoreDiPartita`. Sostituire la GUI, o aggiungere un secondo osservatore (per esempio un registro delle azioni), non richiede di toccare la logica.

## Radice di composizione

### Il problema
Qualcuno deve creare gli oggetti concreti (i repository XML, i service, i controller) e collegarli. Se lo facesse ogni classe per conto suo, ogni dipendenza sarebbe fissata dentro le classi, e le schermate dovrebbero conoscersi tra loro per poter passare dall'una all'altra.

### La soluzione
`GuiApp` è la **radice di composizione**: è il punto che crea le implementazioni concrete (i repository XML, `AccessoService`, `StudioService`) e i controller, e le passa agli altri sotto forma di astrazioni e di *callback*, cioè azioni da eseguire al momento giusto. I tre service interni al gioco (verifica, esame, relax) li crea invece `GameEngine` stesso (vedi [Principi SOLID](Principi-SOLID)).

Un esempio è `MappaController`. Riceve dal costruttore:
- il `GameEngine` con cui lavorare;
- l'azione di salvataggio, cioè `salvataggi.save(studente)`;
- l'azione per chiudere il gioco;
- cosa fare quando il giocatore sceglie un luogo.

Il controller non sa **come** si salva, né **come** si cambia schermata, né dove sta la biblioteca: chiama le azioni che gli sono state date. Le schermate non si conoscono tra loro, ognuna riceve dal costruttore "cosa fare dopo", e la navigazione è decisa solo in `GuiApp`.

Per cambiare il percorso del gioco, per esempio mettere una schermata in più tra due esistenti, si modifica `GuiApp` e nessun controller.

### Come si carica una schermata
`CaricatoreFxml` carica un file FXML e lo collega al controller **già costruito** da chi lo chiama (con `setControllerFactory`). Così il controller riceve dal costruttore ciò che gli serve, invece di essere obbligato a un costruttore vuoto e di doversi procurare da solo le sue dipendenze.

### La chiusura della finestra
`GuiApp` intercetta anche la X della finestra, e la fa comportare come il pulsante ESCI: porta alla mappa, che chiede di salvare se ci sono modifiche non salvate.

## MVC con FXML
L'interfaccia segue il modello **Model-View-Controller**, con tre ruoli distinti.

| Ruolo | Cosa è nel progetto | Cosa fa |
|---|---|---|
| **Vista** | i file `.fxml` in `resources/.../gui/` e il CSS | descrive come appare una schermata |
| **Controllo** | i controller `@FXML` in `gui.controller` | riceve i clic e li inoltra al gioco |
| **Modello** | il dominio e i service | contiene le regole e lo stato, e avvisa le viste con l'Observer |

I controller sono **sottili**: non contengono regole di gioco, cioè non decidono quanto cambiano stress e conoscenza né chi supera un esame. Per le azioni che cambiano la partita chiedono al `GameEngine` di agire, e mostrano il risultato leggendo lo stato dello `Studente`; calcolano soltanto ciò che serve a mostrarlo (per esempio la differenza tra lo stress prima e dopo). Le regole stanno nei service e nel dominio, dove sono testate.

## Un'azione dal clic alla barra
Per mostrare come i livelli collaborano, ecco cosa succede quando il giocatore risponde a una domanda di studio.

1. **Vista.** Il giocatore clicca una risposta; il pulsante è stato creato da `StudioController`;
2. **Controllo.** `StudioController` chiama `GameEngine.studia(...)`. Non sa come si calcolano gli effetti;
3. **Coordinatore.** `GameEngine` controlla il corso e passa la risposta allo `Studente`;
4. **Modello.** `Studente.rispondi` valuta la risposta e applica gli effetti su stress e conoscenza, secondo la `Difficolta`;
5. **Notifica.** `GameEngine` avvisa gli osservatori;
6. **Vista.** Ogni controller iscritto rilegge i valori e aggiorna le sue barre.

Il flusso attraversa tutti i livelli. Il dominio non sa nulla di ciò che sta sopra; i controller, invece, chiamano `GameEngine` per le azioni e leggono direttamente lo stato dello `Studente` per mostrarlo.

## Perché questa architettura
- **La grafica si può cambiare** senza toccare le regole: un'altra interfaccia riuserebbe gli stessi service.
- **Le regole si testano senza interfaccia**: i test non aprono finestre (vedi [Testing](Testing)).
- **Ogni regola ha un posto solo**, quindi cambiarla non ha effetti in altre parti.
- **Il gioco si estende aggiungendo codice**, non modificandolo (vedi [Estendibilità](Estendibilita)).

I principi di progettazione dietro queste scelte, e i casi in cui si è scelto di non applicarli, sono in [Principi SOLID](Principi-SOLID).

