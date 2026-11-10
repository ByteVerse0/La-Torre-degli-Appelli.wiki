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
