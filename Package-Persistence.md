# Package `persistence`

## A cosa serve
Il package `persistence` fa da **ponte tra i file e gli oggetti del gioco**: legge i corsi da `corsi.xml` e legge e scrive i salvataggi in `salvataggio.xml`.

Il resto del progetto, a parte `GuiApp` che sceglie le implementazioni, non sa che esiste l'XML. Il [Package Model](Package-Model) lavora con oggetti Java, i service chiedono i dati a un'interfaccia, e solo questo package conosce il formato dei file e come leggerlo. Se un giorno i dati stessero in un database, cambierebbe solo questo package.

## Come è fatto
Due interfacce che descrivono cosa si può fare con i dati, e due classi che lo fanno con l'XML.

| Elemento | Tipo | Ruolo |
|---|---|---|
| `ReadRepository` | interfaccia | Contratto per **leggere** dati |
| `Repository` | interfaccia | Contratto per leggere **e scrivere** dati |
| `XmlCorsoRepository` | classe | Legge i corsi (sola lettura) |
| `XmlStudenteRepository` | classe | Legge e scrive i salvataggi |

I dati sono di due tipi con esigenze diverse, e sono trattati in modo diverso.

| | Corsi | Salvataggi |
|---|---|---|
| Cosa sono | il contenuto del gioco, uguale per tutti | lo stato di una partita, diverso per ogni giocatore |
| Dove stanno | dentro il progetto (risorse) | su un file creato durante il gioco |
| Cambiano? | no, mai durante il gioco | a ogni salvataggio |
| Cosa serve | lettura, con controllo severo del formato | lettura e scrittura, senza perdere dati |
| Classe | `XmlCorsoRepository` | `XmlStudenteRepository` |

---

## `ReadRepository` e `Repository`

### A cosa servono
Descrivono come il resto del gioco chiede i dati, senza dire da dove vengono.

`ReadRepository<T, ID>` offre due operazioni:
- `findById(ID)`: restituisce l'elemento con quell'identificatore, oppure un `Optional` vuoto se non c'è;
- `findAll()`: restituisce tutti gli elementi, oppure una lista vuota se non ce ne sono.

`Repository<T, ID>` **estende** `ReadRepository` e aggiunge una sola operazione, `save(T)`: se esiste già un elemento con lo stesso identificatore lo sostituisce, senza aggiungerne un secondo, e lascia com'erano gli altri.

### Cosa deve rispettare ogni repository
Queste regole sono scritte nel Javadoc delle due interfacce, perché il resto del gioco conta su di esse. Valgono per i repository di oggi e per quelli che si aggiungeranno (ad esempio uno in JSON):
- non si restituisce mai `null`: al suo posto un `Optional` vuoto o una lista vuota;
- se i dati non si riescono a leggere o a scrivere si lancia una `PersistenzaException`, e nessun'altra eccezione: `AccessoService` e `MappaController` catturano soltanto quella (vedi più sotto, *Perché un'eccezione con un tipo suo*);
- `save` sostituisce e non duplica: la matricola identifica una sola partita.

### Perché due interfacce
Chi deve solo leggere non deve poter scrivere. I corsi non vanno mai modificati durante il gioco, quindi `XmlCorsoRepository` implementa solo `ReadRepository`: non ha un `save` da implementare a vuoto o da far fallire. `AccessoService` legge i salvataggi ma non li scrive, quindi chiede un `ReadRepository`. Questo è il principio di **segregazione delle interfacce**: ognuno vede solo ciò che gli serve.

### Perché sono generiche
Le interfacce non parlano di studenti o corsi: `T` è il tipo dell'elemento e `ID` il tipo dell'identificatore. Per i corsi l'identificatore è il nome, per gli studenti la matricola.

---

## `XmlCorsoRepository`

### A cosa serve
Carica i corsi, con argomenti, descrizioni e domande, da `corsi.xml`.

### Come funziona
1. **apre `corsi.xml` dalle risorse** del progetto (il classpath, non un percorso sul disco), quindi funziona su qualunque computer e anche dentro un `.jar`;
2. **lo legge** come albero XML (DOM);
3. **lo controlla con `corsi.xsd`**: lo schema stabilisce quali elementi e attributi sono obbligatori e quali valori sono ammessi;
4. **solo se il controllo riesce**, costruisce gli oggetti `Corso`, `Argomento`, `Domanda`;
5. li tiene in memoria. `findById` e `findAll` rispondono da lì, senza rileggere il file.

