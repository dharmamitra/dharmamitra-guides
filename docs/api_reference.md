---
title: API Reference
description: Public HTTP API for Dharmamitra's NLP tools — grammatical analysis and tagging for Sanskrit, Tibetan and Classical Chinese, kundoku, translation, and parallel-passage search.
---

# API Reference

Dharmamitra's core language tools are available as a **public HTTP API**. The endpoints
on this page are **open** — no API key is required — so you can call them directly from a
script, a notebook, or the browser.

!!! note "Conventions"
    - **Base URL:** `https://dharmamitra.org`
    - All endpoints accept and return `application/json`.
    - **No authentication** is required for the endpoints documented here.
    - **CORS** is enabled (`Access-Control-Allow-Origin: *`), so they work from browser JavaScript.
    - Requests are **rate-limited per IP** — please batch where an endpoint accepts a list,
      and be considerate (several of these are backed by GPU models).

---

## Grammatical analysis & tagging

Word segmentation and part-of-speech tagging for the classical languages. Each tagger is a
dedicated model; the request shape is the same (`{"texts": [...]}`), the response shape
reflects each language's grammar.

### Sanskrit — `POST /api/tagging/`

Splits sandhi and segments a Sanskrit string into its underlying words.

```bash
curl -X POST https://dharmamitra.org/api/tagging/ \
  -H 'Content-Type: application/json' \
  -d '{"texts": ["buddho dharmaṃ deśayati"]}'
```
```json
{"results": ["buddhaḥ_dharmam_deśayati_"]}
```
Words are returned separated by `_` (sandhi resolved to the underlying forms).

### Tibetan — `POST /api/tagging-bo/`

Segments Tibetan into words and tags each with its part of speech. Accepts Unicode (or Wylie)
and returns both, plus a one-line bracketed annotation.

```bash
curl -X POST https://dharmamitra.org/api/tagging-bo/ \
  -H 'Content-Type: application/json' \
  -d '{"texts": ["བྱང་ཆུབ་སེམས་དཔའ་ཤེས་རབ་ཀྱི་ཕ་རོལ་ཏུ་ཕྱིན་པ་ལ་སྤྱོད་པ།"]}'
```
```json
[
  {
    "input": "བྱང་ཆུབ་སེམས་དཔའ་ཤེས་རབ་ཀྱི་ཕ་རོལ་ཏུ་ཕྱིན་པ་ལ་སྤྱོད་པ།",
    "wylie": "byang chub sems dpa' shes rab kyi pha rol tu phyin pa la spyod pa/",
    "annotation": "[byang_chub_sems_dpa'/N] [shes_rab_kyi_pha_rol_tu_phyin_pa/N] la/C [spyod_pa/V] |/p",
    "valid": true,
    "sentences": [
      {"words": [
        {"wylie": "byang chub sems dpa'", "unicode": "བྱང་ཆུབ་སེམས་དཔའ", "pos": "N", "pos_name": "noun"},
        {"wylie": "shes rab kyi pha rol tu phyin pa", "unicode": "ཤེས་རབ་ཀྱི་ཕ་རོལ་ཏུ་ཕྱིན་པ", "pos": "N", "pos_name": "noun"}
      ]}
    ]
  }
]
```

### Classical Chinese — `POST /api/tagging-zh/`

Punctuates, segments and POS-tags classical Chinese.

```bash
curl -X POST https://dharmamitra.org/api/tagging-zh/ \
  -H 'Content-Type: application/json' \
  -d '{"texts": ["爾時世尊告諸比丘"]}'
```
```json
[
  {
    "input": "爾時世尊告諸比丘",
    "sentences": [
      {"text": "爾時，世尊告諸比丘：「",
       "words": [
         {"surface": "爾", "pos": "R", "pos_name": "pronoun"},
         {"surface": "時", "pos": "N", "pos_name": "noun"},
         {"surface": "世尊", "pos": "N", "pos_name": "noun"},
         {"surface": "告", "pos": "V", "pos_name": "verb"},
         {"surface": "諸", "pos": "L", "pos_name": "particle"},
         {"surface": "比丘", "pos": "N", "pos_name": "noun"}
       ]}
    ]
  }
]
```

---

## Dictionary lookup — `GET /api-tagging/dictionary/search`

Looks a Sanskrit headword up across Dharmamitra's bundled lexica. Returns one entry per
matching dictionary; the `source` field names the lexicon and `entry_html` is the formatted
entry.

