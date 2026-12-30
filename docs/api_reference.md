---
title: API Reference
description: Public HTTP API for Dharmamitra's tools — translation, lexical/semantic/regex search, grammatical tagging for Sanskrit, Tibetan and Classical Chinese, dictionary lookup, kundoku, the relations graph and the DharmaNexus intertextuality database.
---

# API Reference

Dharmamitra's core language tools are available as a **public HTTP API**. The endpoints on
this page are **open** — no API key is required — so you can call them directly from a script,
a notebook, or the browser.

Several of these tools (translation, grammatical tagging, OCR) are also released as
**open-weight models** — see the per-tool "run it locally" notes. On any machine with an Apple
**M1 (or newer)** or a **GPU**, running the model locally is faster than this hosted API, so
prefer local inference for batch or latency-sensitive work.

!!! note "Conventions"
    - **Base URL:** `https://dharmamitra.org`
    - All endpoints accept and return `application/json`.
    - **No authentication** is required for the endpoints documented here.
    - **CORS** is enabled (`Access-Control-Allow-Origin: *`), so they work from browser JavaScript.
    - Requests are **rate-limited per IP** — please batch where an endpoint accepts a list,
      and be considerate (several are backed by GPU models).

---

## Translation — `POST /api-search/cat-translate/v1/translate`

Translates a source passage (Sanskrit, Tibetan, Classical Chinese, or Pāli) into the target
language. Provide exactly one of the `input_*` fields.

| field | values | default |
|---|---|---|
| `input_sanskrit` / `input_tibetan` / `input_chinese` / `input_pali` | source text (provide one) | — |
| `target_language` | `english`, `chinese`, `japanese`, … | `english` |
| `style_instruction` | `balanced`, `literal`, … | `balanced` |
| `context` | surrounding text for disambiguation | — |
| `focus` | which part of the input to emphasise | `equal` |
| `highlight_term` | a term to centre the translation/analysis on | — |

```bash
curl -X POST https://dharmamitra.org/api-search/cat-translate/v1/translate \
  -H 'Content-Type: application/json' \
  -d '{"input_sanskrit": "dharmo rakṣati rakṣitaḥ", "target_language": "english"}'
```
```json
{"translation": "*Dharma* protects those who protect it."}
```

