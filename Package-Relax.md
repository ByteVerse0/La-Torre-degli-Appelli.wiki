# Package `relax`

## A cosa serve
Il package `relax` contiene i **modi di rilassarsi** con cui lo studente abbassa il proprio stress: fare sport, uscire con gli amici, giocare ai videogiochi.

Ogni modo è una classe a sé. Il resto del gioco sa soltanto che esiste "un'attività di relax" da eseguire, senza sapere quale sia. Aggiungere un'attività nuova non richiede di modificare le regole del gioco: oltre alla nuova classe serve soltanto associarla a un luogo.

## Come è fatto
Il package è piccolo: un'interfaccia e tre classi che la implementano.

| Classe | Ruolo | Effetto |
|---|---|---|
| `AttivitaRelax` | Contratto: dice cosa sa fare un'attività di relax | — |
| `Sport` | Attività concreta | −20 stress |
| `UscitaConAmici` | Attività concreta | −15 stress |
| `Videogiochi` | Attività concreta | −10 stress |

È un'applicazione del pattern **Strategy**: un comportamento (l'effetto di un relax) viene separato da chi lo usa e reso intercambiabile.

---

## `AttivitaRelax`

### A cosa serve
È il contratto comune a tutte le attività di relax. Ha un solo metodo, `esegui(Studente)`, che applica l'effetto allo studente.

### Perché esiste
Chi deve far rilassare lo studente (`RelaxService`) non deve sapere se si tratta di sport o di videogiochi: gli basta chiamare `esegui`. Senza questa interfaccia servirebbe un `if` o uno `switch` sul tipo di attività, e ogni nuova attività obbligherebbe a modificarlo.

### Cosa NON fa
Non decide **se** ci si può rilassare. Non controlla quanti relax restano né se c'è ancora stress da togliere: quelle sono regole di `RelaxService` (vedi [Package Service](Package-Service)). Così le responsabilità restano divise: l'attività sa *cosa* fa, il service sa *quando* è permesso.

### Dettaglio da conoscere
Le attività non devono preoccuparsi che lo stress scenda sotto zero: lo impedisce `Studente.riduciStress`, che mantiene il valore tra 0 e 100.

---

## `Sport`, `UscitaConAmici`, `Videogiochi`

### A cosa servono
Sono le tre attività concrete. Ognuna implementa `esegui` riducendo lo stress dello studente di una quantità propria.

### Come funzionano
Hanno tutte la stessa forma: una costante con nome (`RIDUZIONE_STRESS`) con la quantità e un metodo `esegui` che la passa a `Studente.riduciStress`. Per esempio, `Sport` toglie 20 punti di stress, `Videogiochi` solo 10.

### Una nota onesta
Oggi le tre classi differiscono **soltanto per un numero**. Questo porta alla domanda spiegata nella sezione seguente: perché non un enum, come per le difficoltà?

---

## Perché Strategy e non un enum?

Nel [Package Model](Package-Model) la difficoltà delle domande è un enum, proprio perché i tre livelli differiscono solo per dei numeri. Per i relax si è scelto diversamente, anche se oggi il caso è simile. La differenza è in cosa ci si aspetta che cambi:

| | Difficoltà delle domande | Attività di relax |
|---|---|---|
| Cosa varia | solo dei numeri | un **comportamento** |
| Come evolve | restano numeri | può diventare più complesso |
| Scelta | enum | interfaccia + classi |

Una futura attività potrebbe fare più che sottrarre una quantità fissa: per esempio un mini-gioco il cui risultato decide quanto stress si toglie, oppure un'attività con un effetto collaterale. Con un enum di soli numeri servirebbe cambiare la struttura; con una classe per attività basta scrivere la nuova, perché `esegui` può contenere qualsiasi logica.

Ammettere che oggi le tre classi sono molto semplici fa parte della scelta: il costo di questa soluzione è basso (tre classi da poche righe) e il vantaggio è che il punto di estensione è già pronto.

---

## Come si usa: dal clic allo stress che scende
1. `LuogoDiRelax` (nella GUI) associa a ogni luogo della mappa la sua attività: Svago → `UscitaConAmici`, Campo sportivo → `Sport`, Sala Giochi → `Videogiochi`;
2. quando il giocatore preme il pulsante, `RelaxController` passa l'attività del luogo a `GameEngine.rilassati`;
3. `GameEngine` la consegna a `RelaxService`, che controlla che il relax sia permesso;
4. se lo è, `RelaxService` chiama `attivita.esegui(studente)`, senza sapere di quale attività si tratti;
5. lo stress scende e gli osservatori vengono avvisati, quindi la barra si aggiorna.

Il punto in cui si sceglie *quale* attività usare (il passo 1) è l'unico che le conosce per nome: tutto il resto lavora sul contratto `AttivitaRelax`.

---

## Principi SOLID nel package
- **OCP**: una nuova attività è una nuova classe; `Studente` e `RelaxService` non cambiano.
- **LSP**: qualunque attività può essere usata ovunque sia atteso un `AttivitaRelax`, con lo stesso risultato atteso (lo stress non aumenta).
- **ISP**: l'interfaccia ha un solo metodo.
- **DIP**: `RelaxService` dipende dall'astrazione `AttivitaRelax`, non dalle classi concrete.
- Il quadro completo è in [Principi SOLID](Principi-SOLID).

## Estendibilità
Per aggiungere un'attività di relax (per esempio "Studio di gruppo"):
1. crea una classe che implementa `AttivitaRelax`, con il suo effetto in `esegui`;
2. aggiungi una riga nell'enum `Luogo` (nella GUI) per il luogo della mappa in cui si svolge;
3. aggiungi una riga alla lista `TUTTI` del record `LuogoDiRelax`, con luogo, testi e la nuova attività.

La schermata di relax non va toccata: è la stessa per tutti i luoghi. Oggi ogni luogo ha **una sola attività** (`LuogoDiRelax.per` ne restituisce una per luogo e la schermata ha un solo pulsante): più attività nello stesso luogo richiederebbero di modificare la schermata. Vedi [Estendibilità](Estendibilita).

