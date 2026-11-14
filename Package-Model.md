# Package `model`

## A cosa serve
Il package `model` contiene **ciò di cui è fatto il gioco e le sue regole fondamentali**: lo studente con il suo stato, i corsi con argomenti e domande, gli esami e le condizioni per poterli tentare.

È il cuore del progetto: non conosce la grafica, il salvataggio su file né i service.

## Come è fatto
Le classi si dividono in tre gruppi.

| Gruppo | Classi | Ruolo |
|---|---|---|
| **Il giocatore** | `Studente` | Tiene lo stato (stress, CFU, conoscenza, corsi superati) |
| **I contenuti** | `Corso`, `Argomento`, `Domanda`, `Difficolta`, `DomandaMescolata` | Ciò che il giocatore studia e a cui risponde |
| **Le prove** | `Esame`, `EsameIntermedio`, `EsameFinale`, `EsitoEsame`, `RisultatoEsame`, `StatoCorso`, `RegoleDiAmmissione` | Come si svolge una prova, chi può tentarla e a che punto è lo studente in un corso |

I contenuti sono strutturati ad albero: un `Corso` contiene `Argomento`, che contengono `Domanda`.

---

## `Studente`

### A cosa serve
Rappresenta il giocatore. Tiene i dati anagrafici (nome, cognome, matricola) e tutto lo stato della partita:
- lo **stress** (0-100);
- i **CFU** ottenuti;
- la **conoscenza di ogni corso** (0-100);
- l'insieme dei **corsi superati**.

### Perché è fatto così
Lo stato di una partita è tutto qui, quindi è la classe che va protetta di più. Per questo:
- **valida i dati nel costruttore**: nome e cognome devono essere solo lettere (almeno 3), la matricola un intero positivo; altrimenti `IllegalArgumentException`;
- **mantiene i valori nei limiti**: stress e conoscenza non escono mai da 0-100, qualunque quantità si aggiunga o tolga;
- **non regala le sue collezioni**: `getConoscenze` e `getCorsiSuperati` restituiscono viste in sola lettura. Chi le riceve non può modificarle e creare uno stato incoerente;
- **rifiuta quantità negative**: per togliere stress si usa `riduciStress`, non un `aumentaStress` negativo.

Dentro, conoscenza e corsi superati sono indicizzati per **nome del corso**: lo stato si salva e si ricarica senza dover ricostruire i corsi. Fuori, il gioco parla di **corsi**, non di nomi: `studente.conoscenzaIn(corso)` invece di `studente.getConoscenza(corso.getNome())`. Si legge come una frase e il compilatore controlla il tipo: un nome qualunque (ad esempio quello di un argomento) non si può passare per sbaglio. Le versioni per nome restano solo per il salvataggio, che dei corsi conosce solo il nome.

### Cosa offre
- operazioni sullo stato: `aumentaStress`, `riduciStress`, `aumentaConoscenzaIn(corso, quantità)`, `aggiungiCfu`, `registraCorsoSuperato(corso)`;
- domande sullo stato: `getStress`, `getCfu`, `conoscenzaIn(corso)`, `haSuperato(corso)`;
- le stesse per nome del corso (`getConoscenza`, `aumentaConoscenza`, `haSuperato`, `registraCorsoSuperato` con una `String`), usate da `XmlStudenteRepository`;
- `rispondi`: il giocatore risponde a una domanda di studio.

### Come funziona `rispondi`
1. controlla che corso, argomento e domanda non siano nulli;
2. controlla che l'argomento appartenga davvero al corso e che la domanda appartenga all'argomento: un'incoerenza è un errore di programmazione e fa fallire subito;
3. verifica se la risposta è corretta;
4. applica gli effetti previsti dalla difficoltà della domanda (vedi `Difficolta`).

### Un dettaglio di visibilità
Gli effetti di una risposta sono applicati da due metodi, `assorbiCorretta` e `assorbiErrata`, usati sia dallo studio sia dall'esame finale. La regola "quanto stress e conoscenza cambiano" sta in un punto solo. Sono **visibili solo dentro il package**, e non pubblici: sono un dettaglio interno del dominio, e la GUI non deve poterli chiamare saltando i controlli di `rispondi`.

### Identità
Due studenti sono lo stesso se hanno la stessa **matricola** (`equals` e `hashCode`): è l'unico dato stabile e unico.

---

## `Corso` e `Argomento`

### A cosa servono
`Corso` è una materia, con nome e CFU. `Argomento` è una sua parte, con un nome, una descrizione da leggere e le sue domande.

