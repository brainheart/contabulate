# Contabulate instance playbook

## Contents

- [Workspace and donor map](#workspace-and-donor-map)
- [Before editing](#before-editing)
- [Corpus and build contract](#corpus-and-build-contract)
- [Proper-name filtering contract](#proper-name-filtering-contract)
- [Instance metadata contract](#instance-metadata-contract)
- [Hub update](#hub-update)
- [Verification matrix](#verification-matrix)
- [Failure modes and time savers](#failure-modes-and-time-savers)
- [Maintaining this reference](#maintaining-this-reference)

## Workspace and donor map

Verified 2026-07-21 against `/Users/klaus/Projects/contabulate`.

The top-level `contabulate` repository is the landing-page hub. Its local `.git/info/exclude` ignores `/instances/`. Every directory under `instances/*-contabulate` has its own `.git`, branch, remote, history, and deployment. A clean hub status says nothing about instance changes.

Use repository-relative paths in implementation and reporting; do not bake this absolute path into product code.

Choose donors by behavior and corpus topology:

- `instances/austen-contabulate`: clean recent prose instance built from scratch; seven works, chapter/paragraph hierarchy, integrated metrics and metadata generation.
- `instances/tanakh-contabulate`: richest history of shared table advances; vocabulary views, drills, history sync, filters, metrics, commentary, Unicode normalization.
- `instances/kjv-contabulate` or `luther-contabulate`: Bible hierarchy plus readable commentary records.
- `/Users/klaus/Projects/gnt-contabulate` (verified 2026-09-15): Greek Bible donor with pinned SBLGNT sources, independent MorphGNT verification, explicit commentary versification, Unicode highlighting, phrase denominators that respect verse boundaries, and reload-safe column order. Created directly under Projects to follow the current parent AGENTS.md; it is not a nested hub instance.
- `/Users/klaus/Projects/quran-contabulate` (verified 2026-11-10): right-to-left Arabic donor built from the Septuagint shell. Verbatim-licensed source text, a vowel-mark-insensitive search form checked against the publisher's own unvocalized edition, highlighting that spans vocalized words, a display-only translation column, a pause-based replacement for the sentence metric, and a two-level corpus given a traditional middle level.
- `instances/shakespeare-contabulate`: character rows and character-detail behavior.
- `instances/melville-contabulate` or `hawthorne-contabulate`: large multi-work prose corpora.
- `instances/homer-contabulate` or `aeneid-contabulate`: poetry with book/line hierarchy.
- `instances/xenophon-contabulate` or `thucydides-contabulate`: Greek work/segment models.
- `instances/dante-contabulate`: canto/terzina hierarchy and DDP commentary counts.

Before copying, compare recent commits in the chosen donor and `tanakh-contabulate`. Shared improvements have historically been ported in batches, and corpus-specific follow-ups may land afterward.

## Before editing

Run read-only orientation in both repos:

```sh
git -C <instance> rev-parse --show-toplevel
git -C <instance> status --short
git -C <instance> branch --show-current
git -C <instance> remote -v
git -C <instance> log -10 --oneline
git -C <hub> status --short
```

Read the instance README, build script(s), `instance-meta.json`, `docs/instance.json`, `docs/CNAME`, Playwright config, and both Python and browser tests. Inventory source-text licenses before copying or downloading anything.

For a new repository, confirm naming, canonical subdomain, source repository URL, emoji, language label, creation date, corpus scope, and source license. Do not create DNS, repositories, pushes, or deployments without the relevant authorization.

## Corpus and build contract

Define these choices before adapting UI code:

- Corpus membership and order. Use a catalog file when there are multiple source texts.
- Hierarchy and labels: work/book/play, chapter/canto/act, paragraph/verse/line/segment.
- Stable identifiers. Keep canonical IDs human-readable where possible and separate them from sortable location keys when needed.
- Tokenization and normalization. Reuse the same tokenizer for indexes, counts, metrics, row search, and highlighting. Test NFC, diacritics, punctuation, apostrophes, hyphens, right-to-left text, and corpus markers.
- Segment boundaries. Prevent headings, Gutenberg boilerplate, footnotes, commentary markers, or parashah markers from silently becoming corpus tokens.
- Optional dimensions: character, genre, commentator, vocabulary n-grams.

Expected published shell:

```text
README.md
LICENSE
instance-meta.json
docs/
  CNAME
  index.html
  instance.json
  css/main.css
  js/
  data/
  lines/
tests/
playwright.config.js
package.json
```

Build layouts differ. Some instances use one root build script; ported instances use `scripts/build_data.py` followed by metric augmentation. Preserve the instance's documented command or replace it with one obvious top-level command.

Generate, do not curate, the large files under `docs/data` and `docs/lines`. Build ratio metrics from additive primitives so aggregation remains valid: for example sentence count, character count, rarity sum, hapax count, word count, and a clearly defined MATTR value. Keep denominator semantics explicit in column tooltips and tests.

Tests should pin corpus facts that catch parser drift rather than every generated byte:

- expected works and representative titles;
- exact or bounded segment and word totals;
- first and last canonical IDs and text presence;
- unique IDs/abbreviations and valid foreign keys;
- representative vocabulary and posting shape;
- alignment between `chunks` and `lines`;
- required metric fields and plausible aggregates;
- optional data present only when supported.

## Bible commentary and Greek source alignment

Verified 2026-09-15 in `gnt-contabulate`:

- Pin upstream edition commits and source hashes; do not silently mix publisher
  text with morphology releases. A secondary source is useful for detecting
  omissions, additions, and spelling differences, not automatically replacing
  the primary edition's readings.
- Compare commentary record IDs across every requested donor. KJV and Luther
  can contain different subsets of the same upstream database because their
  verse inventories differ. Union records before mapping, preserve per-file
  provenance, and test that every source record is either retained or audited.
- Separate canonical target verse IDs from the commentary source coordinates.
  Handle merged and split verses explicitly, deduplicate a comment within each
  target verse, retain source numbering in passage labels/links, and disclose
  passage-level overlap. Never attach comments on absent verses to a neighbor.
- Preserve editorial brackets while excluding apparatus pointers and their
  numeric suffixes from corpus tokens. Record whether bracketed passages are
  included in totals.
- Verify Python/browser token agreement across the entire corpus. Greek needs
  combining marks, NFC, elision handling, and Unicode-aware highlight boundaries;
  JavaScript `\b` is insufficient. Include punctuation-separated phrases in
  highlight tests and Greek question marks in sentence-count tests.
- Phrase indexes that stop at verse boundaries require denominators summed
  within verses, rather than the whole book's word count minus one or two.
- Test a reordered-column URL after a fresh load, and inspect a mobile screenshot:
  passing overflow assertions alone does not prove the toolbar controls fit.

## Vocalized scripts and verbatim-licensed text

Verified 2026-11-10 in `quran-contabulate`:

- When a license allows verbatim copies only, the displayed text is the source
  text, code point for code point. Do not NFC-normalize, trim, or re-order it.
  Put all normalization in the search form, and test that every displayed row
  equals the source record. Ship the publisher's notice next to the generated
  data when the license asks for it.
- A source may stack combining marks in a non-canonical order. Literals typed
  into tests then differ from the text byte for byte while looking identical.
  Compare such literals through NFC on both sides.
- If the publisher offers an unvocalized edition, use it as an independent
  check: the search form of every row should equal that edition's words.
- Highlight a mark-free term in marked text by letting a run of marks follow
  each letter, and require a non-letter, non-mark character between the words
  of a phrase. Free-standing signs between words must not break a phrase.
- Normalize regex sources and text-column filters the same way as terms, so a
  pattern pasted with marks, or typed without them, still matches.
- A display-only translation column makes a corpus readable to people who
  cannot read its script. Label it as a reading aid, keep it out of the indexes
  and counts, and say so in the page copy. The column filter still searches it.
- Text without sentence punctuation needs an honest replacement for sentence
  metrics. Define the unit, name the column after it, and state the rule in the
  tooltip and the sources page.
- A corpus with only two natural levels can use a traditional reading division
  as the middle level. Keep the four-part location so drills work unchanged,
  and mark the middle part visibly (for example `§34`) so the location is not
  misread as a citation.
- Word-level annotation (glosses, lemmas, roots) usually belongs to another
  edition of the text. Align it to the displayed words verse by verse, and
  test the exact number of words the alignment splits or joins; a silent
  one-word shift mislabels everything after it. Check the annotation's own
  word count first: one disputed word boundary can offset a whole file.
- Reading aids for people who cannot read the script (a lookup by English
  meaning, gloss columns) stay outside the indexes and counts, load
  optionally, and are tested with their data file missing. A lookup inserts
  ordinary terms or regexes, so links and counts keep working without it.
  Build inserted regexes from the instance's own vocabulary and test that
  each matches exactly the intended forms. Say when a spelling-based pattern
  also catches other words written the same way.
- Prefix CSV downloads with a byte-order mark when cells hold non-Latin text,
  and test for it before calling `trim()`, which removes it.

## English lookup for non-English instances

Verified 2026-11-10 in `quran-contabulate` (first) and `gnt-contabulate`.

Readers without the corpus language get a lookup box above the term field
(English word in, corpus words out, inserted as ordinary search terms) and
English gloss and dictionary-form columns in the word views. The page side is
shared; the data side is per instance.

- **Page.** `docs/js/glossary.js` is identical in every instance: copy it,
  never fork it. `scripts/port_lookup.py INSTANCE --donor DONOR --language
  Greek --lang grc` patches `docs/index.html` and `docs/css/main.css` and
  copies the module. Run it with `--check` first; it refuses a shell whose
  anchors differ. It also adds the long-header shortening (hover shows the
  whole term, a more/less toggle expands it).
- **Data.** The build writes `docs/data/glossary.json`:
  `meta {lang, dir}`; `forms {form: [count, [glosses], [lemma indexes]]}` with
  exactly the keys of `tokens.json`; `lemmas [{lemma, pos, root?, n, def?,
  en [example glosses], w [[english word, weight]], forms [[form, count]]}]`
  sorted by `n`. `w` drives the lookup's ranking; weight a lemma's first-sense
  words in full and later senses less.
- **Sources.** Prefer an analysis of the same edition (lemma per word) so the
  alignment is exact, plus a public-domain or share-alike lexicon for glosses.
  Read API and repository terms before using a source: an API that forbids
  redistributing its data cannot feed a public static site. Pin every file by
  commit and SHA-256, credit it on the sources page, and say what a gloss is
  (a dictionary gloss of the lemma, or a contextual gloss of the word).
- **Honesty.** The aids are display-only: never indexed, never counted, and
  the page must work with `glossary.json` missing (test this by blocking the
  request). A lookup inserts a regex built from the instance's own vocabulary;
  test that every lemma's pattern matches exactly its forms, and show how many
  other words written the same way a pattern also catches.
- **Dictionary-only languages.** Where no word-by-word analysis exists, use
  `kaikki_extract.py` on kaikki.org's Wiktionary dump and copy
  `wiktionary_glossary.py` in as `scripts/glossary.py` (set `LANGUAGE`,
  `EXTRACT_SHA256`). It files each spelling under its likeliest headword by
  expectation-maximization and reports shared spellings (`amb`). Language
  rules live in `normalize`/`candidates` (Latin j/i and ligatures, Italian
  elision, German pre-1996 ß spellings read as their reformed spelling, Greek
  grave-as-acute, enclitic accents, elision, article forms owned by ὁ). Greek
  merges parts of speech per headword; German keeps them apart (sein "to be"
  vs sein "his"). For Greek, `merge_morphgnt.py` fills Wiktionary's gaps from
  the Greek New Testament instance's analysis. Verified 2026-11-12 on Kafka,
  Septuagint, Xenophon, Thucydides; Vulgate, Aeneid, Dante, Luther carry
  earlier copies of the same scripts.
- **Deploys.** A Pages build can sit queued for days. Check
  `gh run list -R brainheart/<repo>`; cancel a stuck run and request a new
  build with `gh api -X POST repos/brainheart/<repo>/pages/builds`.
  After a successful deployment, CDN and browser caches can still retain
  old JS/CSS for hours. Version changed asset URLs in `docs/index.html` with
  a content hash (`?v=<sha256-prefix>`), and verify the URLs the live page
  actually references. Refresh those hashes whenever the assets change.
- **Tests.** Copy `tests/glossary.spec.js` from a ported instance and edit its
  `CFG` block. The pager is hidden when a result fits one page, so helpers
  must not assume the page-size control is visible.
- **Combined lookup choices (2026-12-17).** Every lookup instance uses the
  same checkbox selection and “Use selected” action. Combine the selected
  entries' unique written forms through `coverage` and `buildFormsRegex`,
  then insert one ordinary regex term. Shared spellings must count once.
  Keep single-word, single-form, and whole-root shortcuts. A draft selection
  survives closing the lookup, but clears when its query changes or a term
  is inserted. Keep the shared module, selection CSS, page hint, and
  `port_lookup.py` boilerplate in sync. Copy `tests/glossary-selection.spec.js`
  unchanged; verify exact union matching, one column, fresh-link counts,
  keyboard selection, query changes, and mobile layout.

## Proper-name filtering contract

Treat “Hide proper names” as a corpus-data capability, not a generic row-table
control. A corpus is supported only when the build can supply a reviewed or
source-annotated list. Speaker records and morphology tags are good sources;
capitalization alone is not, especially for German, and book-heading records
must not be mistaken for people.

Publish `docs/data/character_name_filter_config.json` from the build with:

- `enabled: true`, a short `source` description, and nonempty
  `global_additions` or `play_additions` when the corpus is supported;
- `enabled: false`, an explanatory note, and empty addition/removal collections
  when it is not.

Keep the generated file and its builder in the same change. Existing Tanakh
output predates the explicit flag, so the shared client accepts a missing flag
only as a compatibility case when real terms are present; new and rebuilt
instances must write the flag.

The UI contract is all-or-nothing:

- Supported word, bigram, and trigram views show the toggle. A one-text scope
  may also show the editable term list and per-row hide/unhide control.
- Unsupported vocabulary views show
  “Proper-name filtering isn’t available for this corpus yet.” They do not show
  the toggle, editor, per-row controls, dimmed name rows, or honor stale `xn=1`
  URL state and browser overrides.
- Non-vocabulary views show neither the control nor the unavailable note.
- Store user refinements under `contabulateNameFilterOverrides`; read the old
  `tanakhNameFilterOverrides` key as a migration fallback.
- Tokenize names with Unicode letters and combining marks so Hebrew, Greek,
  accented Latin, and other supported scripts behave consistently.

Port `docs/js/name-filter.js`, the index-page availability gates, the generated
config, the build writer, and tests together. For a supported corpus, test that
the toggle reduces the result set and that the unavailable note stays hidden.
For an unsupported corpus, test the note, absence of row controls and dimming,
and rejection of a stale deep link or local override.

## Instance metadata contract

`instance-meta.json` is the curated source. It should contain:

```json
{
  "id": "short-id",
  "emoji": "📚",
  "title": "Display title",
  "tagline": "Display title Tabular Explorer",
  "language": "Language",
  "created": "YYYY-MM-DD",
  "url": "https://short-id.contabulate.org/",
  "source": "https://github.com/brainheart/short-id-contabulate",
  "text_label": "works",
  "segment_label": "paragraphs",
  "sample_queries": []
}
```

The build merges curated fields with computed values into `docs/instance.json`:

```json
{
  "schema": 1,
  "id": "short-id",
  "created": "YYYY-MM-DD",
  "updated": "YYYY-MM-DD",
  "stats": {
    "texts": 0,
    "text_label": "works",
    "segments": 0,
    "segment_label": "paragraphs",
    "words": 0,
    "distinct_words": 0,
    "commentaries": 0,
    "comments": 0
  }
}
```

Also copy emoji, title, tagline, language, URL, source, and sample queries. Move `text_label` and `segment_label` inside `stats` in the generated payload. Publish zeroes for unsupported commentary fields; the hub expects numeric totals. Keep `created` immutable and let a successful build set `updated`. Compute stats from the same generated structures that power the UI.

Create each sample query in the running app after the data is final. Verify it loads without console errors, reproduces the intended question, uses the canonical host, and survives a copy/paste or reload. Prefer one memorable question over filler.

## Hub update

The hub has two deliberate updates for a new instance:

1. Append the canonical base URL, including trailing slash, to `docs/instances.json`.
2. Append a readable corpus/language/URL row to the instance table in `README.md`.

Do not hand-edit `docs/index.html` with corpus stats. It fetches `<base>/instance.json` with a timeout and renders unavailable instances without breaking the table. Before declaring the hub update done, validate JSON, inspect the hub diff, and—after the instance is live—confirm the endpoint is publicly fetchable and CORS/static hosting behavior is normal.

Keep the hub resilient to a transient CDN failure for `instances.json`. Fetch a
cache-busted same-origin URL first, then retry the canonical
`raw.githubusercontent.com` copy of the checked-in file before showing a
page-level error. Validate that either response is an array of URL strings.
Individual `/instance.json` failures should still degrade one row at a time.

## Verification matrix

Run in this order:

1. Build from the documented clean inputs.
2. Run Python build-output tests.
3. Run `python3 <skill>/scripts/audit_instance.py <instance>` before registration and add `--hub-root <hub> --require-hub` after registration.
4. Run Playwright tests using the configured local HTTP server.
5. Smoke-test default load, representative exact and regex searches, every supported granularity, a drill and Back, filter chips, sort, paging, full-result CSV, color-scale toggle, a copied deep link, and mobile overflow.
6. Compare generated diffs for surprising total or ID changes. Explain expected large data diffs.
7. Check `git status` independently in the instance and hub.

Do not use `npm test` blindly: some older `package.json` files still contain the default failing placeholder. Use `npx playwright test` unless the package explicitly defines a real test script.

## Failure modes and time savers

- Wrong repo: always use `git -C` or `cd` into the nested instance before status, diff, commit, or push.
- Stale donor: compare the donor's latest shared-feature commit with Tanakh and corpus-specific follow-ups.
- Branding-only fork: search for the donor's title, hostname, CNAME, source URL, IDs, labels, tokenizer assumptions, tooltip nouns, filenames, test counts, and README copy.
- Hand-edited metadata: fix the generator and rebuild; otherwise the next build erases the correction.
- Missing zero stats: emit `commentaries: 0` and `comments: 0` when absent.
- `created` drift: creation date is release history, not build time.
- Loading overlay hang: `.is-hidden` must win against overlay display rules, and the overlay must dismiss when required data settles, including failures.
- Scope loss: location/genre filters should follow appropriate granularity switches; word/bigram/trigram views share vocabulary scope.
- Partial proper-name port: do not expose per-row edits unless built-in name
  data is enabled; otherwise clicks appear to work but only dim a row.
- Misleading aggregation: derive ratios from summed numerators and denominators, not averages of averages.
- Incorrect CSV: export the filtered result set across every page, using visible columns in visible order.
- Giant diffs without explanation: inspect counts and IDs before accepting regenerated JSON.
- Incomplete hub work: `docs/instances.json` powers the page, while `README.md` remains the repository catalog; update both.
- Brittle hub bootstrap: a transient Pages/CDN 503 for `instances.json` must
  not blank the entire table; retain the checked-in raw-file fallback and test
  the primary-source failure path.

## Maintaining this reference

After substantial work, ask:

- Is there a better donor for a corpus shape?
- Did metadata, hub, build, or table contracts change?
- Did a bug reveal a reusable test or guardrail?
- Is any advice now false or duplicated?

Update the relevant section, adjust the verified date when the donor map changes, keep examples generic, and replace stale advice instead of appending diary entries.
