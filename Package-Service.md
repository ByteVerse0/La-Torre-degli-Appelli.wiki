# Package `service`

## A cosa serve
Il package `service` è il **livello che fa funzionare il gioco**, si decide cosa succede quando il giocatore studia, sostiene una prova, si rilassa o inizia una partita.


## Come è fatto
Le classi si dividono in quattro gruppi, in base al loro ruolo.

| Gruppo | Classi | Ruolo |
|---|---|---|
| **Coordinatore** | `GameEngine`, `GameEngineFactory` | Ricevono le richieste della GUI e le smistano |
| **Applicano le regole** | `VerificaService`, `EsameService`, `StudioService`, `RelaxService` | Ognuno conosce una parte delle regole del gioco |
| **Entrata in partita** | `AccessoService`, `AccessoNonRiuscitoException` | Regole per iniziare o riprendere una partita |
| **Notifica** | `AscoltatoreDiPartita` | Permette alla GUI di sapere quando la partita cambia |



---

## `GameEngine`

### A cosa serve
È il punto d'ingresso della logica di gioco. Per le azioni che cambiano la partita (studiare, rilassarsi, sostenere una prova o un esame) i controller della GUI non chiamano direttamente `Studente`, i service o gli esami: le chiedono a `GameEngine`, che sa a chi passare ogni richiesta. È una **facciata** (pattern Facade): un'unica interfaccia semplice davanti a diverse classi interne.

Non è però l'unico canale verso il gioco. I controller leggono lo stato dello `Studente` (stress, conoscenza, CFU) con `getStudente()` per mostrarlo, `AccessoController` usa `AccessoService` direttamente, e `EsameController` riceve l'`Esame` da `GuiApp`.

### Perché esiste
Senza di lui ogni controller dovrebbe conoscere `VerificaService`, `EsameService`, `RelaxService`, lo studente e l'ordine in cui chiamarli. Il percorso di un'azione sarebbe scritto in più punti della GUI, e ogni cambio di regola obbligherebbe a modificare più controller.