### Come funzionano
Sono contenitori: ognuno ha una lista (di argomenti o di domande) che si riempie quando viene caricato `corsi.xml`. Le liste sono esposte **in sola lettura**.
- `Corso.tutteLeDomande()` restituisce le domande di tutti gli argomenti, argomento dopo argomento: le due prove ci scelgono le loro, senza ripetere ognuna lo stesso codice.
- `Corso.haDomande()` dice se il corso ha almeno una domanda: serve a rifiutare un esame su un corso vuoto.
- `Corso` ha `equals` e `hashCode` sul **nome**, perché viene usato in insiemi e come identificatore.

### Cosa non fanno
Non conoscono lo studente. Un corso è un dato fisso, uguale per tutti i giocatori.

---

## `Domanda` e `Difficolta`

### A cosa servono
`Domanda` è una domanda a risposta multipla: testo, opzioni, posizione della risposta giusta e difficoltà. `Difficolta` dice **quanto pesa** rispondere a quella domanda.

### Cosa cambia in base alla difficoltà

| Difficoltà | Corretta | Errata |
|---|---|---|
| `FACILE` | −1 stress, +5 conoscenza | +2 stress, +3 conoscenza |
| `MEDIA` | −1 stress, +10 conoscenza | +3 stress, +3 conoscenza |
| `DIFFICILE` | −2 stress, +15 conoscenza | +5 stress, +3 conoscenza |

`Difficolta` ha anche un **livello** (1, 2, 3) che permette di ordinare le domande dalla più facile alla più difficile senza guardare il tipo.

### Perché un enum e non tre classi
I tre livelli differiscono solo per dei numeri, non per comportamento. Tre sottoclassi di `Domanda` sarebbero state ereditarietà inutile; l'enum tiene tutti i numeri in un posto solo. Aggiungere un livello vuol dire aggiungere una riga. Per il confronto con i relax, vedi [Package Relax](Package-Relax).

### Controlli
Il costruttore di `Domanda` rifiuta testo vuoto, elenco di opzioni vuoto, indice della risposta giusta fuori dall'elenco e difficoltà nulla. Una domanda sbagliata non può esistere.

---

## `DomandaMescolata`

### A cosa serve
Presenta una domanda con le **opzioni in ordine casuale**, in modo che la risposta giusta non stia sempre nello stesso posto.

### Il problema che risolve
Se le opzioni sono mescolate, la posizione scelta a schermo non coincide più con l'indice dell'opzione nella domanda originale, che è quello usato per correggere. `DomandaMescolata` fa da **traduttore** tra le due: `indiceOriginale(posizione)` restituisce l'indice vero, `isCorretta(posizione)` dice se la scelta era giusta.

### Dettagli da conoscere
- La domanda originale **non viene modificata**: la `DomandaMescolata` conserva solo l'ordine nuovo, quindi la stessa domanda può essere mostrata mescolata in modi diversi in momenti diversi.
- Il costruttore accetta un `Random`: con un generatore dato l'ordine è prevedibile, e i test non dipendono dal caso.

---

## `Esame`, `EsameIntermedio` ed `EsameFinale`

### A cosa servono
Rappresentano le due prove del gioco. `Esame` definisce **come si svolge una prova**, uguale per entrambe. `EsameIntermedio` ed `EsameFinale` stabiliscono i dettagli che le distinguono.

### Perché una classe astratta
Il percorso di una prova è sempre lo stesso: si controlla l'ammissione, si correggono le risposte aggiornando lo studente, si restituisce il risultato. Cambiano i dettagli: chi è ammesso, cosa succede a ogni risposta, quante servono per passare. Si usa il pattern **Template Method**: `sostieni` fissa l'ordine dei passi ed è `final`, quindi nessuna sottoclasse può cambiarlo. Le sottoclassi riempiono solo i "buchi" (*hook*).

### Come funziona `sostieni`
1. controlla che studente e risposte non siano nulli;
2. chiede alla sottoclasse se lo studente è ammesso (`ammette`). Se no, restituisce subito il motivo del rifiuto, **senza modificare nulla**;
3. controlla che il numero di risposte sia quello delle domande;
4. per ogni risposta chiede alla sottoclasse di applicare l'effetto (`applicaCorretta` o `applicaErrata`);
5. chiede alla sottoclasse se il numero di risposte giuste basta (`superata`);
6. restituisce un `RisultatoEsame`: `SUPERATO` o `NON_SUPERATO`, con i numeri della correzione.

### Le due prove a confronto

| | `EsameIntermedio` | `EsameFinale` (il "boss") |
|---|---|---|
| Domande | 3, scelte a caso | 5, **preferendo le difficili** |
| Ammissione | conoscenza ≥ 50 | conoscenza ≥ 80 **e** stress < 70 |
| Si supera con | almeno 2 corrette | almeno 3 corrette |
| Risposta corretta | toglie stress, **non** dà conoscenza | toglie stress e dà conoscenza (come nello studio) |
| Risposta errata | stress, +2 extra | stress, +4 extra |

