# frontend-lcs

Frontend della **Lega Calcio Studenti (LCS)** / **eStudentsLeague**. Il sito presenta la home della lega, le competizioni cittadine, squadre, partite, classifica nazionale, blog, team e pagine informative.

I contenuti di tornei, squadre e partite arrivano da moduli JavaScript locali (`src/data/`). Gli articoli del blog sono file Markdown in `content/posts/`. Non c’è un client HTTP verso un backend in questo repository.

## Stack

Versioni dichiarate in `package.json`:

| Pacchetto | Versione | Ruolo nel progetto |
| --- | --- | --- |
| Next.js | 15.5.9 | App Router, script `dev`/`build` con Turbopack |
| React / React DOM | 19.1.0 | UI |
| GSAP | ^3.13.0 | Animazioni (nav, hero, scroll reveal, slider) |
| gray-matter | ^4.0.3 | Front matter dei post Markdown |
| remark / remark-html | ^15.0.1 / ^16.0.1 | Conversione Markdown → HTML |
| ESLint | ^9 | Lint (`eslint-config-next` 15.5.3) |

Dipendenze dichiarate ma **non importate** nel codice sorgente attuale:

- `@fortawesome/fontawesome-free`
- `@vercel/speed-insights`

Requisiti locali: Node.js compatibile con Next.js 15 (in pratica Node 18.18+; in questo ambiente è stato usato Node 22).

Alias di import: `@/*` → `./src/*` (`jsconfig.json`).

## Struttura essenziale

```
content/posts/          Articoli Markdown del blog (front matter + corpo)
public/                 Asset statici (loghi città, sfondi, foto home, partner)
src/app/                Route App Router
src/components/         Componenti UI (nav, footer, slider, mappe, reveal GSAP)
src/data/               Dati mock di leghe, squadre, partite, classifica
src/lib/blog.js         Lettura e rendering dei post da content/posts
next.config.mjs         Immagini remote consentite da images.unsplash.com
```

Route principali:

| Percorso | Contenuto |
| --- | --- |
| `/` | Home LCS |
| `/competitions` | Elenco competizioni cittadine |
| `/competitions/[city]` | Pagina lega (slug in `localleagues`) |
| `/competitions/[city]/[section]` | Sezioni città (`squadre`, `partite`, `classifica`, …) |
| `/competitions/[city]/squadre/[teamId]` | Dettaglio squadra |
| `/competitions/[city]/partite/[matchId]` | Dettaglio partita cittadina |
| `/competitions/[city]/blog/[blog]` | Articolo blog |
| `/Squadre`, `/Partite`, `/Classifica` | Pagine nazionali (cartelle con iniziale maiuscola) |
| `/Partite/[matchId]` | Dettaglio partita nazionale |
| `/team`, `/contatti`, `/privacy`, `/terms` | Team, contatti, pagine legali |

Slug delle leghe in `src/data/CorrectDataStructure.js`: `leonessacup`, `olympiuscup`, `turascup`, `boracup`, `ferreacup`, `molecup`.

La navigazione punta a `/squadre`, `/classifica` e `/partite` in minuscolo, mentre le cartelle App Router nazionali usano l’iniziale maiuscola. Su host case-sensitive questi path non coincidono.

## Avvio locale

```bash
npm install
npm run dev
```

Il server di sviluppo è quello predefinito di Next.js: [http://localhost:3000](http://localhost:3000).

Altri script:

```bash
npm run build    # next build --turbopack
npm run start    # next start (dopo la build)
npm run lint     # eslint
```

## Variabili d’ambiente

L’unica variabile letta dal codice è:

| Nome | Dove | Note |
| --- | --- | --- |
| `NEXT_PUBLIC_GOOGLE_MAPS_KEY` | `src/components/StadiumMap.jsx` | Opzionale. Serve all’embed Google Maps quando lo stadio ha latitudine e longitudine. Se manca, il codice usa il placeholder `YOUR_KEY`. Con solo l’indirizzo l’embed non usa la chiave. |

Non ci sono altre `process.env` nel sorgente. Non committare file `.env*` con valori reali.

Esempio (solo nome, nessun segreto):

```bash
NEXT_PUBLIC_GOOGLE_MAPS_KEY=
```

## Dati e contenuti

- **Leghe, squadre, giocatori, stadi, partite cittadine:** `src/data/CorrectDataStructure.js` (export `localleagues`, `teams`, `players`, `stadiums`, `matches`, `matchEvents`). I commenti nel file citano endpoint tipo `GET /localleagues/`, ma il frontend importa i dati dal modulo, senza fetch.
- **Partite e tabellone nazionali:** `src/data/eslData.js` (`eslMatches` e default export per `/Classifica`).
- **Blog:** `content/posts/*.md`. `src/lib/blog.js` filtra per campo `city` del front matter.
- **Immagini remote:** `next.config.mjs` consente solo `https://images.unsplash.com`.

## Note sul repository

- Homepage GitHub impostata su `https://m8lapi.tech`: al 24 dicembre 2026 il dominio risolve (`198.18.128.2`) ma HTTPS fallisce l’handshake TLS e HTTP restituisce una risposta vuota. Non va considerato un sito live finché non torna raggiungibile.
- In root è presente `index.html` (“Sito in manutenzione”): non è una route Next.js.
- Licenza: Apache License 2.0 (`LICENSE`).
