# Mishkāt commentary data (schema 1)

The reader loads `data/meta.json` first, then one file per book listed in `meta.books`.
Everything here is written by `tools/sync_mishkat_from_artifact.py`; do not hand-edit.
All text is stored as **segments**, never as HTML, so nothing from the source page is
ever inserted with `innerHTML`.

## `data/meta.json`

```json
{
  "schema": 1,
  "rev": 1,                                  // +1 on every sync that changes content
  "syncedAt": "2026-11-04T10:30:00Z",        // time of the last content-changing sync
  "source": {
    "title": "Mishkāt Kitāb al-Nikāḥ",
    "url": "https://claude.ai/artifact/QxF39U6v4PWEtE3JRJ8PvR",
    "version": "1793730765-58e3",            // artifact version id when known, else sha256[:12] of the page
    "sha256": "…"                            // of the saved page
  },
  "books": [
    { "id": "nikah", "file": "nikah.json", "ar": "كتاب النكاح", "en": "Kitāb al-Nikāḥ",
      "first": 3080, "last": 3100, "count": 23,          // count includes the intro and bāb openings
      "source": { /* same shape as meta.source: the artifact this book was last synced from */ },
      "footer": [ /* segments: that artifact's closing note */ ] }
  ],                                         // sorted by first hadeeth number
  "footer": [ /* segments: the closing editorial note of the most recently synced artifact */ ],
  "changelog": [                             // newest first, at most 30 entries
    { "rev": 1, "at": "…", "version": "…", "book": "nikah",   // "footer": true when only/also the footer changed
      "added": ["nikah-intro", "h3080", …], "removed": [], "changed": [ { "id": "h3081", "what": ["commentaries.mirqat.paras"] } ] }
  ]
}
```

## `data/<book>.json`: an array, one object per section, in page order

```json
{
  "id": "h3080",                 // unique across ALL books: "h<n>" for a hadeeth (Mishkāt numbers are
                                 // global); any other section is "<book>-<artifact id>", e.g. "nikah-intro", "nikah-b1"
  "srcId": "h3080",              // the artifact's own section id, for traceability ("intro" for nikah-intro)
  "kind": "hadeeth",             // "hadeeth" | "intro" (book opening) | "bab" (a bāb's opening, srcId "b<k>")
  "book": "nikah",
  "bab": null,                   // { "n": 1, "ar": "باب النظر إلى المخطوبة وبيان العورات", "en": null } for
                                 // sections after a "(N) باب …" heading (and its "bab" opening); null before
                                 // the first one (the book's opening bāb is unnamed in the page) and for intro
  "fasl": { "n": 1, "ar": "الفصل الأول", "en": "al-Faṣl al-Awwal" },  // null for intro and bab sections;
                                 // n 1/2/3… = al-Faṣl al-Awwal/al-Thānī/al-Thālith…; a bāb heading resets it
                                 // and the faṣl headings after it apply within that bāb
  "n": 3080,                     // null for intro and bab sections
  "label": "Hadeeth 3080 · al-Faṣl al-Awwal",   // the .num line as printed
  "matn": [ /* segments */ ],    // includes { "t": "[خ: ٥٠٦٦، م: ١٤٠٠]", "ref": true } runs
  "grading": [ "[٣٠٩٢] ضعيف لإرساله." ],      // every grading line found under any commentary (may be empty)
  "commentaries": [              // a hadeeth always has the 3 Arabic ones, in this order; an opening (intro or bāb) may omit a commentator with
                                 // nothing on the title. The Urdu one ("mazahir") follows as the fourth when the page has it
    {
      "key": "mirqat",           // "mirqat" | "tibi" | "lamaat" | "mazahir" (Maẓāhir-e-Ḥaqq, Urdu)
      "lang": "ur",              // only on the Urdu commentary; absent means Arabic
      "heads": [ 0 ],            // only on the Urdu commentary: indices into paras that are sub-headings (may be [])
      "src": "مرقاة المفاتيح",   // the article heading
      "cite": "Mirqāt 6/237–238 · PDF p. 238–239",
      "work": "Mirqāt", "vol": 6, "pages": "237–238", "pdf": "238–239",
      "paras": [ [ /* segments */ ], … ],
      "centered": [ 2 ],                        // indices into paras printed centred (verse lines); usually []
      "editorial": [ [ /* segments */ ] ],      // extra .src lines, e.g. "Apparent misprints kept as printed: …"
      "footnotes": [ { "id": "n-h3080-M-1", "mark": "١", "body": [ /* segments */ ] } ],   // the letter is M, T, L or Q (Maẓāhir)
                                                // ids unique across all books; the opening's are
                                                // namespaced too: "n-intro-T-1" -> "n-nikah-intro-T-1"
      "refs": [ [ /* segments */ ] ],           // p.ref lines (takhrīj and gradings), in order
      "grading": "[٣٠٩٢] ضعيف لإرساله."        // the p.ref line that grades the hadeeth, or null
    }
  ]
}
```