### Dettagli da conoscere
- **Un esame è immutabile.** Le domande vengono scelte alla creazione e non cambiano più. Ogni nuovo tentativo richiede un nuovo esame, con domande nuove.
- **La soglia di superamento oggi è il 60%** delle domande per entrambe, arrotondato per eccesso: 2 su 3, 3 su 5. È **uguale ma separata di proposito**: ogni prova ha la sua costante `QUOTA_SUPERAMENTO` e il suo `superata`, perché la soglia è una scelta di quella prova. In futuro si potrà rendere più difficile l'esame finale senza toccare la prova intermedia. Non è una duplicazione da togliere: è un punto previsto del Template Method.
- **`corretteNecessarie()`** calcola quante corrette servono usando la stessa regola che decide l'esito. La GUI può mostrarla senza riscrivere il calcolo.
- **Un corso senza domande, o nullo,** fa fallire la creazione dell'esame (`IllegalArgumentException`). Il corso nullo si controlla in `Esame.domandeMescolate`, perché le domande si scelgono prima di chiamare il costruttore di `Esame`.
- **Le domande si scelgono a caso, ma in modo ripetibile nei test.** Ogni prova ha un secondo costruttore che riceve un `Random`, come `DomandaMescolata` e `StudioService`: con lo stesso generatore sceglie le stesse domande. `Esame.domandeMescolate` mescola tutte le domande del corso; la prova intermedia prende le prime 3, l'esame finale le ordina per difficoltà e prende le prime 5.
- **Premi e penalità finali** (+5 conoscenza, +10 stress, +20 stress, CFU) non sono qui, ma nei service (vedi [Package Service](Package-Service)).

### Cosa deve rispettare una nuova prova
Le regole per chi scrive una sottoclasse sono nel Javadoc di ogni *hook* di `Esame`. In breve:
- **`ammette`**: se restituisce falso la prova non si svolge, nessuna risposta viene corretta e lo studente resta com'era.
- **`motivoDelRifiuto`**: si usa solo quando lo studente non è ammesso, quindi deve restituire `NON_AMMESSO` o `BLOCCATO_DA_STRESS`, mai `SUPERATO` o `NON_SUPERATO`. Se la sottoclasse non lo ridefinisce, vale `NON_AMMESSO`.
- **`applicaCorretta` e `applicaErrata`**: cambiano lo studente subito, una risposta alla volta, ma non decidono se la prova è superata.
- **`superata`**: la regola deve andare "a scalare": se un certo numero di risposte giuste basta, deve bastare anche un numero più alto. `corretteNecessarie()` cerca il primo numero che basta e conta su questo; una regola diversa mostrerebbe al giocatore una soglia sbagliata.

---

## `RisultatoEsame`

### A cosa serve
È ciò che restituisce `sostieni`: l'**esito** e i **numeri della correzione** che lo hanno deciso.

| Campo | Significato |
|---|---|
| `esito` | l'`EsitoEsame` del tentativo |
| `corrette` | quante risposte erano giuste |
| `necessarie` | quante ne servivano per superare la prova |
| `sbagliate` | le domande a cui si è risposto male, nell'ordine della prova |

Per una prova rifiutata in partenza `corrette` è 0 e `sbagliate` è vuota.

### Perché esiste
La correzione la fa **solo l'esame**. Prima `sostieni` contava le risposte giuste e poi restituiva solo l'esito, così la GUI doveva ricorreggere le risposte per scrivere "3 corrette su 5" e per il ripasso. Con due correzioni, un cambio delle regole in `Esame` avrebbe potuto far scrivere allo schermo "3 corrette, ne servivano 3" sotto "NON SUPERATO". Ora la schermata mostra i numeri che riceve.

---

## `EsitoEsame`

### A cosa serve
Dice com'è andato un tentativo. Ha quattro valori:

| Valore | Significato |
|---|---|
| `SUPERATO` | la prova è stata svolta e passata |
| `NON_SUPERATO` | la prova è stata svolta ma non passata |
| `NON_AMMESSO` | mancava la conoscenza richiesta |
| `BLOCCATO_DA_STRESS` | stress troppo alto per l'esame finale |

### Il metodo `isSvolto()`
Distingue le prove **davvero sostenute** (superate o no) da quelle rifiutate in partenza. Serve a evitare effetti che non hanno senso: una prova non svolta non ricarica i relax e non fa scattare gli avvisi alla GUI.

---

## `RegoleDiAmmissione`