| query parameter | notes |
|---|---|
| `query` | **required** — the headword / lemma to look up |

```bash
curl 'https://dharmamitra.org/api-tagging/dictionary/search?query=dharma'
```
```json
{"results": [
  {
    "lemma": "dharma",
    "source": "Edgerton's Buddhist hybrid Sanskrit dictionary (1953)",
    "entry_html": "<hom>1</hom> …"
  }
]}
```

---

## Kundoku (kanbun-kundoku) — `POST /api-search/kundoku/v1/annotate`

Renders a classical-Chinese string as its Japanese *kundoku* reading — a reading method that
disambiguates classical-Chinese word order and construal.

```bash
curl -X POST https://dharmamitra.org/api-search/kundoku/v1/annotate \
  -H 'Content-Type: application/json' \
  -d '{"input": "天命之謂性"}'
```
```json
{"annotated_string": "天命は謂の性なり。"}
```
Input is limited to 100 Chinese characters per request.

---

## Translation — `POST /api-search/cat-translate/v1/translate`

Translates a source passage (Sanskrit, Tibetan, Classical Chinese, or Pāli) into the target
language. Provide exactly one of the `input_*` fields.

| field | values | default |
|---|---|---|
| `input_sanskrit` / `input_tibetan` / `input_chinese` / `input_pali` | source text | — |
| `target_language` | `english`, `chinese`, `japanese`, … | `english` |
| `style_instruction` | `balanced`, `literal`, … | `balanced` |
| `context` | optional surrounding text for disambiguation | — |

```bash
curl -X POST https://dharmamitra.org/api-search/cat-translate/v1/translate \
  -H 'Content-Type: application/json' \
  -d '{"input_sanskrit": "dharmo rakṣati rakṣitaḥ", "target_language": "english"}'
```
```json
{"translation": "*Dharma* protects those who protect it."}
```

---

## Parallel-passage search — `POST /api-search/primary/`

Searches the Dharmamitra corpus (Sanskrit, Pāli, Tibetan, Chinese) for passages matching a
query, semantically and/or lexically.

| field | notes |
|---|---|
| `search_input` | **required** — the query string |
| `filter_source_language` | `sa`, `pa`, `bo`, `zh`, or `auto` (default) |
| `search_type` | `semantic` (default) or `lexical` |
| `max_depth` | number of candidates to consider (default 200) |

```bash
curl -X POST https://dharmamitra.org/api-search/primary/ \
  -H 'Content-Type: application/json' \
  -d '{"search_input": "karuṇā", "filter_source_language": "sa", "max_depth": 5}'
```
```json
{"results": [{"id": "SA_XX_...:225", "query": "karuṇā", "...": "..."}]}
```

---

## DharmaNexus — intertextuality

Where search finds passages by *meaning*, **DharmaNexus** tells you, once you already *have* a
passage or a whole text, exactly what else in the canon it overlaps with — segment by segment,
across Sanskrit, Pāli, Tibetan and Chinese. Base path: `https://dharmamitra.org/api-db`.

### Corpus map — `GET /api-db/menudata/`

The `collection → category → file` tree for one language. Use the `filename` values from here as
inputs to the two endpoints below.

| query parameter | values |
|---|---|
| `language` | `sa`, `pa`, `bo`, `zh` |

```bash
curl 'https://dharmamitra.org/api-db/menudata/?language=sa'
```
```json
{"menudata": [
  {"collection": "Buddhist_Scriptures", "collectiondisplayname": "Buddhist Scriptures",
   "categories": [{"files": [{"filename": "SA_K01_bsu046_u", "displayName": "…"}]}]}
]}
```

### Parallels for segments — `POST /api-db/matches/`

Every stored parallel (aligned overlap) for one or more segment IDs.

```bash
curl -X POST https://dharmamitra.org/api-db/matches/ \
  -H 'Content-Type: application/json' \
  -d '{"segment_nrs": ["SA_K02_sspp2_3u:7287", "SA_K02_sspp2_3u:7288"]}'
```
```json
{"matches": [
  {
    "id": "SA_K02_sspp2_3u_7286_SA_K02_sspp2_4u_9890",
    "root_segnr": ["SA_K02_sspp2_3u:7286", "SA_K02_sspp2_3u:7287"],
    "par_segnr": ["SA_K02_sspp2_4u:9890"],
    "root_text": "…", "par_text": "…"
  }
]}
```