## Segments

A paragraph is an array of runs. Exactly one of `t` or `fn` is set.

| Run | Meaning |
|---|---|
| `{ "t": "…" }` | plain text |
| `{ "t": "…", "b": true }` | bold: hadeeth wording quoted by the commentator |
| `{ "t": "…", "ref": true }` | a source reference such as the matn's `[خ: ٥٠٦٦]` |
| `{ "t": "…", "rtl": true }` | an Arabic run inside an English line (editorial notes) |
| `{ "fn": "n-h3080-M-1", "mark": "١" }` | a footnote reference; `fn` equals a `footnotes[].id` in the same commentary |

Flags can combine (`b` and `rtl`). Joining every run's `t` (and `mark` for `fn`) gives the text
exactly as the artifact shows it, after whitespace runs collapse to one space.

## Additions made by the parser agent (all additive; nothing above was renamed or removed)

- `commentaries[].centered`: indices of paragraphs the artifact centres (the intro's Lamaʿāt verse
  "أيها المُنكحُ الثُّريّا سُهيلاً ..."). Always present, usually `[]`. Render those paragraphs centred.
- `books[].source` and `books[].footer`: per-book provenance, so syncing a second book's artifact
  does not lose the first book's. `meta.source` / `meta.footer` keep their meaning (latest sync).
- Section ids: hadeeth `h<n>`, everything else `<book>-<srcId>` (`nikah-intro`), plus `srcId` with
  the artifact's original id. Footnote ids `n-<srcId>-…` of such sections become `n-<id>-…`.
  The sync aborts if a section or footnote id is already used by another book.
- Text never contains bidi embedding/override/isolate controls (U+202A–202E, U+2066–2069): the sync
  rejects them. The marks U+200E, U+200F (used around "/" in references) and U+061C may appear.
- `changelog[].book` (the book that sync touched) and optional `changelog[].footer: true`.
- `bab` is `{ n, ar, en }`; `en` is `null` until known. The artifact's `<h2 class="bab">` carries both
  faṣl headings (الفصل الأول / الثاني / الثالث → set `fasl`) and bāb headings `(N) باب …` (→ set
  `bab`, reset `fasl` to null). Any other heading text aborts the sync.
- `kind: "bab"`: a bāb's opening (srcId `b<k>`, id `<book>-b<k>`, label "Opening of Bāb k", matn = the
  bāb title, three commentaries; `n` and `fasl` null, `bab` set). Its footnotes are namespaced like
  the intro's (`n-b1-L-1` → `n-nikah-b1-L-1`). It must follow its own `(k) باب …` heading.
- A footnote can only be referenced from `paras` (never from matn, editorial, refs or other footnotes).

## `data/narrators.json`: who narrates each hadeeth, with their al-Ikmāl entries

Written by `tools/build_mishkat_narrators.py` from the hand-checked map in
`tools/mishkat_narrators_map.py` and `app/data/ikmal.json`; do not hand-edit. When a new book is
synced, add its hadeeth to `HADEETH` in the map (and any new people to `PEOPLE`) and rebuild; the
build refuses to write if a hadeeth is missing, a number is not in al-Ikmāl, or a mapped narrator is
not named in that hadeeth's matn.

```json
{ "schema": 1,
  "people":  { "ibn_amr": { "n": 509, "as": "عبد الله بن عمرو", "note": null, "check": false } },
              // n null: named in the isnād but no entry in al-Ikmāl; check true: link uncertain
  "hadeeth": { "h3111": ["amr_shuayb", "shuayb", "ibn_amr"] },   // isnād order, [] if no named narrator
  "ikmal":   { "509": { /* the full al-Ikmāl entry, as in app/data/ikmal.json */, "id": "509" } } }
```

The reader shows the chain under the matn; tapping a name opens the entry as the Al-Ikmāl app shows it.
The file is optional: without it the reader works as before.
