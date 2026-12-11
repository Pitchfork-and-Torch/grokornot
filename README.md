# grokornot

Guess whether an AI answer is Grok or another model. Five modes: Classic packs, Endless, Daily Challenge, Detective, and Battle. Scores and an optional display name stay in this browser.

Homepage: https://github.com/Pitchfork-and-Torch/grokornot

## Install

```bash
npm install
```

## Usage

```bash
npm run dev
```

Open http://127.0.0.1:8080

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the app on port 8080 |
| `npm run build` | Production build. Database migrations run only when `DATABASE_URL` is set |
| `npm run preview` | Serve the production build on port 8080 |
| `npm run typecheck` | Typecheck |
| `npm run lint` | Lint |
| `npm test` | Run the progress-data checks |

Play from the home screen. A link that ends in `?c=` replays that shared deck.

## License

MIT. Issues on this repo only.