### Perché controlla prima con lo schema
Un file con un corso senza CFU, una difficoltà inesistente o una domanda senza opzioni viene **rifiutato subito, all'avvio**, con un messaggio chiaro che dice cosa non va. Senza il controllo, il problema emergerebbe più tardi e in modo meno comprensibile (una domanda senza risposte a metà di un esame). È il principio **fail-fast**.

### Cosa succede se qualcosa va storto
| Problema | Risultato |
|---|---|
| `corsi.xml` o `corsi.xsd` non trovato | `PersistenzaException` che indica la risorsa |
| il file non rispetta lo schema | `PersistenzaException` con il messaggio dello schema |
| altro errore di lettura | `PersistenzaException` che indica il file |
| un valore che lo schema ammette ma il dominio rifiuta | l'`IllegalArgumentException` del costruttore di dominio (`Corso`, `Domanda`...) |

### Dettagli da conoscere
- Il caricamento avviene **una volta sola**, alla creazione dell'oggetto (in `GuiApp`, all'avvio). Un errore nel file impedisce al gioco di partire, ed è voluto: meglio fermarsi subito che giocare con dati sbagliati.
- I corsi restituiti da `findAll` sono una **copia** della lista: chi li riceve non può alterare quella interna.

---

## `XmlStudenteRepository`

### A cosa serve
Salva e ricarica le partite su `salvataggio.xml`. Una partita è identificata dalla **matricola** dello studente.

### Cosa offre
- `findAll()` e `findById(matricola)`: leggono il file e ricostruiscono gli studenti;
- `save(studente)`: scrive lo studente nel file.

### Come funziona la lettura
1. **se il file non esiste**, restituisce una lista vuota (non è un errore): chi gioca per la prima volta non ha ancora salvato nulla;
2. se esiste, lo legge e per ogni studente crea un `Studente` nuovo, poi ne ripristina stress, CFU, conoscenze e corsi superati;
3. se il file non si legge, non è XML valido o contiene dati che `Studente` rifiuta (ad esempio uno stress che non è un numero), lancia una `PersistenzaException`. `AccessoService` la trasforma nel motivo `SALVATAGGI_ILLEGGIBILI` (vedi [Package Service](Package-Service)).

Lo studente viene ricostruito con i **normali metodi pubblici** di `Studente`, come se si stesse giocando. Il dominio non ha un costruttore o un metodo speciale per la persistenza, e i valori ripristinati passano per gli stessi controlli (limiti 0-100, valori non negativi).

### Come funziona il salvataggio
1. legge il file esistente e tiene da parte i dati degli **altri studenti**;
2. toglie quelli della matricola che si sta salvando (verranno sostituiti);
3. costruisce un nuovo documento con gli studenti tenuti da parte più quello aggiornato;
4. **lo scrive su un file temporaneo** (`salvataggio.xml.tmp`);
5. **rinomina** il file temporaneo in `salvataggio.xml`, in un'unica operazione "tutto o niente" del sistema operativo (`Files.move` con `ATOMIC_MOVE`).

### Perché si scrive su un file temporaneo
Se il gioco si chiude, o il computer si spegne, a metà scrittura, un file scritto direttamente resterebbe a pezzi. Con il file temporaneo, `salvataggio.xml` è **sempre completo**: o contiene ancora il salvataggio precedente, o contiene già il nuovo. Non esiste una via di mezzo.

### Altre protezioni
- **Gli altri studenti non si perdono.** Salvare una partita non cancella quelle presenti nel file.
- **Un file corrotto non viene sovrascritto.** Se la lettura iniziale fallisce, `save` lancia un'eccezione prima di scrivere qualsiasi cosa, quindi i dati restano com'erano.
- **I vecchi salvataggi si caricano.** Un file scritto da una versione precedente (con la conoscenza come numero unico invece che per corso, o senza i corsi superati) si legge senza errori, trattando i dati mancanti come vuoti.

### Perché un'eccezione con un tipo suo
Entrambi i repository segnalano i problemi dei file con **`PersistenzaException`** e catturano solo le eccezioni che la lettura e la scrittura possono davvero lanciare (`IOException`, `SAXException`, `ParserConfigurationException`, `TransformerException`), non un generico `Exception`. Chi usa un repository (`AccessoService`, `MappaController`) cattura **solo** `PersistenzaException`: così un errore di programmazione, ad esempio una `NullPointerException`, non viene scambiato per "salvataggio illeggibile" e non resta nascosto dietro un messaggio sbagliato.