### A text's intertextual table — `POST /api-db/table-view/table/`

Every overlap between one text and the rest of the corpus. Filters are applied **server-side**.

```bash
curl -X POST https://dharmamitra.org/api-db/table-view/table/ \
  -H 'Content-Type: application/json' \
  -d '{
    "filename": "SA_T07_vakobhau",
    "filters": {"par_length": 30, "score": 0, "languages": ["all"],
                "include_files": [], "exclude_files": [],
                "include_categories": [], "exclude_categories": [],
                "include_collections": [], "exclude_collections": []},
    "page": 0, "sort_method": "position", "folio": ""
  }'
```
```json
[
  {"par_segnr_range": "SA_T07_vakobhk:1140–1141",
   "par_full_names": {"display_name": "Vasubandhu: Abhidharmakośakārikā", "text_name": "SA_T07_vakobhk"}}
]
```

!!! tip "Filters & pagination"
    Prefer the server-side filters — `include_*`/`exclude_*` (JSON arrays of exact
    filenames / categories / collections), `score` (0–100 min) and `par_length` (min length) —
    over fetching everything. Results are **100 rows per page** (`page` is 0-indexed); page
    through to completion for a whole-corpus survey. A wrong filter value is exact-match, so it
    silently yields 0 rows — confirm IDs against `menudata` first.

!!! info "Tooling"
    A ready-made **Claude Code agent** that drives these endpoints (search, translation, OCR and
    the DharmaNexus calls above) lives at
    [github.com/dharmamitra/dharmamitra-claude-code-agent](https://github.com/dharmamitra/dharmamitra-claude-code-agent).

---

## Relations graph — authors, works & commentaries

Dharmamitra's knowledge graph of who-wrote-what and what-comments-on-what across the canon:
authors, works and their versions in each language, commentaries, related works, traditions,
schools, collections and dates. Base path: `https://dharmamitra.org/api/relations`.

### Resolve a query to scope — `POST /api/relations/resolve`

Turns a free-text reference ("Vasubandhu's Abhidharmakośa in Tibetan", "Nyingma literature",
"Taishō 1560") into the works / persons / traditions / schools / collections / periods it
recognises, the DharmaNexus files they cover, and the leftover search terms. (This is what the
Dharmamitra Explore planner uses internally.)

```bash
curl -X POST https://dharmamitra.org/api/relations/resolve \
  -H 'Content-Type: application/json' \
  -d '{"query": "Vasubandhu Abhidharmakośa in Tibetan"}'
```
```json
{"matches": [{"type": "person", "label": "Vasubandhu"},
             {"type": "work", "label": "Abhidharmakośakārikā"}],
 "languages": ["bo"], "n_files": 3, "files": ["BO_T07_D4089", "…"], "terms": ""}
```

### Search works & persons by name — `GET /api/relations/search?q=`

```bash
curl 'https://dharmamitra.org/api/relations/search?q=Dignāga&limit=5'
```
Returns `{"works": [...], "persons": [...]}` of records whose names/aliases match.

### A work's full record — `GET /api/relations/work/{id}`

Authors & translators, versions per language, **commentaries**, related works and dates.

```bash
curl https://dharmamitra.org/api/relations/work/toh:D4089
```
```json
{"label": "Abhidharmakośakārikā",
 "langs": {"sa": ["SA_T07_vakobhk"], "bo": ["BO_T07_D4089"], "zh": ["ZH_T29_1560"], "en": ["…"]},
 "people": [{"name": "Vasubandhu", "role": "author"}, {"name": "玄奘", "role": "translator"}],
 "commentaries": ["toh:D4090", "toh:D4092", "…"],
 "date": {"not_before": 329, "not_after": 447}}
```

### A person and their works — `GET /api/relations/person/{id}`

Returns `{"id", "label", "works": [...]}`.

### Browse scopes — `GET /api/relations/scopes` and `GET /api/relations/scope/{id}/files`

List the traditions / schools / genres / collections the graph knows (≈140), and the files in
any one of them.

```bash
curl https://dharmamitra.org/api/relations/scopes
curl 'https://dharmamitra.org/api/relations/scope/school:dzogchen/files'
```

---

!!! info "More tools"
    Dharmamitra also offers the **Explore** research assistant, streaming **chat translation**
    with grammatical explanation, and **OCR** (Sanskrit, Tibetan, Chinese scripts). Some of
    these require coordination for access — get in touch via the project's contact channels.
