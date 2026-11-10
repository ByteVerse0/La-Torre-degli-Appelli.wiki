# Organizzazione dei Dati

Il gioco usa **XML** per due scopi diversi, con un criterio preciso:
- i **dati statici** (i corsi) stanno nelle risorse, in sola lettura, e sono **validati con uno schema XSD**;
- i **dati dinamici** (il salvataggio) stanno su un file, scritti a runtime, senza schema (sono dati che cambiano continuamente).

Il dettaglio di come questi file vengono letti e scritti è nel [Package Persistence](Package-Persistence).

## `corsi.xml` — i contenuti del gioco
Contiene i corsi con argomenti, descrizioni e domande. In questa versione: **4 corsi, 12 argomenti, 84 domande**.

Struttura:
```xml
<corsi>
  <corso nome="Metodologie di Programmazione" cfu="12">
    <argomento nome="Programmazione Orientata agli Oggetti">
      <descrizione>...testo da leggere...</descrizione>
      <domanda tipo="facile" indiceCorretto="1">
        <testo>Cos'è una classe in Java?</testo>
        <opzioni>
          <opzione>Un tipo primitivo</opzione>
          <opzione>Un modello per creare oggetti</opzione>
          <opzione>Una variabile globale</opzione>
        </opzioni>
      </domanda>
      <!-- altre domande... -->
    </argomento>
    <!-- altri argomenti... -->
  </corso>
  <!-- altri corsi... -->
</corsi>
```

Note:
- `cfu` è un intero positivo; `tipo` può valere solamente `facile`, `media` o `difficile`; `indiceCorretto` è la posizione (da 0) dell'opzione giusta nell'elenco originale.
- la `descrizione` è facoltativa; le righe vengono riunite in paragrafi dal `FormattatoreDescrizione` al momento di mostrarle.

## `corsi.xsd` — lo schema di validazione
`corsi.xml` viene validato con `corsi.xsd` **prima** di costruire gli oggetti del dominio: un file malformato (un corso senza CFU, una difficoltà inesistente, una domanda senza opzioni) viene rifiutato subito con un errore chiaro, invece di partire con dati sbagliati (fail-fast). Lo schema usa tipi (`xs:positiveInteger` per i CFU) ed enumerazioni (`facile`/`media`/`difficile` per il tipo), così molti errori sono impossibili già a monte.

## `salvataggio.xml` — lo stato della partita
Scritto e riletto a runtime. Una partita è identificata dalla **matricola**; il file può contenere più studenti.

Struttura:
```xml
<studenti>
  <studente nome="......" cognome="......" matricola="......" stress="0" cfu="12">
    <conoscenza corso="Metodologie di Programmazione" valore="100"/>
    <conoscenza corso="Basi di Dati" valore="65"/>
    <corsoSuperato nome="Metodologie di Programmazione"/>
  </studente>
</studenti>
```

Caratteristiche:
- **scrittura atomica**: si scrive su un file temporaneo e poi lo si rinomina, così un'interruzione non lascia un salvataggio troncato;
- salvando si **preservano** gli altri studenti già nel file;
- il caricamento è **tollerante**: un salvataggio di un formato precedente (conoscenza globale, nessun corso superato) si carica senza errori;
- il file è **ignorato da git** (`.gitignore`).

## Perché due trattamenti diversi
I corsi sono il "contenuto" del gioco, uguale per tutti e noto in anticipo: ha senso validarlo rigidamente. Il salvataggio è lo stato di una singola partita, che cambia a ogni mossa: qui conta la robustezza nella lettura/scrittura più di uno schema fisso. Un limite noto è che il conteggio dei relax usati non viene salvato.
