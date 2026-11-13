# Responsabilità dei Package

È la **mappa del codice**: per ogni package dice di cosa si occupa, cosa contiene e da chi dipende. Serve a orientarsi prima di leggere le pagine di dettaglio, e a capire dove mettere le mani quando si vuole cambiare qualcosa.

Tutto il codice sta sotto il package base `it.unicam.cs.mpgc.rpg129063`.

## Una domanda per ogni package
Il modo più rapido per capire dove sta una cosa è chiedersi quale domanda risolve.

| Package | La domanda a cui risponde | Contiene |
|---|---|---|
| `model` | **Che cos'è** il gioco? | Studente, corsi, domande, esami, regole di ammissione |
| `relax` | **Come ci si rilassa?** | Le attività che abbassano lo stress |
| `service` | **Come si svolge** il gioco? | Cosa succede quando si studia, si sostiene una prova, ci si rilassa, si inizia |
| `persistence` | **Come si salvano** i dati? | Lettura dei corsi e salvataggio delle partite |
| `gui` | **Come si mostra** il gioco? | Schermate, controller, componenti grafici (JavaFX) |

## Chi dipende da chi
Le dipendenze vanno **in una sola direzione**, dal livello più esterno al più interno. Non ci sono cicli.

```
gui  ──►  service  ──►  model
 │          │  │
 │          │  └──►  persistence ──►  model
 │          └─────►  relax ─────────►  model
 └──────────────────►  (anche persistence, relax e model, direttamente)
```

In parole:
- **`model` non dipende da nessun altro package.** È il cuore, e si può usare e testare da solo.
- **`relax` e `persistence` dipendono solo da `model`.**
- **`service` dipende da `model`, `relax` e `persistence`.**
- **`gui` dipende da tutti gli altri**, ed è l'unico che usa JavaFX. Nessun altro package importa nulla di JavaFX.

Questa regola è controllabile: basta cercare gli `import` di ogni package.

### Perché è importante
Se un package interno dipendesse da uno esterno (per esempio il dominio dalla grafica), non si potrebbe più cambiare l'esterno senza rompere l'interno. Con questa direzione, si può cambiare l'interfaccia grafica, o il formato dei file, senza toccare le regole del gioco.

---

## `model`

### Di cosa si occupa
Del **contenuto e delle regole fondamentali** del gioco: lo studente e il suo stato, i corsi con argomenti e domande, gli esami e le condizioni per tentarli.

### Cosa contiene
`Studente`, `Corso`, `Argomento`, `Domanda`, `Difficolta`, `DomandaMescolata`, `Esame`, `EsameIntermedio`, `EsameFinale`, `EsitoEsame`, `RisultatoEsame`, `StatoCorso`, `RegoleDiAmmissione`.

### Cosa NON fa
Non sa come vengono mostrati i dati né dove vengono salvati. Non coordina una partita: quello è dei service.

Dettaglio: [Package Model](Package-Model)

---

## `relax`

### Di cosa si occupa
Dei **modi di rilassarsi** che riducono lo stress dello studente.

### Cosa contiene
L'interfaccia `AttivitaRelax` e le tre attività `Sport`, `UscitaConAmici`, `Videogiochi`.

### Cosa NON fa
Non decide quando ci si può rilassare né quante volte: lo fa `RelaxService`, nel package `service`. Le attività sanno solo cosa fanno quando vengono eseguite.

Dettaglio: [Package Relax](Package-Relax)

---

## `service`

### Di cosa si occupa
Di **far funzionare una partita**: cosa succede quando il giocatore studia, sostiene una prova, si rilassa, inizia o riprende una partita. Offre alla grafica un unico punto d'ingresso.

### Cosa contiene
- il coordinatore: `GameEngine`, `GameEngineFactory`;
- le regole: `VerificaService`, `EsameService`, `StudioService`, `RelaxService`;
- l'accesso: `AccessoService`, `AccessoNonRiuscitoException`;
- la notifica: `AscoltatoreDiPartita`.

### Cosa NON fa
Non conosce JavaFX, quindi non sa nulla di schermate. Non sa come sono scritti i file: parla con i repository tramite interfacce.

Dettaglio: [Package Service](Package-Service)

---

## `persistence`

### Di cosa si occupa
Del **passaggio tra i file e gli oggetti**: legge i corsi da `corsi.xml` (controllandoli con uno schema) e legge e scrive i salvataggi in `salvataggio.xml`.

### Cosa contiene
Le interfacce `ReadRepository` e `Repository`, e le implementazioni XML `XmlCorsoRepository` e `XmlStudenteRepository`.

### Cosa NON fa
Non contiene regole di gioco. Il resto del programma conosce solo le interfacce: solo `GuiApp` sceglie le classi XML.

Dettaglio: [Package Persistence](Package-Persistence)

---

## `gui` (e `gui.controller`)

### Di cosa si occupa
Di **mostrare il gioco e raccogliere le azioni del giocatore**, con JavaFX. Le schermate sono descritte in file FXML, i controller le collegano al gioco, e alcuni componenti grafici sono disegnati a mano (mappa, segnaposti, barre).

### Cosa contiene
- `GuiApp`: avvio e navigazione tra le schermate;
- i controller in `gui.controller`, uno per schermata;
- i componenti grafici: `SfondoIllustrato`, `SegnapostoLuogo`, `SegnapostoCorso` (con `IngrandimentoSegnaposto`), `PulsantiRisposta`, `BarraStato`, `TestoContornato` e altri;
- i supporti: `CaricatoreFxml`, `Schermata`, `Caratteri`, `Luogo`, `LuogoDiRelax`, `RegoleDelGioco`, `TestiEsame`.

### Cosa NON fa
Non contiene regole di gioco: per le azioni che cambiano la partita i controller chiamano `GameEngine`, e mostrano il risultato leggendo lo stato dello `Studente`.

Dettaglio: [Package GUI](Package-GUI)

---

## Dove mettere una modifica
Un criterio pratico per capire in quale package va una nuova funzionalità.

| Voglio... | Si lavora in |
|---|---|
| cambiare una soglia, un premio, una penalità | `model` o `service` (costante con nome nella classe che possiede la regola) |
| aggiungere un'attività di relax | `relax` (poi una riga in `gui.LuogoDiRelax`) |
| aggiungere un corso o una domanda | nessun package: solo `corsi.xml` |
| cambiare dove si salva | `persistence` (poi `GuiApp`) |
| cambiare l'aspetto di una schermata | `gui` (FXML e CSS) |

Per l'elenco completo vedi [Estendibilità](Estendibilita).

## Pagine collegate
- [Package Model](Package-Model), [Package Service](Package-Service), [Package Relax](Package-Relax), [Package Persistence](Package-Persistence), [Package GUI](Package-GUI);
- principi e pattern applicati: [Principi SOLID](Principi-SOLID);
- formato dei file: [Organizzazione dei Dati](Organizzazione-dei-Dati).
