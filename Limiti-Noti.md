# Limiti Noti

In questa versione della "Torre degli Appelli", i limiti riconosciuti sono:


## Conteggio dei relax non salvato
Il numero di relax usati è tenuto in `RelaxService` ma **non** viene scritto nel salvataggio: ricaricando una partita, il conteggio riparte da zero. È l'unica incoerenza di stato tra una sessione e l'altra. Soluzione prevista: aggiungere il contatore al formato di `salvataggio.xml`.

## Laurea bloccata
La laurea richiede 180 CFU, ma i corsi di questa versione ne valgono 42 in tutto: anche superandoli tutti, la laurea resta un piano bloccato della torre. È voluto: il gioco è presentato come in evoluzione e le prossime versioni aggiungeranno corsi. La GUI lo spiega al giocatore.

## Layout con finestra molto piccola
- Con la finestra molto **stretta**, la carta dell'Università può coprire parte della torre.
- Il pop-up delle regole viene tagliato sotto circa **460 px** d'altezza (la finestra parte da 1200×550).
- Con **molti** corsi, i segnaposti della torre tenderebbero a sovrapporsi (con i corsi attuali non succede).

## Validazione del nome
I campi nome e cognome accettano **solo lettere**: nomi con spazi o apostrofi (per esempio "De Luca", "D'Angelo", "Maria Grazia") vengono rifiutati. È una semplificazione: per un uso reale la validazione andrebbe allargata.

## Funzionalità non presenti (previste come sviluppi futuri)
Non implementate di proposito, elencate come possibili estensioni: musica di sottofondo, pulsante di uscita nei vari menu, più attività e mini-giochi nei luoghi di relax, più corsi per avvicinarsi ai 180 CFU della laurea. Queste voci stanno anche nel README; la loro assenza è una scelta, non un difetto.
