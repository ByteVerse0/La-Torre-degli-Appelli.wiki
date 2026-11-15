# Requisiti e Traccia

## La traccia

Il progetto d'esame di *Metodologie di Programmazione* chiede di **sviluppare un applicativo Java che implementi un Gioco di Ruolo (RPG)**, applicando i concetti e gli strumenti visti a lezione. Il tema è libero.

## Requisiti principali

- sviluppo in **Java**, con **Gradle** per build ed esecuzione (`./gradlew build`, `./gradlew run`);
- **interfaccia grafica**;
- **persistenza dei dati**;
- codice **modulare, estendibile e manutenibile**;
- rispetto dei **principi SOLID** e separazione delle responsabilità;
- uso di **Git/GitHub**;
- **README** e **Wiki** per la documentazione;
- **dichiarazione dell'uso di strumenti di AI**.

La traccia impone che tutte le classi stiano nel package legato alla matricola:

```
it.unicam.cs.mpgc.rpg<matricola>
```

Per la matricola 129063 il package base è:

```
it.unicam.cs.mpgc.rpg129063
```

## Come il progetto soddisfa la traccia

*La Torre degli Appelli* è un RPG in cui lo studente-personaggio progredisce studiando, superando prove ed esami e gestendo lo stress. Realizza i requisiti così:

| Requisito | Dove / come |
|---|---|
| Java + Gradle | toolchain Java 25, plugin `application`, wrapper 9.5.1 |
| GUI | JavaFX con viste FXML e controller (vedi [Package GUI](Package-GUI)) |
| Persistenza | XML: corsi in sola lettura validati con XSD, salvataggio su file (vedi [Package Persistence](Package-Persistence) e [Organizzazione dei Dati](Organizzazione-dei-Dati)) |
| SOLID ed estendibilità | vedi [Principi SOLID](Principi-SOLID) e [Estendibilità](Estendibilita) |
| Git/GitHub | storia di commit per piccoli passi, rami per funzionalità |
| Documentazione | questo wiki + README |
| Dichiarazione AI | vedi [Uso dell'AI](Uso-dell-AI) |

## Perché è un gioco di ruolo

In un gioco di ruolo (RPG) il giocatore controlla un **personaggio** che ha delle **statistiche**. Il personaggio **cresce** affrontando **sfide** sempre più difficili, fino a un **livello finale**, gestisce **risorse limitate** e si muove in un **mondo** da esplorare. I suoi progressi restano nel tempo, perché la partita si salva.

*La Torre degli Appelli* ha tutti questi elementi. Al posto dei combattimenti ci sono gli esami.

| Elemento di un RPG | Nel gioco | Dove nel codice |
|---|---|---|
| Personaggio | lo studente, creato con nome, cognome e matricola | `Studente` |
| Statistiche | stress (da 0 a 100), conoscenza di ogni corso (da 0 a 100), CFU | campi di `Studente` |
| Esperienza | lo studio della materia fa crescere la conoscenza | `Difficolta`, `Studente.rispondi` |
| Livelli da sbloccare | con 50 punti di conoscenza si sblocca la prova intermedia, con 80 l'esame finale | `RegoleDiAmmissione`, `StatoCorso` |
| Livello finale | l'esame finale di ogni corso: 5 domande, scelte tra le più difficili, e più stress per ogni errore | `EsameFinale` |
| Ricompensa | superare l'esame finale dà i CFU del corso, una volta sola | `EsameService` |
| Risorse limitate | al massimo 3 relax; tornano disponibili studiando o facendo una prova | `RelaxService`, `AttivitaRelax` |
| Stato negativo | con lo stress troppo alto l'esame finale è bloccato | `RegoleDiAmmissione` |
| Mondo da esplorare | la mappa di Camerino; l'Università si sblocca quando lo studente è pronto per la prima prova | `Luogo`, `MappaController` |
| Progressione visibile | la torre dell'università: un piano per corso, la laurea in cima | `UniversitaController` |
| Partita che dura | si salva e si riprende con la matricola | `XmlStudenteRepository` |

### Cosa non c'è, e perché
Non ci sono combattimenti, inventario o altri personaggi. La traccia non li chiede: l'obiettivo è mostrare un sistema ben progettato, non un gioco completo. Nel gioco la sfida è l'esame, e lo scontro si vince con la conoscenza invece che con la forza. Il gioco però è pensato per crescere: come si aggiungono corsi, luoghi, attività di relax o nuovi tipi di prova è spiegato in [Estendibilità](Estendibilita).
