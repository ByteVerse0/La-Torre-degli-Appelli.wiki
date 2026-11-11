# Funzionalità

*La Torre degli Appelli* è un RPG con interfaccia JavaFX. Tutte le meccaniche ruotano attorno a tre elementi: la **conoscenza** (per corso), lo **stress** e la progressione verso i **CFU**.

## Schermata del titolo e accesso
All'avvio compaiono il titolo e l'accesso, dove si può **iniziare una nuova partita** (nome, cognome, matricola) o **caricare** una partita salvata. Una partita è identificata dalla matricola: non si possono avere due nuove partite con la stessa matricola.

![Caricamento Partita](images/partite.png)


## Mappa di Camerino
Il cuore del gioco è la mappa, con i luoghi raggiungibili: **Biblioteca**, **Università** e i luoghi di relax (**Svago**, **Campo sportivo**, **Sala Giochi**). In alto, due indicatori: **STRESS** (da 0 a 100) e **CFU** (da 0 a 180). Il pulsante **REGOLE** riapre il riepilogo delle regole; **SALVA** ed **ESCI** gestiscono il salvataggio (la X della finestra chiede di salvare se ci sono modifiche).

![La mappa di Camerino](images/mappa.png)

## Biblioteca
Si sceglie un corso e un argomento, si legge una **descrizione** e si risponde a **3 domande** a risposta multipla. Ogni risposta modifica, in base alla **difficoltà** della domanda, la **conoscenza** di quel corso e lo **stress**:

| Difficoltà | Risposta corretta | Risposta errata |
|---|---|---|
| Facile | −1 stress, +5 conoscenza | +2 stress, +3 conoscenza |
| Media | −1 stress, +10 conoscenza | +3 stress, +3 conoscenza |
| Difficile | −2 stress, +15 conoscenza | +5 stress, +3 conoscenza |

La conoscenza è **per corso** e va da 0 a 100.

![Scelta del corso in Biblioteca](images/biblioteca.png)

## Università
L'Università è la torre: un piano per corso, la laurea in cima.
- **Prova intermedia**: sbloccata con **almeno 50 punti di conoscenza** nel corso. Composta da 3 domande, superata con almeno 2 corrette. Superarla dà +5 conoscenza; fallirla +10 stress. Si può ritentare quante volte si vuole.
- **Esame finale**: richiede **almeno 80 punti di conoscenza** e **stress sotto 70**. Composta da 5 domande (preferendo le difficili), superato con almeno 3 risposte corrette. Superarlo assegna i **CFU** del corso, una sola volta. Le risposte si correggono alla fine con la possibilità di rivedere le domande errate.

![La torre dell'Università](images/torre.png)

## Stress e relax
Lo stress alto (≥ 70) blocca l'esame finale. Per abbassarlo ci si rilassa nei luoghi di relax:

| Attività | Effetto sullo stress |
|---|---|
| **Sport** | −20 |
| **Uscita con amici** | −15 |
| **Videogiochi** | −10 |

Regole sui relax:
- si può usare il relax **al massimo 3 volte**;
- esauriti i relax, tornano disponibili rispondendo a 3 domande di studio oppure svolgendo una prova o un esame;
- **con stress a 0 non si può usare nessun luogo di relax**.

## Salvataggio e completamento
La partita si salva su file XML (stress, CFU, conoscenze per corso e corsi superati). Superati tutti gli esami finali compare il messaggio "**versione completata**". La **laurea** (180 CFU) resta un piano bloccato: i corsi di questa versione valgono 42 CFU in tutto, e le prossime versioni aggiungeranno nuovi corsi.

## Funzionalità non presenti (sviluppi futuri)
Non sono state implementate: 
- musica di sottofondo;
- pulsante di uscita nei vari menu;
- più attività e mini-giochi nei luoghi di relax;
- più corsi, per avvicinarsi ai 180 CFU della laurea.
