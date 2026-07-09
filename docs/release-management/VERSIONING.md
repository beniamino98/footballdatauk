# footballR / footballdatauk Release Management

Questo documento definisce il processo minimo per versionare il package,
registrare gli update e mantenere una traccia auditabile dei fix prima della
submission CRAN.

## Baseline beta

- Package: `footballdatauk`
- Versione package corrente: `0.1.1`
- Versione sviluppo GitHub successiva: `0.1.1.9000`
- Versione target CRAN beta: `0.1.1`
- Data audit iniziale: `2026-06-06`
- Timezone audit: `Europe/Rome`
- Stato submission: pronta con NOTE documentate in `cran-comments.md`.

## Release register

| Versione | Data | Tipo | Issue | Sintesi | Verifiche |
| --- | --- | --- | --- | --- | --- |
| `0.1.0` | - | Baseline | - | Versione base con API `ftuk_*`, dataset `serieA`, documentazione e test iniziali. | Verifiche non registrate in questo tracker. |
| `0.1.0.9000` | `2026-06-06` | Beta / CRAN prep | `FBR-001..FBR-006` aperte | Creato processo release-management GitHub-only e tracker CRAN-ready. | Analisi statica pacchetto; `R CMD check --as-cran` non ancora eseguito. |
| `0.1.1` | `2026-06-06` | CRAN submission candidate | `FBR-001..FBR-006` chiuse | Risolti blocker CRAN: metadati aggiornati, `NEWS.md`, `cran-comments.md`, fix wrapper legacy, test aggiuntivi, README e tracker aggiornati. | `R CMD build .` OK; `R CMD check --as-cran footballdatauk_0.1.1.tar.gz`: 0 ERROR, 0 WARNING, 3 NOTE documentate. |

## Versioning

Usare una convenzione compatibile con CRAN per package R:

- `MAJOR`: cambi incompatibili su API pubbliche, schema dati restituito o
  workflow utente.
- `MINOR`: nuove funzionalita compatibili, nuovi helper esportati o nuovi
  flussi senza rompere codice esistente.
- `PATCH`: fix compatibili, correzioni documentazione/test, metadata cleanup e
  blocker CRAN senza cambio di comportamento pubblico.
- `.9000`: versione di sviluppo GitHub tra due release CRAN.

Esempi:

| Tipo | Esempio | Uso |
| --- | --- | --- |
| Patch | `0.1.0` -> `0.1.1` | Fix CRAN-ready, bug fix compatibili. |
| Minor | `0.1.0` -> `0.2.0` | Nuove funzioni compatibili. |
| Major | `0.1.0` -> `1.0.0` | API o schema dati breaking. |
| Dev | `0.1.0` -> `0.1.0.9000` | Sviluppo GitHub, non submission CRAN. |

## Issue ID

Ogni bug, incompletezza o debito tecnico entra nel tracker con ID progressivo:

```text
FBR-001
FBR-002
FBR-003
```

Non riusare ID chiusi. Se un problema riappare, creare un nuovo ID e collegarlo
nel campo `Linked issue` o nella verifica della nuova issue.

## Gravita

| Gravita | Uso |
| --- | --- |
| Critical | Blocca build/submission, corrompe output o introduce rischio forte su dati/API. |
| High | Probabile blocker CRAN o core workflow non affidabile. |
| Medium | Rischio reale, copertura incompleta, compatibilita o processo non chiuso. |
| Low | Pulizia, documentazione, test aggiuntivi, maintainability. |

## Stato

| Stato | Significato |
| --- | --- |
| Open | Problema confermato e non preso in carico. |
| In progress | Fix o verifica in corso. |
| Blocked | Serve una decisione, dato esterno o dipendenza non disponibile. |
| Ready for review | Fix completato localmente, in attesa di review/verifica finale. |
| Done | Fix verificato e registrato con data, versione e prova. |
| Won't fix | Chiuso intenzionalmente con motivazione. |

## Campi obbligatori per ogni issue

- `Issue ID`
- `Severity`
- `Affected area`
- `Affected functions/files`
- `Evidence`
- `Recommended fix`
- `Status`
- `Done checkbox`
- `Completion date`
- `Fixed in version`
- `Verification`

## Regola per ogni modifica significativa

Prima di un push o di una submission rilevante:

1. Aggiornare il tracker Excel.
2. Chiudere le issue risolte solo con prova di verifica.
3. Aggiungere una riga al `Release register`.
4. Incrementare la versione se cambia comportamento, API, schema dati,
   documentazione pubblica o stato CRAN.
5. Citare gli ID issue nei commit, pull request o note interne.

## File di riferimento

- Tracker operativo: `footballR_cran_readiness_tracker_v0.xlsx`
- Processo versioning: `VERSIONING.md`