### Dove sta il file
Il percorso è un parametro del costruttore. `GuiApp` usa `salvataggio.xml`, un percorso **relativo**: il file nasce nella cartella da cui si avvia il gioco, senza percorsi assoluti legati a un computer. Non è tracciato da git (vedi [Organizzazione dei Dati](Organizzazione-dei-Dati)).

---

## Flussi principali

### Il gioco si avvia
1. `GuiApp` crea `XmlCorsoRepository` con il nome della risorsa `corsi.xml`;
2. il repository legge il file, lo controlla con lo schema e costruisce i corsi;
3. se qualcosa non va, il gioco non parte e l'errore, con il messaggio che dice cosa correggere, compare nella console;
4. `GuiApp` passa i corsi a `GameEngineFactory`, che li registra nel gioco.

### Il giocatore inizia una nuova partita
1. `AccessoService.nuovaPartita` chiede a `XmlStudenteRepository.findById(matricola)` se esiste già un salvataggio;
2. se il file non esiste, la risposta è "nessuno": la partita può iniziare;
3. se esiste uno studente con quella matricola, `AccessoService` rifiuta con `MATRICOLA_GIA_USATA`.

### Il giocatore salva
1. preme SALVA sulla mappa e `MappaController` esegue l'azione di salvataggio che gli ha passato `GuiApp`, cioè `salvataggi.save(studente)`;
2. `XmlStudenteRepository` riscrive il file con la procedura sopra (file temporaneo, poi rinomina);
3. se tutto va bene, il gioco segna la partita come salvata e mostra "Partita salvata!";
4. se qualcosa fallisce, compare "Salvataggio non riuscito" e il gioco non si chiude da solo.

---

## Cosa è verificato dai test
- **Salva e ricarica**: uno studente con stress, CFU, conoscenze e corsi superati torna uguale dopo il salvataggio, usando una cartella temporanea.
- **Formati vecchi**: un salvataggio con la conoscenza unica o senza i corsi superati si carica senza errori.
- **I corsi veri**: il test di una partita intera carica il `corsi.xml` reale, quindi controlla anche che passi la validazione.

## Limiti di questa scelta
Sono accettabili per un gioco con pochi salvataggi, e vanno conosciuti:
- il file viene **riscritto per intero** a ogni salvataggio, e riletto per intero a ogni ricerca;
- non c'è gestione dell'**accesso contemporaneo**: due copie del gioco aperte insieme potrebbero sovrascriversi;
- il salvataggio non ha un numero di versione e non è controllato con uno schema, perché sono dati che cambiano a ogni mossa (vedi [Organizzazione dei Dati](Organizzazione-dei-Dati));
- il contatore dei relax usati non è salvato (vedi [Limiti Noti](Limiti-Noti)).

## Principi SOLID nel package
- **ISP**: `ReadRepository` (solo lettura) e `Repository` (lettura e scrittura) sono separate; ognuno dipende da ciò che usa.
- **DIP**: i service dipendono dalle interfacce, non dalle classi XML. `AccessoService` riceve un `ReadRepository` dal costruttore.
- **LSP**: qualunque `Repository` è usabile dove serve un `ReadRepository`, perché lo estende.
- **SRP**: lettura dei corsi e gestione dei salvataggi sono due classi separate, con esigenze diverse.
- Il quadro completo è in [Principi SOLID](Principi-SOLID).

## Estendibilità
Per cambiare tecnologia (JSON, un database, un servizio remoto):
1. scrivi una nuova classe che implementa `Repository<Studente, String>` (o `ReadRepository<Corso, String>`);
2. cambia l'istanza creata in `GuiApp`, l'unico punto in cui si sceglie l'implementazione.

I service, il dominio e i controller non cambiano, perché conoscono solo le interfacce. Il formato attuale dei file è descritto in [Organizzazione dei Dati](Organizzazione-dei-Dati).

## Collegamenti con altri package
- costruisce e ricostruisce le entità del [Package Model](Package-Model): `Corso`, `Argomento`, `Domanda` e `Studente`;
- è usato dal [Package Service](Package-Service) (`AccessoService`) tramite l'astrazione `ReadRepository`;
- le implementazioni concrete sono scelte in `GuiApp` ([Package GUI](Package-GUI)), la radice di composizione.
