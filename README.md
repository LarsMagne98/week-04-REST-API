# REST Task API

En ASP.NET Core Web API for å opprette, hente, fullføre og slette oppgaver.
API-et bruker Entity Framework Core med SQLite, og databasen lagres i
`Tasks.db` i prosjektmappen.

## Teknologi

- ASP.NET Core og .NET 11
- Entity Framework Core
- SQLite
- Scalar som API-dokumentasjon i utviklingsmiljø

## Kjøre API-et

Kjør følgende kommando fra prosjektmappen:

```bash
dotnet watch run
```

SQLite-databasen opprettes eller gjenbrukes automatisk fra prosjektets
`Tasks.db`-fil.

## Datamodell

Hver oppgave har følgende egenskaper:

```json
{
  "id": 1,
  "title": "Handle",
  "description": "Kjøpe melk",
  "isComplete": false,
  "dueDate": "2026-12-10T12:00:00"
}
```

Ved opprettelse sendes `UserTaskDto` med bare de feltene brukeren skal kunne
angi:

```json
{
  "Title": "Handle",
  "description": "Kjøpe melk",
  "dueDate": "2026-12-10T12:00:00"
}
```

## Endepunkter

De faktiske ruter som genereres av denne versjonen av API-et er listet nedenfor.

| Metode   | Rute                          | Beskrivelse                         |
| -------- | ----------------------------- | ----------------------------------- |
| `GET`    | `/Tasks/Get`                  | Henter oppgaver med valgfrie filtre |
| `GET`    | `/Tasks/GetComplete/complete` | Henter fullførte oppgaver           |
| `GET`    | `/Tasks/GetPending/pending`   | Henter ventende oppgaver            |
| `GET`    | `/Tasks/Get/{id}`             | Henter én oppgave                   |
| `POST`   | `/Tasks/Post`                 | Oppretter en oppgave                |
| `PATCH`  | `/Tasks/Patch/complete{id}`   | Merker oppgaven med ID som fullført |
| `DELETE` | `/Tasks/Delete/{id}`          | Sletter oppgaven med ID             |

### `GET /Tasks/Get`

Støtter følgende valgfrie query-parametre:

- `Title`: filtrerer på tittelen
- `Description`: filtrerer på beskrivelsen
- `StartDate`: returnerer oppgaver etter denne datoen
- `EndDate`: returnerer oppgaver før denne datoen

Filtrering på tekst er uavhengig av store og små bokstaver.

## Hurtig test i Scalar

1. Start API-et med `dotnet watch run`
2. Nettleseren skal åpne automatisk.
3. Velg **Tasks** og test `POST /Tasks/Post`.
4. Test `GET /Tasks/Get/{id}` med denne ID-en.
5. Test `PATCH /Tasks/Patch/complete{id}` for å fullføre oppgaven.
6. Test `GET /Tasks/GetComplete/complete` eller `GET /Tasks/GetPending/pending`.
7. Test `DELETE /Tasks/Delete/{id}` for å slette oppgaven.

## Struktur

- `Controller/` - API-endepunkter
- `Model/` - databasemodell og DTO-klasser
- `Interfaces/` - kontrakt for datakontekst
- `Migrations/` - Entity Framework-migreringer
- `Tasks.db` - lokal SQLite-database