### Cosa tiene
Lo `Studente` che sta giocando, i `Corso` registrati (nell'ordine in cui sono stati registrati), i tre service interni (verifica, esame, relax), la lista degli osservatori e il segnale "modifiche non salvate".

### Cosa offre
- **Azioni**, che cambiano la partita:
  - `studia`: il giocatore risponde a una domanda di studio;
  - `creaProvaIntermedia` / `tentaProvaIntermedia` e `creaEsameFinale` / `tentaEsameFinale`: preparano una prova nuova e ne correggono le risposte, restituendo un `RisultatoEsame`;
  - `rilassati`: il giocatore fa un'attività di relax.
- **Domande sullo stato**, che non cambiano nulla:
  - `corsiConProvaDisponibile`, `corsiConEsameDisponibile`: quali corsi il giocatore può affrontare adesso;
  - `puoTentareLaProvaIntermedia`, `puoTentareLEsameFinale`: se il giocatore può affrontare adesso una prova di un corso (il corso deve avere domande e valgono le `RegoleDiAmmissione`);
  - `motivoDelRifiutoAllEsameFinale`: perché un esame finale è precluso (`BLOCCATO_DA_STRESS` o `NON_AMMESSO`), con la stessa regola che usa l'esame;
  - `statoDelCorso`: lo `StatoCorso` di un corso (bloccato, prova, esame, superato), che la GUI mostra con i colori dei segnaposti;
  - `puoRilassarsi`, `haEsauritoIRelax`: se il relax è possibile;
  - `isCorsoSuperato`, `haCompletatoTuttiICorsi`, `cfuTotaliDeiCorsi`: a che punto è il giocatore.
- **Osservatori**: `aggiungiAscoltatore`, `rimuoviAscoltatore`.
- **Salvataggio**: `haModificheNonSalvate`, `segnaComeSalvata`.

### Cosa fa quando arriva un'azione
Ogni azione segue la stessa sequenza. Esempio con `studia`:
1. controlla che il corso sia tra quelli registrati (altrimenti `IllegalArgumentException`);
2. passa la risposta a `Studente.rispondi`, che applica gli effetti su stress e conoscenza;
3. dice a `RelaxService` che c'è stata una risposta di studio (serve a ricaricare i relax, vedi sotto);
4. segna che la partita ha modifiche non salvate;
5. avvisa gli osservatori, così la GUI aggiorna le barre.

Per le prove e gli esami la sequenza è uguale, con una differenza: se la prova **non viene svolta** (giocatore non ammesso o bloccato dallo stress) non cambia nulla, quindi i relax non vengono ricaricati e nessun osservatore viene avvisato. Lo decide `EsitoEsame.isSvolto()`.

### Cosa NON fa
Non sa quanto stress toglie una risposta, né quando un esame è superato, né quanti relax restano. Quelle regole stanno nel dominio e negli altri service. `GameEngine` coordina, non decide.

### Dettagli da conoscere
- **Notifica sicura.** Quando avvisa gli osservatori scorre una *copia* della lista: se un osservatore si toglie mentre viene avvisato, non si rompe nulla (c'è un test dedicato).
- **Modifiche non salvate.** Ogni cambiamento mette il segnale a vero. Chi salva la partita lo comunica con `segnaComeSalvata`. La mappa lo usa per decidere se chiedere "vuoi salvare?" prima di uscire.
- **Costante.** `CFU_PER_LA_LAUREA = 180`: i CFU necessari alla laurea, usati per la barra dei CFU e per i testi.
- **Nessuna interfaccia sopra `GameEngine`.** È una scelta voluta, spiegata in [Principi SOLID](Principi-SOLID).

---

## `VerificaService`

### A cosa serve
Applica le **conseguenze di una prova intermedia** dopo che è stata corretta.

### Come funziona
1. chiede all'esame di correggersi (`Esame.sostieni`), che aggiorna già lo stress risposta per risposta e restituisce un `RisultatoEsame`;
2. guarda l'esito del risultato, e poi lo restituisce com'è:
   - **superata** → +5 di conoscenza nel corso;
   - **non superata** → +10 di stress;
   - **non svolta** → non fa nulla.

### Perché è separato
La correzione risposta per risposta sta nell'esame, mentre l'effetto *complessivo* (premio o penalità) è una regola del gioco, non dell'esame. I due numeri sono costanti con nome in questa classe, quindi si cambiano in un punto solo.

---

## `EsameService`

### A cosa serve
Applica le **conseguenze di un esame finale**, il "boss" del corso.

### Come funziona
- **superato** → se il corso non era già stato superato, assegna i CFU e registra il corso come superato;
- **non superato** → +20 di stress;
- **non svolto** → non fa nulla.

### Dettaglio importante
I CFU si ottengono **una volta sola per corso**. Rifare un esame già superato è permesso ma non dà altri CFU: lo controlla `registraSuperamento`.

---

## `StudioService`

### A cosa serve
Prepara le **sessioni di studio** in Biblioteca: decide quali domande fare e con quali opzioni, in che ordine.

### Come funziona
1. prende le domande dell'argomento scelto e le mescola;
2. ne tiene al massimo 3 (`DOMANDE_PER_SESSIONE`);
3. per ognuna crea una `DomandaMescolata`, con le opzioni in ordine casuale.

Se l'argomento ha meno di 3 domande, vengono fatte tutte. Ogni sessione è diversa dalle altre, anche sullo stesso argomento.

### Dettaglio importante
Il costruttore accetta un `Random`. Con un generatore dato la scelta è prevedibile, e questo permette di testare la classe senza che il caso renda i test instabili.

---

## `RelaxService`

### A cosa serve
Contiene le **regole dei relax** per tutta la partita: quante volte ci si può rilassare e quando tornano disponibili.

### Le regole
- si può fare relax al massimo **3 volte** (`RELAX_MASSIMI`) in tutta la partita, non per luogo;
- solo se lo stress è maggiore di zero;
- esauriti i 3 relax, tornano disponibili in due modi: rispondendo a **3 domande di studio** oppure svolgendo **una prova o un esame**. Il conteggio delle risposte parte dall'esaurimento e conta le risposte, non le sessioni: 3 risposte date in sessioni diverse bastano.

### Come funziona
Tiene due contatori: i relax usati e le risposte date da quando si sono esauriti.
- `rilassati` controlla `puoRilassarsi`, esegue l'attività (vedi [Package Relax](Package-Relax)) e aumenta i relax usati; se non è permesso lancia `IllegalStateException`.
- `registraRispostaDiStudio` e `registraProva` contano solo se i relax sono esauriti: le risposte e le prove fatte *prima* non servono a nulla, per evitare di ricaricarli senza averli finiti.

### Perché sta qui
Il limite è una regola del gioco, non di una schermata. Messo qui vale per qualunque interfaccia, e non si azzera uscendo da un luogo e rientrando (era un difetto di una versione precedente, quando il conteggio stava nella schermata). Limite noto: il contatore non viene salvato (vedi [Limiti Noti](Limiti-Noti)).

---

## `AccessoService` e `AccessoNonRiuscitoException`

### A cosa servono
Le regole per **iniziare o riprendere una partita**, indipendenti da come vengono mostrate all'utente.

### Come funziona
- `nuovaPartita(nome, cognome, matricola)`: crea lo `Studente` (che rifiuta dati non validi con `IllegalArgumentException`) e controlla che non esista già un salvataggio con quella matricola;
- `caricaPartita(matricola)`: restituisce lo studente salvato, o segnala che non esiste.

Ogni fallimento è un'`AccessoNonRiuscitoException` con un **motivo**:

| Motivo | Quando |
|---|---|
| `MATRICOLA_GIA_USATA` | nuova partita con matricola già salvata |
| `PARTITA_NON_TROVATA` | caricamento di una matricola senza salvataggio |
| `SALVATAGGI_ILLEGGIBILI` | il file non si riesce a leggere |

### Perché un motivo e non un messaggio
`SALVATAGGI_ILLEGGIBILI` nasce solo da una `PersistenzaException` del repository: un'altra eccezione (un bug) non viene trasformata in questo motivo e arriva com'è. La GUI sceglie il testo da mostrare in base al motivo, senza interpretare stringhe. Il service non sa nulla di come viene mostrato l'errore. L'eccezione conserva anche la causa originale, utile per capire un problema reale.

### Dipendenza
`AccessoService` chiede nel costruttore un `ReadRepository`, non un `Repository`: legge i salvataggi ma non li scrive, quindi chiede solo ciò che gli serve (vedi [Package Persistence](Package-Persistence)). Non conosce l'XML, e infatti nei test gli si può passare un repository finto.

---

## `GameEngineFactory`
Classe di utilità che crea un `GameEngine` con tutti i corsi già registrati. Sta nei service per due motivi: qualunque frontend, non solo la GUI, riusa la stessa preparazione senza riscriverla, ed è l'unico punto da cambiare se la preparazione si complica.

## `AscoltatoreDiPartita`
Interfaccia con un solo metodo, `partitaCambiata()`. Chi la implementa viene avvisato da `GameEngine` quando lo stato dello studente cambia. È l'**Observer**: il gioco non conosce chi ascolta, e sa soltanto che esiste questo metodo. Il meccanismo completo, compreso quando un controller si iscrive e si toglie, è spiegato in [Architettura](Architettura).

---

## Flussi principali

### Il giocatore risponde a una domanda di studio
1. `StudioController` chiama `GameEngine.studia(...)`;
2. `GameEngine` controlla il corso e chiama `Studente.rispondi`, che aggiorna stress e conoscenza in base alla `Difficolta` della domanda;
3. `GameEngine` informa `RelaxService` della risposta;
4. `GameEngine` segna le modifiche non salvate e avvisa gli osservatori;
5. le barre della schermata si aggiornano da sole.

### Il giocatore sostiene l'esame finale
1. `UniversitaController` chiama l'azione che `GuiApp` gli ha dato, e `GuiApp` chiede a `GameEngine.creaEsameFinale` un `EsameFinale` nuovo, con domande nuove;
2. `EsameController` pone le domande e raccoglie le risposte; alla consegna chiama l'azione data da `GuiApp`, cioè `GameEngine.tentaEsameFinale`, che passa le risposte a `EsameService`;
3. `EsameService` fa correggere l'esame, che controlla anche l'ammissione. Se superato assegna i CFU (una volta sola), se no aggiunge 20 di stress;
4. se l'esame è stato svolto, `GameEngine` ricarica i relax (se erano esauriti) e avvisa gli osservatori;
5. il controller riceve il `RisultatoEsame` e mostra esito, risposte giuste e ripasso delle sbagliate, senza ricorreggere.

### Il giocatore si rilassa
1. `RelaxController` chiama `GameEngine.rilassati(attività)`;
2. `RelaxService` controlla che ci sia stress da togliere e che i relax non siano finiti;
3. se sì, esegue l'attività sullo studente e conta il relax; altrimenti `IllegalStateException`;
4. `GameEngine` avvisa gli osservatori.

---

## Principi SOLID nel package
- **SRP**: ogni service ha una responsabilità; `GameEngine` coordina;
- **ISP**: `AscoltatoreDiPartita` ha un solo metodo; `AccessoService` chiede solo la lettura.
- **DIP**: `AccessoService` dipende dall'astrazione `ReadRepository`, non dall'XML.
- Il quadro completo, con le scelte di non-applicazione, è in [Principi SOLID](Principi-SOLID).

## Estendibilità
- **Nuovo frontend** (console, web): riusa `GameEngine` e gli stessi service; le regole non sono nella GUI.
- **Nuovo osservatore** (per esempio un registro delle azioni): implementa `AscoltatoreDiPartita` e si registra su `GameEngine`.
- **Cambiare una regola** (premio di una prova, penalità di un esame, limite dei relax): è una costante con nome nel service che la possiede.


