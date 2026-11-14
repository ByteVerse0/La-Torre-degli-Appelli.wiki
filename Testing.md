# Testing

## A cosa serve
I test verificano in modo automatico che le regole del gioco funzionino come descritto e continuino a funzionare quando il codice cambia. Sono anche una forma di documentazione: il nome di ogni test dice una regola (per esempio `ripetereUnEsameGiaSuperatoNonAssegnaAltriCfu`).

La suite è scritta con **JUnit Jupiter 6**. Si esegue con:

```bash
./gradlew test
```

Il report HTML si trova in `build/reports/tests/test/index.html`. I test girano anche con `./gradlew build`.

## Cosa si testa e cosa no
La scelta di fondo è testare **la logica di gioco** (dominio, service, persistenza) e non la grafica. Le regole sono infatti nei service e nel dominio, e non nei controller (vedi [Architettura](Architettura)): per questo si possono verificare senza aprire alcuna finestra.

- **Nessun test avvia l'interfaccia grafica** e nessun file di test importa JavaFX.
- Quattro classi della GUI con un po' di logica sono testate: `FormattatoreDescrizione`, `TestiEsame`, `RegoleDelGioco`, `LuogoDiRelax`. Le ultime due usano l'enum `Luogo`, che contiene un `Color` di JavaFX. È un semplice contenitore di colore e non richiede di avviare JavaFX, quindi i test restano veloci e senza finestre.

## Cosa copre ogni gruppo di test

| Area | Classi di test | Cosa verificano |
|---|---|---|
| **Studente e conoscenza** | `StudenteConoscenzaTest` | la conoscenza è per corso e non supera il massimo; i metodi con il `Corso` e quelli con il nome parlano dello stesso stato; quantità negative e nomi vuoti sono rifiutati; rispondere con un argomento o una domanda di un altro corso lancia un'eccezione |
| **Domande** | `DomandaTest`, `DomandaMescolataTest`, `ArgomentoTest`, `CorsoTest`, `SceltaDomandeEsameTest` | traduzione tra posizione a schermo e indice originale, ordine ripetibile con lo stesso `Random`, validazione dei dati, tutte le domande di un corso, domande delle prove scelte in modo ripetibile (le difficili per l'esame finale), corso nullo rifiutato |
| **Ammissione e risultato** | `AmmissioneEsameTest`, `RegoleDiAmmissioneTest`, `CorretteNecessarieTest`, `RisultatoEsameTest` | soglie esatte (conoscenza 50 e 80, stress 70), blocco da stress, il blocco da stress che prevale sulla conoscenza mancante, ammissione solo nel corso studiato, numero di corrette necessarie, risultato di una prova (risposte giuste, necessarie, domande sbagliate in ordine) |
| **Esami** | `EsameServiceTest` | CFU assegnati una volta sola, nessun CFU se bocciati o non ammessi, corsi superati in una partita precedente |
| **Studio** | `StudioServiceTest` | tre domande per sessione, domande diverse e dell'argomento giusto, tutte se sono poche, sessione vuota se non ce ne sono |
| **Relax** | `RelaxServiceTest`, `GameEngineRelaxTest` | limite di tre relax, stress già a zero, ricarica dopo una sessione di studio o una prova svolta |
| **Coordinatore** | `GameEngineTest`, `GameEngineFactoryTest` | corsi registrati e ordine, rifiuto di corsi non registrati senza effetti, completamento della versione, CFU totali, stato di ogni corso (bloccato, prova, esame, superato), corsi senza domande mai tentabili |
| **Avvisi alla GUI** | `GameEngineAscoltatoriTest` | chi viene avvisato e quando, segnale delle modifiche non salvate |
| **Accesso** | `AccessoServiceTest` | matricola già usata, partita non trovata, spazi attorno alla matricola, salvataggi illeggibili, un bug del repository che non viene scambiato per salvataggi illeggibili |
| **Persistenza** | `XmlStudenteRepositoryTest` | salva e ricarica uguale a prima; salvataggi di vecchi formati; un file che non è XML o con un numero scritto male dà `PersistenzaException` |
| **Parti della GUI** | `FormattatoreDescrizioneTest`, `TestiEsameTest`, `RegoleDelGiocoTest`, `LuogoDiRelaxTest` | formattazione delle descrizioni, testi della schermata d'esame (riepilogo con il segno, CFU, ripasso), testi delle regole letti dalle costanti, luoghi e attività di relax |
| **Integrazione** | `PartitaCompletaTest` | una partita intera sul vero `corsi.xml` |

## Le proprietà dei buoni test (A-TRIP)

**Automatici.** Girano da soli, senza interazione e senza aprire finestre.

**Esaustivi (thorough).** Oltre al caso normale si provano i **casi limite**. Per esempio `AmmissioneEsameTest` verifica sia "conoscenza una sotto la soglia: non ammesso" sia "esattamente alla soglia: ammesso", e `RegoleDiAmmissioneTest` prova lo stress un punto sotto la soglia e alla soglia. `RelaxServiceTest` prova anche cosa succede se lo stress arriva a zero prima dei tre relax.

**Ripetibili (repeatable).** Il risultato non dipende dal caso. Dove il gioco usa la casualità (sessioni di studio, ordine delle opzioni) il generatore si può passare dall'esterno: `StudioService(Random)`, `DomandaMescolata(Domanda, Random)`, `EsameIntermedio(Corso, Random)` ed `EsameFinale(Corso, Random)`. Con lo stesso generatore il risultato è lo stesso. Ogni test ricostruisce i propri oggetti, quindi l'ordine di esecuzione non conta. I test sui file usano una cartella temporanea (`@TempDir`) che sparisce a fine test.

**Indipendenti.** Ogni test verifica una regola e non dipende dagli altri.

**Professionali.** Nomi che descrivono la regola, costanti con nome al posto dei numeri, e una classe di supporto, `Fixtures`, per costruire corsi di prova senza ripetere il codice in ogni test.

## Come sono organizzate le classi di test
Non c'è una classe di test per ogni classe del codice. Le classi di test sono divise **per aspetto**: per esempio il `GameEngine` è verificato da quattro classi (`GameEngineTest`, `GameEngineAscoltatoriTest`, `GameEngineRelaxTest`, `GameEngineFactoryTest`), una per tema, per evitare un file di test enorme. Per le classi con pochissima logica (enum, semplici contenitori di dati) non c'è un test dedicato.

## Cosa non è testato direttamente

- **I controller e il disegno delle schermate.** Sono la parte più "visiva" e si verificano giocando; le regole che usano sono però testate nei service.
- **Un `corsi.xml` non valido.** Il caricamento è verificato con il file vero, ma non c'è un test che passi a `XmlCorsoRepository` un file rotto e controlli che venga rifiutato con il messaggio giusto.
- **I numeri di ogni difficoltà.** Nessun test controlla direttamente la tabella degli effetti di `Difficolta` (quanto stress e conoscenza per ogni livello), né gli effetti risposta per risposta delle due prove. Sono verificati in modo indiretto, per esempio dal test della partita intera.

## Perché ha senso testare così
I test sono pochi da mantenere perché verificano le regole e non la forma delle schermate. Se si cambia la grafica, i test non si toccano; se si cambia una regola (una soglia, un premio), il test che la descrive fallisce e dice cosa è cambiato.
