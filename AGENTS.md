# Agent Notes — Word Development Database

## What this project is

A single-page application (SPA) for developing and managing new words in
Gamilaraay, Yuwaalaraay, and Yuwaaliyaay languages. It supports a community
word development process: proposing words, documenting rationale and etymology,
managing alternatives, recording endorsements, and advancing words from
proposed → endorsed → in-dictionary status.

Primary source of truth for requirements: `terms-of-reference.md`
Living specification: `spec.md`
Application: `word-development-database.html` (single file, no build step, no server)

---

## Standing instructions

### After every change to `word-development-database.html`

Update `spec.md` to reflect any changes to:
- Data models (new fields, removed fields, changed types)
- Business logic (status rules, endorsement thresholds, validation)
- UI views (new views, removed views, renamed views)
- Routing (new routes)
- Storage keys
- Export/import format

Update the sample data to reflect any substantial new or previously missing capabilities

If the change is minor (copy, colour), a one-line note in the changelog
section of `spec.md` is sufficient. If it changes structure or behaviour,
update the relevant section(s) fully.

### When given new instructions

1. Read `spec.md` and `word-development-database.html` before making changes
2. Make changes to `word-development-database.html`
3. Update `spec.md` to match
4. Update the sample data

---

## Architecture rules (do not change without updating spec)

- **Single file**: everything lives in `word-development-database.html` — HTML, CSS, JS
- **No build step, no bundler, no npm**: must be hostable by dropping the
  file onto any static web server or opening locally in a browser
- **No external runtime dependencies**: no CDN scripts, no framework imports.
  Google Fonts is acceptable if already present.
- **Storage**: browser `localStorage` only. Keys are versioned (e.g.
  `wdd_words_v1`) so format migrations can be detected.
- **Routing**: hash-based (`#/words`, `#/words/:id`, etc.)
- **Rendering**: innerHTML string templates. All user content must be passed
  through `esc()` before insertion.

---

## Code conventions

- JS is plain ES6+ in a single `<script>` block, no modules
- State lives in the `State` object (in-memory, resets on load) and `DB`
  (localStorage-backed)
- Views are functions that return HTML strings: `viewWordList()`,
  `viewWordDetail(id)`, etc.
- Event handling uses delegation on `#app` plus form `submit` listeners
  attached after each render in `attachFormHandlers(route)`
- `toast(msg)` for non-blocking feedback; `confirm()` for destructive actions
- `uuid()` generates all IDs; `now()` returns ISO timestamps

---

## Data model summary (see spec.md for full detail)

```
Word         { id, word, language, gloss, need, origin, notes,
               informantIds[], tags[], status, proposedBy,
               alternatives[], endorsements[], createdAt, updatedAt }

Alternative  { id, word, notes, proposedBy, createdAt, endorsements[] }

Endorsement  { name, role, type, note, date }
             type: 'speaker' | 'cultural-authority'

Informant    { id, name, community, role, notes, createdAt }
```

Status values: `'proposed'` | `'endorsed'` | `'in-dictionary'`

Languages: `'gamilaraay'` | `'yuwaalaraay'` | `'yuwaaliyaay'`
