# Principi SOLID

## A cosa serve questa pagina
Raccoglie le scelte di progettazione del progetto, spiegate una per una: quali principi e quali pattern sono stati applicati. Spiega anche dove si è scelto di *non* applicare un principio e perché, e dove una scelta ha un limite.

I principi non sono stati applicati ovunque per obbligo, ma dove risolvono un problema reale.

## Riepilogo

| Principio | Dove si vede meglio |
|---|---|
| **S** — una responsabilità per classe | i service separati, `RegoleDiAmmissione`, controller sottili |
| **O** — aperto all'estensione | `Difficolta`, `AttivitaRelax`, `Luogo`, `LuogoDiRelax`, `Esame` |
| **L** — sostituibilità | `EsameIntermedio` ed `EsameFinale` con `sostieni` `final` |
| **I** — interfacce piccole | `ReadRepository` / `Repository`, `AscoltatoreDiPartita` |
| **D** — dipendere dalle astrazioni | `AccessoService` e `ReadRepository`, `RelaxService` e `AttivitaRelax` |


---

# I principi SOLID

## S — Single Responsibility (una sola responsabilità)

### Cosa dice
Una classe deve avere **un solo motivo per cambiare**. Se per modificare due cose diverse bisogna toccare la stessa classe, quella classe fa troppo.

### Dove si vede
- **I service sono divisi per compito.** `VerificaService` conosce gli effetti della prova intermedia, `EsameService` quelli dell'esame finale, `StudioService` prepara le sessioni, `RelaxService` ha le regole dei relax, `AccessoService` quelle di accesso. Cambiare il premio di una prova tocca `VerificaService` e nient'altro.
- **Lo stato e le regole sono separati.** `Studente` descrive lo stato del giocatore, ma non decide a quali prove è ammesso: lo fa `RegoleDiAmmissione`. È lo stesso ragionamento dell'esempio visto a lezione, dove un `Libretto` non deve contenere la regola `puoLaurearsi()`.
- **La grafica non contiene regole.** `MappaController` mostra la mappa, `GameEngine` coordina il gioco, i service applicano le regole. Nessun controller decide quanto stress o conoscenza cambiano.
- **Un caso corretto durante lo sviluppo.** In una prima versione `UniversitaController` calcolava da solo lo stato di ogni corso e il motivo per cui l'esame finale era bloccato, confrontando la conoscenza con la soglia. Era una copia della regola di `EsameFinale`, scritta in ordine diverso: con poca conoscenza **e** stress critico la schermata diceva "servono punti di conoscenza", mentre l'esame rispondeva "bloccato dallo stress". Ora la regola sta solo in `RegoleDiAmmissione` (`motivoDelRifiutoAllEsameFinale`) e lo stato del corso in `GameEngine.statoDelCorso`, che restituisce un `StatoCorso`: il controller chiede e mostra, e la regola è coperta dai test.
- **Persino la traduzione tra posizione e indice è isolata.** Se le opzioni sono mescolate, se ne occupa `DomandaMescolata`, e non il controller né la `Domanda`.

### Vantaggi
Una regola ha un posto solo, quindi si trova subito e si cambia senza effetti collaterali.

### Limiti
`GameEngine` fa più cose (coordina, gestisce gli osservatori, tiene il segnale delle modifiche non salvate). Non le calcola, le **delega**, quindi resta una facciata e non una classe che fa tutto. Estrarre la gestione degli osservatori in una classe a parte sarebbe possibile ma, per un progetto di queste dimensioni, aggiungerebbe una classe per poco.

---

## O — Open/Closed (aperto all'estensione, chiuso alla modifica)

### Cosa dice
Aggiungere una funzionalità deve voler dire **aggiungere codice**, non modificarne di esistente. Ciò che già funziona e già è testato non va toccato.

### Dove si vede
| Per aggiungere... | Si fa... | Non si tocca |
|---|---|---|
| un livello di difficoltà | una riga in `Difficolta` | `Domanda`, `Studente`, i service |
| un'attività di relax | una classe che implementa `AttivitaRelax` | `RelaxService`, `Studente` |
| un luogo di relax | una riga in `LuogoDiRelax` e una in `Luogo` | `RelaxController`, la schermata |
| un tipo di esame | una sottoclasse di `Esame` (più i metodi in `GameEngine` e il collegamento in `GuiApp`) | il flusso `sostieni` |
| un corso, un argomento, una domanda | una voce in `corsi.xml` | tutto il codice Java |

### Vantaggi
Estendere il gioco è sicuro: non si rischia di rompere ciò che c'è già. Per le istruzioni complete vedi [Estendibilità](Estendibilita).