### A cosa serve
Raccoglie le regole che decidono **se lo studente può tentare una prova**:
- `puoTentareProvaIntermedia`: conoscenza ≥ 50 (`SOGLIA_PROVA_INTERMEDIA`);
- `puoTentareEsameFinale`: conoscenza ≥ 80 (`SOGLIA_ESAME_FINALE_CONOSCENZA`) e stress sotto 70;
- `isStressCritico`: stress ≥ 70 (`SOGLIA_BLOCCO_ESAME`);
- `motivoDelRifiutoAllEsameFinale`: perché lo studente non può tentare l'esame finale. Se lo stress è critico **prevale il blocco da stress** (`BLOCCATO_DA_STRESS`), altrimenti manca la conoscenza (`NON_AMMESSO`).

### Perché sta in una classe a parte
Queste regole **non appartengono allo studente**: lo studente descrive il proprio stato, non decide a cosa è ammesso. Tenerle qui separa lo *stato* dalla *politica*, e le soglie si cambiano in un posto solo. È una classe di utilità: costruttore privato e metodi statici.

### Chi la usa
Gli esami (nel passo di ammissione: `EsameFinale.motivoDelRifiuto` usa `motivoDelRifiutoAllEsameFinale`) e il `GameEngine`, che la offre alla GUI con `statoDelCorso`, `puoTentare…` e `motivoDelRifiutoAllEsameFinale`. La GUI non chiama queste regole da sola: le chiede al motore, così la regola è scritta in un posto solo e la schermata dice sempre la stessa cosa che poi dirà l'esame.

---

## `StatoCorso`

### A cosa serve
Dice a che punto è lo studente in un corso. Ha quattro valori:

| Valore | Significato |
|---|---|
| `BLOCCATO` | non ha ancora la conoscenza per la prova intermedia |
| `PROVA` | può tentare la prova intermedia, ma non ancora l'esame finale |
| `ESAME` | può tentare l'esame finale |
| `SUPERATO` | ha già superato l'esame finale |

### Perché sta nel model
Decidere lo stato di un corso è una **regola di gioco**, non una scelta grafica. Lo calcola `GameEngine.statoDelCorso` con le `RegoleDiAmmissione`; la GUI (`SegnapostoCorso`) sceglie solo il colore e il simbolo di ogni stato. Prima questo calcolo stava nel controller dell'Università.

---

## Flussi principali

### Il giocatore risponde a una domanda di studio
1. arriva la risposta a `Studente.rispondi`;
2. `rispondi` controlla che corso, argomento e domanda siano coerenti;
3. `Domanda.isCorretta` valuta la risposta;
4. `assorbiCorretta` o `assorbiErrata` leggono i numeri dalla `Difficolta` della domanda;
5. stress e conoscenza del corso cambiano, restando tra 0 e 100.

### Il giocatore tenta l'esame finale
1. viene creato un `EsameFinale`, che sceglie 5 domande preferendo le difficili;
2. `sostieni` chiede a `RegoleDiAmmissione` se lo studente è ammesso;
3. se no, restituisce `NON_AMMESSO` o `BLOCCATO_DA_STRESS` e **non cambia nulla**;
4. se sì, corregge ogni risposta applicando gli effetti allo studente;
5. confronta le risposte giuste con la soglia e restituisce un `RisultatoEsame` con `SUPERATO` o `NON_SUPERATO`, le risposte giuste e le domande sbagliate.

---

## Principi SOLID nel package
- **SRP**: lo stato (`Studente`) e le regole di ammissione (`RegoleDiAmmissione`) sono separati; la traduzione tra posizione e indice è in `DomandaMescolata`.
- **OCP**: un nuovo livello di difficoltà è una riga in `Difficolta`; un nuovo tipo di esame è una sottoclasse di `Esame`.
- **LSP**: `EsameIntermedio` ed `EsameFinale` sono usabili dove serve un `Esame`; `sostieni` è `final`, quindi non può essere alterato.
- Il quadro completo è in [Principi SOLID](Principi-SOLID).

## Estendibilità
- **Aggiungere una difficoltà**: una riga nell'enum `Difficolta`, con i suoi numeri.
- **Aggiungere un tipo di esame**: una sottoclasse di `Esame` che implementa `ammette`, `applicaCorretta`, `applicaErrata` e `superata`, rispettando le regole di *Cosa deve rispettare una nuova prova*. Per usarlo nel gioco servono anche i metodi di creazione e di tentativo in `GameEngine` (oggi scritti per le due prove esistenti) e il collegamento in `GuiApp`.
- **Cambiare le soglie di ammissione**: le costanti in `RegoleDiAmmissione`.
- **Cambiare gli effetti delle risposte**: i numeri in `Difficolta`.

Per l'elenco completo vedi [Estendibilità](Estendibilita).

