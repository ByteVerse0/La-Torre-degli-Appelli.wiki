# Estendibilità

Uno degli obiettivi della traccia è un codice **estendibile**: aggiungere funzionalità deve richiedere il minimo di modifiche al codice esistente. Qui sono raccolti i casi pratici, dal più semplice al più strutturale.

## Aggiungere un corso, un argomento o una domanda
Si lavora **solo** su `corsi.xml`, senza toccare il codice Java:
- un nuovo `<corso nome="..." cfu="...">` con i suoi argomenti;
- un nuovo `<argomento>` con la sua `<descrizione>` e le domande;
- una nuova `<domanda tipo="..." indiceCorretto="...">` con testo e opzioni.

Il file viene validato con `corsi.xsd` all'avvio, quindi un errore di formato viene segnalato subito. Vedi [Organizzazione dei Dati](Organizzazione-dei-Dati). Con molti più corsi di quelli attuali, i segnaposti della torre tenderebbero a sovrapporsi (vedi [Limiti Noti](Limiti-Noti)).

## Aggiungere un livello di difficoltà
Una riga nell'enum `Difficolta` (nel [Package Model](Package-Model)), con i numeri degli effetti su stress e conoscenza. Nessun'altra modifica.

## Aggiungere un'attività di relax
1. una classe che implementa `AttivitaRelax` (nel [Package Relax](Package-Relax));
2. una riga nell'enum `Luogo`, perché l'attività sta in un luogo della mappa;
3. una riga nella lista `TUTTI` del record `LuogoDiRelax`, con luogo, testi e la nuova attività.

La schermata di relax non cambia. Oggi ogni luogo ha **una sola attività**: `LuogoDiRelax.per` restituisce una sola attività per luogo e la schermata ha un solo pulsante. Più attività nello stesso luogo richiederebbero di modificare la schermata di relax.

## Aggiungere un luogo sulla mappa
Una riga nell'enum `Luogo` (nel [Package GUI](Package-GUI)), con posizione, colore ed eventuale condizione di disponibilità (`Predicate<GameEngine>`). Se il luogo ha una schermata propria (come Biblioteca o Università), si aggiunge un `case` nella navigazione di `GuiApp`; se è un luogo di relax (cioè presente in `LuogoDiRelax`), è già gestito in modo generico. Un luogo che non è di relax e non ha un `case` in `GuiApp` non fa nulla quando viene scelto.

## Aggiungere un tipo di esame
Una sottoclasse di `Esame` (nel [Package Model](Package-Model)) che implementa gli *hook* (`ammette`, `applicaCorretta`, `applicaErrata`, `superata`). Il flusso (`sostieni`, `final`) non va toccato: è il **Template Method**. Ogni *hook* ha delle regole da rispettare (ad esempio `motivoDelRifiuto` non può dire `SUPERATO`), scritte nel Javadoc e riassunte nel [Package Model](Package-Model), in *Cosa deve rispettare una nuova prova*. Per usarlo nel gioco servono anche i metodi di creazione e di tentativo in `GameEngine` (oggi scritti per le due prove esistenti, `creaProvaIntermedia`/`tentaProvaIntermedia` e `creaEsameFinale`/`tentaEsameFinale`) e il collegamento in `GuiApp`.

## Cambiare la soglia di superamento di una sola prova
La costante `QUOTA_SUPERAMENTO` della prova (`EsameIntermedio` o `EsameFinale`). Le due soglie oggi sono uguali, ma ogni prova ha la sua di proposito: cambiarne una non tocca l'altra, e la GUI si adegua da sola perché legge `corretteNecessarie()`.

## Cambiare la persistenza (JSON, database, ...)
Una nuova implementazione di `Repository`/`ReadRepository` (nel [Package Persistence](Package-Persistence)). I service dipendono dalle interfacce, quindi non cambiano: l'unico punto da aggiornare è `GuiApp`, dove si sceglie l'implementazione concreta.

## Aggiungere un frontend (console, web, ...)
Le regole del gioco stanno nei service e nel dominio, non nei controller: un nuovo frontend riuserebbe gli stessi service. Lo dimostra il fatto che i test esercitano tutta la logica senza la GUI. Il nuovo frontend dovrebbe però rifare ciò che oggi sta in `GuiApp` e nei controller: la sequenza delle schermate e la conduzione di una prova (porre le domande, raccogliere le risposte, mostrare l'esito).

## Cambiare le soglie o i numeri del gioco
Sono costanti con nome: le soglie di ammissione in `RegoleDiAmmissione`, il limite dei relax in `RelaxService`, i CFU della laurea in `GameEngine`, gli effetti delle risposte in `Difficolta`. Il testo delle regole mostrato al giocatore (`RegoleDelGioco`) legge queste costanti, quindi resta coerente da solo.
