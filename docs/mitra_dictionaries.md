## MITRA Dictionaries

MITRA's dictionaries are built automatically from parallel corpora: every term is backed by how it is actually rendered across Sanskrit, Pāli, Tibetan, Classical Chinese and English, with grammatical information and cited example passages traced to their source texts. They come in two forms:

- Ready-to-use StarDict / macOS dictionaries, for lookup in GoldenDict, SDCV and Dictionary.app.
- The raw multilingual lexicon data (ndjson), for programmatic use.

Both are released openly on GitHub. The lexicon is also browsable online at [lexicon.dharmamitra.org](https://lexicon.dharmamitra.org/).

### StarDict & macOS dictionaries

Repository: [dharmamitra/dharmamitra-stardict-dictionaries](https://github.com/dharmamitra/dharmamitra-stardict-dictionaries) — the full set of dictionaries, including the monolingual lexica with their rich entry summaries.

The *MITRA Lexica* are single-language dictionaries, each with verb paradigms, cross-references, part-of-speech profiles, grammatical analyses, renderings in the other languages, and cited attestations:

| Monolingual lexicon | Headwords |
|---|---|
| Sanskrit | 331,785 |
| Tibetan | 237,545 |
| Classical Chinese | 171,446 |
| Pāli | 65,308 |

Alongside them are directional term-to-term dictionaries between language pairs:

- Sanskrit ↔ Tibetan
- Sanskrit ↔ Classical Chinese
- Classical Chinese ↔ Tibetan

Format: StarDict (GoldenDict, SDCV) and native macOS `.dictionary` bundles.
Size: monolingual lexica 36–384 MB, pairwise dictionaries 40–254 MB (compressed).
License: CC BY-NC-SA 4.0.
Download: from the [GitHub repository](https://github.com/dharmamitra/dharmamitra-stardict-dictionaries), or directly under `https://dharmamitra.org/pub/dictionaries/` (e.g. [mitra-dictionary-skt-tib.zip](https://dharmamitra.org/pub/dictionaries/mitra-dictionary-skt-tib.zip), [mitra-dictionary-tib-skt.zip](https://dharmamitra.org/pub/dictionaries/mitra-dictionary-tib-skt.zip)).

![Dharmamitra Sanskrit-Tibetan translation example](assets/screenshot-mitra-skt-tib.png)

#### Usage

1. Download the dictionaries you want from the GitHub repository (or the links above).
2. Unzip them into a folder.
3. For GoldenDict or SDCV, add that folder to the viewer. On macOS, move the `.dictionary` bundle into `~/Library/Dictionaries/`.
4. Start looking up terms.

### Lexicon data

Repository: [dharmamitra/dharmamitra-lexicon](https://github.com/dharmamitra/dharmamitra-lexicon) — the multilingual dictionary data itself, which powers [lexicon.dharmamitra.org](https://lexicon.dharmamitra.org/).

A lexicon of attested translations from Sanskrit, with every sense traced back to the specific sentence pairs it was extracted from. Coverage:

- Sanskrit ↔ English
- Sanskrit ↔ Tibetan
- Sanskrit ↔ Classical Chinese
- Classical Chinese ↔ Tibetan

Scale: over 2.1 million headwords, 2.3 million senses and 10.4 million attestations.

Format: line-delimited JSON (ndjson), zstd-compressed. Three files per language pair:

- lexicon — headwords with senses ranked by frequency;
- span — aligned word / compound spans;
- alignment — the underlying sentence-pair alignments, with quality signals.

Each entry carries its headword, ranked senses, and attestations (source sentence, translation, sentence IDs and character offsets). For example:

```json
{"sa": "kṛpā", "senses": [{"en": "mercy", "count": 151, "ex": ["…"]}]}
```

License: Sanskrit–English is CC BY-NC-ND 4.0 (complete) or CC BY-SA 4.0 (filtered); the other pairs are CC BY-SA 4.0; code is MIT. Download from the repository's GitHub releases.

### Limitations

- The entries are generated automatically from parallel-corpus alignments; they are not manually curated and are not claimed to be exhaustive.
- Word and phrase boundary detection is not always reliable.
- Use with appropriate caution, especially for the automatically generated phrase entries.
