# Browser Edition

Lamplight also includes its earlier canvas-based browser edition. It has its own saves
and its own features, most notably a large library of real books.

```bash
python game_server.py            # then open http://127.0.0.1:8765
python game_server.py --port 9000
```

## English book library

- **1,200 complete English books** from [Project Gutenberg](https://www.gutenberg.org/),
  with at least 150 on each of six shelves: science, philosophy, literature, history,
  politics and religion. A book can be on more than one shelf.
- Search by title, author or subject, and take **up to 12 books** to the computer.
- Books are downloaded when you first open them and then cached in
  `output/lamplight/books/` for offline reading.
- The reader has in-book search, detected chapters, a saved position, font and size
  settings, and a night theme. Its page numbers don't match any printed edition.
- `python game_catalog.py` rebuilds the catalog from Gutenberg's
  [official RDF metadata](https://www.gutenberg.org/ebooks/offline_catalogs.html). The
  catalog only accepts editions that Gutenberg marks as public domain in the USA, and
  that label doesn't settle their status in other countries
  ([Gutenberg's permission policy](https://www.gutenberg.org/policy/permission.html)).

## The writing computer

- **Seven formats**, in **automatic**, **guided** or **manual** mode. Guided mode
  pauses at each decision point so you can answer.
- The editor supports Markdown, saves manuscripts locally and exports `.md`.
- The five residents give feedback. They can share one model, or each use a different
  one. Their prompts include samples from your books and up to 60,000 characters of
  your manuscript. Their replies never replace your text automatically.
- Generation keeps checkpoints in `output/lamplight/jobs/`. If the server restarts
  during a job, the job is marked as interrupted and its files stay available.

## Letters across time (shortcut 6)

This is the original English/Spanish campaign, running from 1630 to 1930 in 50-year
jumps. You study library notes, write manuscripts, take copyist shifts and deliver
commissions. Mail costs postage. Replies are **prepared fictional debates**, or, with
**Send with AI reply**, a period-limited AI response to your particular argument. The
campaign can be played entirely without a key or a network connection.

## Settings

The browser edition reads providers from `.env` (`AW_API_KEY`, `AW_BASE_URL`,
`AW_MODEL_PRO`, `AW_MODEL_FLASH`). In **Settings** you can change providers, fallbacks,
models and a local monthly call budget, and you can add custom OpenAI-compatible
providers by naming an environment variable that holds the key. Keys are never sent
to the browser. Only one AI task runs at a time.

## Around the room

Walk with WASD or the arrow keys, interact with E, or click to move. Every feature has
a shortcut. The coffee maker has a minigame, and Miso the cat has three hidden rewards.
All the pixel art in the browser edition is drawn locally on a canvas, without any
external assets.
