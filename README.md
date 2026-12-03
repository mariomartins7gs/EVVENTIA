# EVVENTIA

EVVENTIA è un progetto didattico per la gestione commerciale e l'analisi dei flussi di un evento. Il repository pubblico descrive una soluzione realizzabile e verificabile, mantenendo separati documentazione, ambienti operativi e dati riservati.

## Obiettivo

Collegare tre capacità principali:

- gestione del percorso commerciale, dallo stand al contratto;
- acquisizione e governo dei dati dell'evento;
- indicatori aggregati per staff ed espositori autorizzati.

## Snapshot SAL2 — 3 dicembre 2026

Lo snapshot SAL2 mostra il valore integrato della soluzione: preparazione commerciale, operatività sul campo e un modello dati condiviso. La documentazione distingue deliberatamente le funzionalità validate dalle verifiche ancora aperte in vista della consegna finale.

- [Review prodotto e business SAL2](docs/SAL2_2026-12-03/SAL2_Review.md)
- [Presentazione SAL2](docs/SAL2_2026-12-03/SAL2_Presentation.html)

## Contenuto pubblico

Il repository contiene esclusivamente:

- architettura di riferimento;
- principi del modello dati e della sicurezza;
- roadmap per Gate e snapshot SAL2;
- regole di governo e pubblicazione.

Non contiene codice applicativo operativo, esportazioni Power Apps, credenziali, URL operativi, dati cliente o documentazione di assegnazione individuale.

## Architettura in breve

```mermaid
flowchart LR
    A[Applicazione commerciale] --> B[API applicativa]
    C[Sorgenti evento] --> D[Pipeline di acquisizione]
    B --> E[(Database relazionale)]
    D --> E
    E --> F[Viste KPI]
    F --> G[Dashboard autorizzate]
```

La soluzione adotta un database relazionale come fonte unica dei dati governati. L'interfaccia applicativa e i processi di caricamento accedono allo stesso modello tramite contratti versionati.

I riferimenti operativi sono espressi con placeholder, per esempio:

- `[API_BASE_URL]`
- `[ENVIRONMENT_NAME]`
- `[SECURITY_CONTACT]`

## Stato per Gate

| Gate | Risultato | Stato |
|---|---|---|
| G1 | Contratto, modello dati, KPI e controllo accessi | Superato |
| G2 | Percorso commerciale e dati storici verificabili | Review SAL2 |
| G3 | Vertical slice evento e dashboard | Pianificato |
| G4 | Qualità, privacy e hardening | Pianificato |
| G5 | Demo riproducibile | Pianificato |

## Documentazione

- [Architettura](docs/ARCHITECTURE.md)
- [Dati e privacy](docs/DATA_AND_PRIVACY.md)
- [Governance](docs/GOVERNANCE.md)
- [Roadmap](docs/ROADMAP.md)
- [Politica di pubblicazione](PUBLICATION_POLICY.md)

## Nota di sicurezza

Tutti gli esempi devono usare dati sintetici. Eventuali segnalazioni di sicurezza devono essere inviate a `[SECURITY_CONTACT]` senza pubblicare dettagli sensibili in una issue.
