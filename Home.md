# La Torre degli Appelli — Wiki

**La Torre degli Appelli** è un gioco di ruolo in Java con interfaccia JavaFX, realizzato per l'esame di *Metodologie di Programmazione* (Università di Camerino, a.a. 2025/26).

Il giocatore veste i panni di uno studente di Camerino: studia i corsi rispondendo a domande, tiene sotto controllo lo **stress**, sblocca e supera **prove intermedie** ed **esami finali** e accumula **CFU** a ogni esame finale superato. La torre dell'università è la mappa della progressione: un piano per corso, la laurea in cima.

## Indice della Wiki

- [Requisiti e Traccia](Requisiti-e-Traccia)
- [Funzionalità](Funzionalita)
- [Architettura](Architettura)
- [Responsabilità dei Package](Responsabilita-dei-Package)
  - [Package Model](Package-Model)
  - [Package Service](Package-Service)
  - [Package Relax](Package-Relax)
  - [Package Persistence](Package-Persistence)
  - [Package GUI](Package-GUI)
- [Principi SOLID](Principi-SOLID)
- [Organizzazione dei Dati](Organizzazione-dei-Dati)
- [Testing](Testing)
- [Estendibilità](Estendibilita)
- [Limiti Noti](Limiti-Noti)
- [Uso dell'AI](Uso-dell-AI)

## Avvio rapido

```bash
git clone https://github.com/ByteVerse0/La-Torre-degli-Appelli.git
cd La-Torre-degli-Appelli
```
poi

```bash
./gradlew build
./gradlew run
```

## Informazioni sul progetto

| | |
|---|---|
| Linguaggio | Java 25 |
| Interfaccia grafica | JavaFX 25 |
| Build | Gradle 9.5.1 (wrapper) |
| Test | JUnit Jupiter 6 |
| Persistenza | XML (corsi validati con XSD; salvataggio su file) |
| Package base | `it.unicam.cs.mpgc.rpg129063` |

## Cosa documenta questa Wiki

Funzionalità del gioco, organizzazione del codice in package, responsabilità delle classi principali, principi SOLID, formato dei dati, strategia di test ed estendibilità. Per l'installazione e i comandi fare riferimento al README.