### Limiti
Un luogo con una **schermata propria** (come Biblioteca o Università) richiede anche un nuovo `case` nello `switch` di `GuiApp`. È una modifica al codice esistente. L'ho accettata perché riguarda la navigazione e non le regole del gioco, e i luoghi di relax, i più numerosi, sono gestiti in modo generico dal ramo `default` senza modifiche.

---

## L — Liskov (sostituibilità)

### Cosa dice
Una sottoclasse deve poter essere usata **al posto della classe madre** senza sorprese. Chi usa un `Esame` non deve sapere, né preoccuparsi, se è intermedio o finale.

### Dove si vede
`EsameIntermedio` ed `EsameFinale` estendono `Esame`. Il metodo `sostieni` è **`final`**: il flusso (controllo dell'ammissione, correzione, esito) è fisso e nessuna sottoclasse può cambiarlo. Le sottoclassi possono solo riempire i punti previsti (`ammette`, `applicaCorretta`, `applicaErrata`, `superata`).

Quando la GUI passa un `Esame` a `EsameController`, non sa di quale tipo sia: il comportamento è sempre quello del contratto.

### Vantaggi
La struttura garantisce l'**ordine dei passi**: ogni prova controlla l'ammissione, corregge e restituisce un `RisultatoEsame` allo stesso modo, e nessuna sottoclasse può cambiarlo. Cosa succede dentro ogni passo (chi è ammesso, l'effetto di ogni risposta, quante ne servono) lo decide la sottoclasse, quindi rispettare il contratto resta una responsabilità di chi la scrive. Per questo il contratto è scritto nel Javadoc di ogni *hook* (riassunto nel [Package Model](Package-Model)): ad esempio `superata` deve andare "a scalare", altrimenti `corretteNecessarie()` mostrerebbe una soglia sbagliata.

### Dettaglio
`EsameFinale` ridefinisce `motivoDelRifiuto` per distinguere "stress troppo alto" da "conoscenza insufficiente". È una variazione prevista dal contratto, perché restituisce ancora un esito di prova non svolta (`BLOCCATO_DA_STRESS` o `NON_AMMESSO`). Se restituisse `SUPERATO` violerebbe il contratto: una prova mai fatta risulterebbe superata.

---

## I — Interface Segregation (interfacce piccole)

### Cosa dice
Meglio più interfacce piccole e mirate che una sola grande. Nessuna classe deve essere costretta a dipendere da operazioni che non usa.

### Dove si vede
- **I repository sono due.** `ReadRepository` ha `findById` e `findAll`; `Repository` la estende aggiungendo `save`. I corsi sono un dato che non si modifica durante il gioco, quindi `XmlCorsoRepository` implementa solo la lettura, senza un `save` finto da far fallire. `AccessoService` legge soltanto, quindi chiede solo un `ReadRepository`.
- **L'osservatore è minimo.** `AscoltatoreDiPartita` ha un solo metodo, `partitaCambiata()`, ed è `@FunctionalInterface`: i controller lo implementano con un riferimento a metodo.
- **L'attività di relax ha un solo metodo.** `AttivitaRelax.esegui(Studente)`.

### Vantaggi
Ogni classe vede solo ciò che le serve e non può usarlo male. Nei test si può costruire un repository finto con due metodi, invece di doverne implementare uno intero.

---

## D — Dependency Inversion (dipendere dalle astrazioni)

### Cosa dice
Le classi che contengono le regole devono dipendere da **interfacce**, non da classi concrete che contengono dettagli tecnici (file, database, grafica).

### Dove si vede
- **`AccessoService` dipende da `ReadRepository`**, non da `XmlStudenteRepository`: non sa che i salvataggi sono in XML. Nei test gli si passa un archivio finto costruito a mano.
- **`RelaxService` dipende da `AttivitaRelax`**, non da `Sport` o `Videogiochi`.
- **`GameEngine` dipende da `AscoltatoreDiPartita`**, non dai controller JavaFX: il gioco non conosce la grafica.
- **I repository concreti si scelgono in un punto solo**: `GuiApp` crea quelli XML e li passa agli altri come interfacce. I tre service interni li crea `GameEngine` (vedi il limite qui sotto).

### Vantaggi
Il dominio e i service si possono usare e testare senza file e senza grafica. Cambiare tecnologia (JSON, database, un'altra interfaccia) significa scrivere una nuova implementazione, senza toccare le regole.

### Limiti
`GameEngine` crea i suoi tre service con `new`, nel costruttore: dipende direttamente da `VerificaService`, `EsameService` e `RelaxService`. Si potrebbero iniettare dall'esterno, ma non c'è un caso reale in cui debbano cambiare, e i test li usano così come sono. Vedi la sezione seguente.

---

# Altri principi applicati

- **Incapsulamento.** `Studente` ha campi privati, restituisce collezioni in sola lettura e mantiene i valori nei limiti. I due metodi che applicano gli effetti di una risposta sono visibili solo dentro il package, e non pubblici, perché la GUI non deve chiamarli.
- **Niente duplicazioni (DRY).** I numeri degli effetti di una risposta stanno in un punto solo, `Difficolta`; lo studio e l'esame finale li applicano con gli stessi due metodi, mentre la prova intermedia ne applica solo la parte sullo stress. Il testo delle regole mostrato al giocatore (`RegoleDelGioco`) legge le soglie dalle costanti, quindi non si disallinea se una regola cambia. Nella GUI, i pulsanti delle risposte di studio ed esame si creano in un punto solo (`PulsantiRisposta`), e i due segnaposti si ingrandiscono con la stessa classe (`IngrandimentoSegnaposto`).
- **Errori con un tipo preciso.** I repository segnalano i problemi dei file con `PersistenzaException` e chi li usa cattura solo quella: un bug non viene scambiato per un salvataggio rovinato (vedi [Package Persistence](Package-Persistence)).
- **Controller sottili.** `EsameController` decide cosa mostrare in ogni fase della prova; le frasi (introduzione, riepilogo, ripasso) le compone `TestiEsame`, che si testa senza aprire finestre, e i numeri della correzione arrivano dal `RisultatoEsame`: la prova si corregge in un posto solo.
- **Codice che si legge come prosa, con i tipi giusti.** Il gioco chiede `studente.conoscenzaIn(corso)` e `studente.haSuperato(corso)`, non `getConoscenza(corso.getNome())`: si legge come una frase, e passare per sbaglio il nome di un argomento non compila.
- **Uguale non vuol dire duplicato.** La prova intermedia e l'esame finale hanno oggi la stessa soglia di superamento (60%), ma ognuna la tiene nella sua classe: è una decisione di ciascuna prova e potrà cambiare per una sola (vedi [Package Model](Package-Model)).
- **Fail-fast.** Dati sbagliati vengono rifiutati subito: i costruttori di `Studente`, `Corso`, `Argomento`, `Domanda` ed `Esame` validano, `corsi.xml` è controllato con uno schema prima di costruire oggetti.
- **Niente numeri magici.** Soglie, penalità e limiti sono costanti con nome, nella classe che possiede la regola.

---

# Le scelte di non-applicazione

Capire quando **non** applicare un principio fa parte della progettazione. Queste sono le scelte volute.

## Nessuna interfaccia sopra `GameEngine`
**Cosa sarebbe stato.** Un'interfaccia che `GameEngine` implementa, e controller che dipendono dall'interfaccia.

**Perché no.** `GameEngine` è unico e non ha alternative: un'interfaccia con una sola implementazione sarebbe un'astrazione senza motivo, da mantenere senza che serva a nulla. Le interfacce sono state messe dove le cose **variano davvero**: i repository (XML oggi, altro domani), le attività di relax, l'osservatore.

**Il costo.** I controller dipendono da una classe concreta, e i test dei controller (che non ci sono) richiederebbero un motore vero. La logica è invece testata a livello di service e dominio, senza grafica.

## `GameEngine` crea i suoi service con `new`
**Perché.** I tre service non hanno alternative e non ci sono casi in cui il gioco debba usarne di diversi. Iniettarli dal costruttore aggiungerebbe codice di assemblaggio senza vantaggio concreto.

**Il costo.** Non si può sostituire un service nei test del motore. Nei test si usa quello reale, che è semplice e senza dipendenze esterne.

## Nessun `Professore` e nessuna superclasse `Persona`
**Perché.** Non esiste un secondo personaggio con cui lo studente condivida stato, quindi una superclasse comune `Persona` raccoglierebbe quasi nulla e le sottoclassi dovrebbero ignorare metà di ciò che ereditano (contro l'ISP). Per lo stesso motivo non c'è una classe `Professore`: avrebbe avuto solo nomi finti e l'unico compito di creare l'esame (`new EsameFinale(corso)`). Il "livello finale" della materia **è l'esame**: `GameEngine` tiene l'elenco dei corsi (`getCorsi()`) e crea direttamente le prove.

## `Domanda` non ha sottoclassi per difficoltà
**Perché.** Le tre difficoltà differivano solo per dei numeri, non per comportamento. Inizialmente erano tre sottoclassi, poi sono state sostituite dall'enum `Difficolta`. L'ereditarietà serve quando cambia il **comportamento**, non per rappresentare dati diversi.

## Nessuna validazione dello schema sul salvataggio
**Perché.** Il file dei corsi è fisso e noto in anticipo, quindi si controlla con uno schema. Il salvataggio cambia a ogni mossa; conta di più che la scrittura sia sicura (file temporaneo, poi rinomina) e che la lettura sia tollerante verso i vecchi formati. Vedi [Package Persistence](Package-Persistence).
