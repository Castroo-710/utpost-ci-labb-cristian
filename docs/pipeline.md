# Pipeline – Utpost

Workflow: [`.github/workflows/ci.yml`](../.github/workflows/ci.yml). Körs på varje PR mot `main` och varje push till `main`.

## Flödet

```mermaid
flowchart LR
  B[branch + commit] --> PR[pull request mot main]
  PR --> Q[Kvalitet<br/>npm ci · lint · format:check · test]
  PR --> BU[Bygg<br/>npm ci · build → artefakt]
  Q --> S{status checks<br/>gröna?}
  BU --> S
  S -->|nej| F[fixa och pusha igen<br/>körningen startar om]
  F --> PR
  S -->|ja| M[merge]
  M --> MAIN[push till main<br/>samma jobb körs igen]
```

## Vad varje steg fångar, och hur lång tid det tar

Tiderna kommer från [körningen på `main`](https://github.com/Castroo-710/utpost-ci-labb-cristian/actions/runs/50300076968) efter merge av PR #2. Jobben körs parallellt, så hela körningen tog **21 s** från start till slut.

| Jobb | Steg | Kommando | Fångar | Tid |
|---|---|---|---|---|
| Kvalitet | Installera | `npm ci` | att lockfilen och `package.json` stämmer överens; CI får exakt samma versioner som vi | 4 s |
| Kvalitet | Lint | `npm run lint` (ESLint på `client/`) | oanvända variabler, odefinierade namn, fel i Vue-templates | <1 s |
| Kvalitet | Format | `npm run format:check` (Prettier, bara kontroll) | filer som inte formaterats; CI ändrar inget, det gör man lokalt | 1 s |
| Kvalitet | Test | `npm test` (`vitest run`) | ett röktest på guidevyn: att vyn renderar guiderna från API:et | 1 s |
| Bygg | Bygg | `npm run build` (`vite build`) | importfel och trasiga templates, sådant som bara syns vid bygge | 2 s |

Det som tar längst är uppsättningen runt kommandona: `setup-node` med npm-cachen (2–5 s) och `npm ci` (4 s). Själva kontrollerna tar några sekunder tillsammans.

**Om körningen blev för långsam** tar jag först bort det dubbla `npm ci`: båda jobben installerar allt, inklusive React-klientens beroenden i `web/`. Bygg kunde i stället köras som ett steg sist i Kvalitet. Det skulle kosta parallelliteten men spara en installation.

## Rulesetet på `main` ("Skydda main")

| Regel | Inställning |
|---|---|
| Pull request krävs | ja, ingen pushar direkt till `main` (provat: `git push origin main` nekas med `GH013: Repository rule violations`) |
| Godkännare | 0 i det här labbrepot, eftersom jag gör labben ensam och inte kan godkänna min egen PR. I teamrepot är det minst 1 |
| Status checks som krävs | **Kvalitet** och **Bygg**, namnen är jobbens `name:` |
| Branchen uppdaterad mot `main` | ja (`strict`), annars testas kod som aldrig kommer att finnas på `main` |
| Force push och radering av `main` | blockerat |
| Bypass | ingen, så reglerna gäller även admins |
| Enforcement | Active |

## Beviset: en PR som blockerades och sedan blev grön

[PR #2](https://github.com/Castroo-710/utpost-ci-labb-cristian/pull/2): den första commiten lade till `const maxResults = 50` utan att använda den. **Kvalitet** blev rött (`'maxResults' is assigned a value but never used  no-unused-vars`), och merge nekades: *the base branch policy prohibits the merge*. Fixen använder konstanten i sökresultatet, och då blev båda jobben gröna och PR:en kunde mergas.

## Vanliga fel

- **Grönt lokalt, rött i CI:** kör samma kommandon lokalt innan push (`npm run lint`, `npm run format:check`, `npm test`, `npm run build`).
- **`format:check` rött:** kör `npm run format --workspace=client` lokalt och committa. CI kör aldrig `--write`.
- **PR:en väntar på "Expected":** status checken i rulesetet heter fel. Den måste heta som jobbets `name:`, alltså Kvalitet och Bygg.