!!! tip "Open weights — run it locally"
    The translation model is
    [`buddhist-nlp/mitra-qwen35-translate`](https://huggingface.co/buddhist-nlp/mitra-qwen35-translate).
    For batch or latency-sensitive work, run it yourself: on any machine with an Apple **M1 (or
    newer)** or a **GPU**, local inference is faster than this hosted API.

---

## Search — `POST /api-search/primary/`

Dharmamitra's main search engine over the corpus (Sanskrit, Pāli, Tibetan, Chinese): one
endpoint covering **semantic**, **lexical/keyword**, **literal/phrase** and **regular-expression**
search, with rich scoping and cross-language parallels. Input may be IAST, Wylie, Devanagari or
native Unicode — auto-detected, or forced with `input_encoding`.

**Query mode**

| field | values | notes |
|---|---|---|
| `search_input` | string | **required.** The query — or a regular expression when `regex: true`. |
| `search_type` | `semantic` (default) · `regular` · `semantic_only` | `semantic` = meaning-based (embeddings); `regular` = lexical/keyword. |
| `regex` | bool, default `false` | treat `search_input` as a regular expression (use with `search_type: "regular"`). |
| `literal` · `literal_min_coverage` | bool · 0–1 (default 0.6) | require (near-)literal phrase matches at ≥ this token coverage. |
| `semantic_type` | `both` (default) · `paragraph` | granularity of semantic matching. |
| `input_encoding` | `auto` (default) · `iast` · `wylie` · `dev` · `tibetan` · `hk` | transliteration of the input. |

**Scope & filters**

| field | notes |
|---|---|
| `filter_source_language` | `sa` · `pa` · `bo` · `zh` · `all` · `auto` (default) — language of passages to search. |
| `filter_target_language` | `sa` · `pa` · `bo` · `zh` · `all` (default) — language of parallels/translations to return. |
| `source_filters.include_files` | restrict to specific text files, e.g. `["SA_T07_vakobhk"]`. |
| `source_filters.include_categories` | restrict to categories / sections. |
| `source_filters.include_collections` | restrict to collections / canons, e.g. `["Kangyur"]`. |
| `source_filters.segmentnr` | fetch one **specific segment** directly, e.g. `"SA_T07_vakobhk:0"`. |
| `source_filters.time_filter` | `{"not_before": <year>, "not_after": <year>, "include_undated": bool}` — restrict by composition date. |

**Output & ranking**

| field | notes |
|---|---|
| `expand_parallels` | bool — also return each hit's cross-language parallels. |
| `do_ranking` | bool, default `true` — relevance re-ranking of results. |
| `lexical_normalization` | normalization level applied for fuzzy lexical matching. |
| `max_depth` · `max_results` | candidates considered (default 200) · results returned. |
| `include_external_links` | bool — attach external catalogue links (BDRC, 84000, …). |

**Semantic** (meaning-based) search:
```bash
curl -X POST https://dharmamitra.org/api-search/primary/ \
  -H 'Content-Type: application/json' \
  -d '{"search_input": "compassion for all beings", "search_type": "semantic", "filter_source_language": "sa"}'
```

**Regular-expression** search, scoped to specific texts:
```bash
curl -X POST https://dharmamitra.org/api-search/primary/ \
  -H 'Content-Type: application/json' \
  -d '{"search_input": "bodhicitt.", "search_type": "regular", "regex": true,
       "filter_source_language": "sa",
       "source_filters": {"include_files": ["SA_T06_asmahsuu"]}}'
```
```json
{"results": [{"id": "SA_T06_asmahsuu:3979", "lang": "sa", "segmentnr": "SA_T06_asmahsuu:3979", "...": "..."}]}
```

---

## Embeddings — `POST /api-aligner/embed-sentences/`

A good general-purpose sentence-embedding model for **semantic similarity search**, both
**monolingual and multilingual**, across all four languages (Sanskrit, Pāli, Tibetan, Classical
Chinese) as well as English. Encode a batch of sentences into dense vectors and compare them by
cosine similarity — for your own search index, clustering, deduplication, or bitext alignment.
Vectors are L2-normalised (so a dot product *is* the cosine similarity); the hosted model returns
**4096-dimensional** embeddings.

| field | values | notes |
|---|---|---|
| `sentences` | array of `{text, language}` | **required.** `language` ∈ `sa` · `pa` · `bo` · `zh` · `en` · `hi`. **Public cap: 10 sentences per request.** |
| `is_query` | bool | **required.** `true` for a search query (uses the asymmetric query-side prompt), `false` for passages you intend to index. |
| `model` | query parameter, default `qwen35mitra` | the embedding model (the default returns 4096-d vectors). |

```bash
curl -X POST https://dharmamitra.org/api-aligner/embed-sentences/ \
  -H 'Content-Type: application/json' \
  -d '{"sentences": [{"text": "dharmo rakṣati rakṣitaḥ", "language": "sa"},
                     {"text": "The dharma protects those who protect it", "language": "en"}],
       "is_query": false}'
```
```json
{"embeddings": [[0.013, -0.027, "…"], [0.009, -0.031, "…"]]}
```

!!! note "Public limits"
    Public use is rate-limited to **20 requests/minute per IP** and **10 sentences per request**.
    For larger batches, run the open-weight model locally (below).

!!! tip "Open weights — run it locally"
    The hosted API serves the **9B** model; smaller and task-specific variants are also published:

    - [`buddhist-nlp/mitra-qwen35-embedder`](https://huggingface.co/buddhist-nlp/mitra-qwen35-embedder) — **9B**, the model behind this endpoint (4096-d).
    - [`buddhist-nlp/mitra-qwen35-2b-embedder`](https://huggingface.co/buddhist-nlp/mitra-qwen35-2b-embedder) — a smaller **2B** version.
    - [`buddhist-nlp/mitra-qwen35-2b-embedder-sentence-alignment`](https://huggingface.co/buddhist-nlp/mitra-qwen35-2b-embedder-sentence-alignment) — **2B**, specifically optimised for bitext alignment.

    On any machine with an Apple **M1 (or newer)** or a **GPU**, local inference is faster than this
    hosted API — and free of the public batch/rate caps.

---

## OCR — `POST /api-search/ocr/` (async)

High-quality OCR for Tibetan (dbu-can and dbu-med, pecha and modern print) and for Sanskrit /
Indic-script material. You upload one file and then poll for the result — the job runs
server-side (a page takes a few seconds; a long PDF, several minutes).

**1. Submit** a multipart upload of one PDF / JPEG / PNG / WebP. Options are query parameters:

| query parameter | values | default |
|---|---|---|
| `model` | `auto` · `bdrc-mitra` (Tibetan) · `surya-mitra` (Sanskrit / Indic) | `auto` — detects the script per page and picks |
| `transliterate_tibetan_to_wylie` | `true` / `false` — return Tibetan as Wylie | `false` |
| `transliterate_devanagari_to_iast` | `true` / `false` — return Devanāgarī as IAST | `false` |
| `instruction` | free-form note to the OCR (≤ 1000 chars) | — |

```bash
curl -X POST 'https://dharmamitra.org/api-search/ocr/?model=auto' \
  -F 'file=@scan.pdf;type=application/pdf'
```
```json
{"job_id": "c31ef403566643cb8cc009c52f6bb9d9"}
```

**2. Poll** `GET /api-search/ocr/status/{job_id}` until `status` is `done` (or `failed`):

```bash
curl https://dharmamitra.org/api-search/ocr/status/c31ef403566643cb8cc009c52f6bb9d9
```
```json
{"status": "processing", "pages_processed": 3, "total_pages": 12}
```

When `status` is `done` the recognised text is in `result.extracted_text` (or fetch it from
`GET /api-search/ocr/result/{job_id}`). Cancel a running job with
`POST /api-search/ocr/cancel/{job_id}`.

!!! note "Limits"
    One file per request (PDF, JPEG, PNG or WebP), up to ~200 pages (Tibetan) — split longer
    PDFs and run the parts in sequence. At most **two jobs at a time per IP**, so don't launch
    runs in parallel.

!!! tip "Open weights — run it locally"
    Both OCR engines are openly released:
    **Tibetan** → [`BDRC/tibetan-ocr`](https://huggingface.co/BDRC/tibetan-ocr);
    **Sanskrit / Indic** → [`buddhist-nlp/mitra-sanskrit-ocr`](https://huggingface.co/buddhist-nlp/mitra-sanskrit-ocr)
    (quantised for local use: [`buddhist-nlp/mitra-sanskrit-ocr-gguf`](https://huggingface.co/buddhist-nlp/mitra-sanskrit-ocr-gguf);
    training/HTR code: [`github.com/dharmamitra/mitra-sanskrit-ocr-htr`](https://github.com/dharmamitra/mitra-sanskrit-ocr-htr)).
    On any machine with an Apple **M1 (or newer)** or a **GPU**, local OCR is faster than this
    hosted API — prefer it for bulk digitisation.

---

## Grammatical analysis & tagging

Word segmentation and part-of-speech tagging for the classical languages. Each tagger is a
dedicated model; the request shape is the same (`{"texts": [...]}`), the response reflects
each language's grammar.

!!! tip "Open weights — run it locally"
    The tagging models are openly released:
    **Sanskrit** → [`github.com/dharmamitra/byt5-sanskrit-analyzers`](https://github.com/dharmamitra/byt5-sanskrit-analyzers);
    **Tibetan** → [`buddhist-nlp/mmbert-tibetan-wylie-tagger`](https://huggingface.co/buddhist-nlp/mmbert-tibetan-wylie-tagger);
    **Classical Chinese** → [`buddhist-nlp/roberta-classical-chinese-buddhist-tagger`](https://huggingface.co/buddhist-nlp/roberta-classical-chinese-buddhist-tagger).
    On any machine with an Apple **M1 (or newer)** or a **GPU**, running them locally is faster
    than this hosted API.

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

### Tibetan — `POST /api/tagging-bo/`

Segments Tibetan into words and tags each with its part of speech, returning both Unicode and
Wylie plus a bracketed annotation. Input is Unicode by default; add `"input_encoding": "wylie"`
to the body to pass Wylie.

```bash
curl -X POST https://dharmamitra.org/api/tagging-bo/ \
  -H 'Content-Type: application/json' \
  -d '{"texts": ["བྱང་ཆུབ་སེམས་དཔའ་ཤེས་རབ་ཀྱི་ཕ་རོལ་ཏུ་ཕྱིན་པ་ལ་སྤྱོད་པ།"]}'
```
```json
[
  {
    "input": "བྱང་ཆུབ་སེམས་དཔའ་…",
    "wylie": "byang chub sems dpa' shes rab kyi pha rol tu phyin pa la spyod pa/",
    "valid": true,
    "sentences": [{"words": [
      {"wylie": "byang chub sems dpa'", "unicode": "བྱང་ཆུབ་སེམས་དཔའ", "pos": "N", "pos_name": "noun"}
    ]}]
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
  {"input": "爾時世尊告諸比丘",
   "sentences": [{"text": "爾時，世尊告諸比丘：「",
     "words": [
       {"surface": "世尊", "pos": "N", "pos_name": "noun"},
       {"surface": "告", "pos": "V", "pos_name": "verb"},
       {"surface": "比丘", "pos": "N", "pos_name": "noun"}
     ]}]}
]
```

---

## Dictionary lookup — `GET /api-tagging/dictionary/search`

Looks a Sanskrit headword up across the bundled lexica. Returns one entry per matching
dictionary; `source` names the lexicon and `entry_html` is the formatted entry.

| query parameter | notes |
|---|---|
| `query` | **required** — the headword / lemma to look up |
| `min_similarity` | 0–1 fuzzy-match threshold (lower = looser matching) |
| `max_results` | cap on the number of entries returned |

```bash
curl 'https://dharmamitra.org/api-tagging/dictionary/search?query=dharma&max_results=20'
```
```json
{"results": [{"lemma": "dharma", "source": "Edgerton's Buddhist hybrid Sanskrit dictionary (1953)", "entry_html": "<hom>1</hom> …"}]}
```

---

## Kundoku (kanbun-kundoku) — `POST /api-search/kundoku/v1/annotate`

Renders a classical-Chinese string as its Japanese *kundoku* reading, disambiguating
classical-Chinese word order and construal.

```bash
curl -X POST https://dharmamitra.org/api-search/kundoku/v1/annotate \
  -H 'Content-Type: application/json' \
  -d '{"input": "天命之謂性"}'
```
```json
{"annotated_string": "天命は謂の性なり。"}
```
Input is limited to 100 Chinese characters per request.

!!! tip "Open weights — run it locally"
    The kundoku model is
    [`buddhist-nlp/kanbun-kundoku-qwen35-0.8b`](https://huggingface.co/buddhist-nlp/kanbun-kundoku-qwen35-0.8b)
    — a compact 0.8B model. On any machine with an Apple **M1 (or newer)** or a **GPU**, local
    inference is faster than this hosted API.

---

## Relations graph — authors, works & commentaries

A knowledge graph of who-wrote-what and what-comments-on-what across the canon: authors,
works and their versions in each language, commentaries, related works, traditions, schools,
collections and dates. Base path: `https://dharmamitra.org/api/relations`.

### Resolve a reference — `POST /api/relations/resolve`

Turns a free-text reference ("Vasubandhu's Abhidharmakośa in Tibetan", "Nyingma literature",
"Taishō 1560") into the works / persons / traditions / schools / collections / periods it
recognises, the files they cover, and the leftover search terms.

```bash
curl -X POST https://dharmamitra.org/api/relations/resolve \
  -H 'Content-Type: application/json' \
  -d '{"query": "Vasubandhu Abhidharmakośa in Tibetan"}'
```
```json
{"matches": [{"type": "person", "label": "Vasubandhu"}, {"type": "work", "label": "Abhidharmakośakārikā"}],
 "languages": ["bo"], "n_files": 3, "files": ["BO_T07_D4089", "…"], "terms": ""}
```

### Search works & persons — `GET /api/relations/search?q=`

Returns `{"works": [...], "persons": [...]}` of records whose names/aliases match.

### A work's full record — `GET /api/relations/work/{id}`

Authors & translators, versions per language, **commentaries**, related works and dates.

```bash
curl https://dharmamitra.org/api/relations/work/toh:D4089
```
```json
{"label": "Abhidharmakośakārikā",
 "langs": {"sa": ["SA_T07_vakobhk"], "bo": ["BO_T07_D4089"], "zh": ["ZH_T29_1560"]},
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

## DharmaNexus — intertextuality

Once you have a passage or a whole text, DharmaNexus tells you exactly what else in the canon
it overlaps with — segment by segment, across Sanskrit, Pāli, Tibetan and Chinese. Base path:
`https://dharmamitra.org/api-db`.

### Corpus map — `GET /api-db/menudata/`

The `collection → category → file` tree for one language (`sa`, `pa`, `bo`, `zh`). Use the
`filename` values from here as inputs to the two endpoints below.

```bash
curl 'https://dharmamitra.org/api-db/menudata/?language=sa'
```

### Parallels for segments — `POST /api-db/matches/`

Every stored parallel (aligned overlap) for one or more segment IDs.

| field | notes |
|---|---|
| `segment_nrs` | **required** — array of segment IDs |
| `cross_language_only` | bool — return only parallels in a *different* language from the query segment |
| `target_languages` | array — restrict parallels to these languages (e.g. `["bo","zh"]`) |

```bash
curl -X POST https://dharmamitra.org/api-db/matches/ \
  -H 'Content-Type: application/json' \
  -d '{"segment_nrs": ["SA_K02_sspp2_3u:7287", "SA_K02_sspp2_3u:7288"],
       "cross_language_only": true, "target_languages": ["bo", "zh"]}'
```

### A text's intertextual table — `POST /api-db/table-view/table/`

Every overlap between one text and the rest of the corpus, with server-side filters.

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

!!! tip "Filters & pagination"
    Prefer the server-side filters — `include_*`/`exclude_*` (JSON arrays of exact
    filenames / categories / collections), `score` (0–100 min) and `par_length` (min length) —
    over fetching everything. Results are **100 rows per page** (`page` is 0-indexed); page
    through to completion for a whole-corpus survey (or pass `"skip_pagination": true` to get
    every row in one response). Filter values are exact-match, so a wrong id silently yields 0
    rows — confirm it against `menudata` first.

---

!!! info "Tooling"
    A ready-made **Claude Code agent** that drives these endpoints lives at
    [github.com/dharmamitra/dharmamitra-claude-code-agent](https://github.com/dharmamitra/dharmamitra-claude-code-agent).

!!! info "More tools"
    Dharmamitra also offers the **Explore** research assistant and streaming **chat
    translation** with grammatical explanation. Some of these require coordination for access —
    get in touch via the project's contact channels.
