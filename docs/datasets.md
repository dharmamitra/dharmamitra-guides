## Datasets

Dharmamitra develops and hosts large-scale datasets that are essential for training our models and can be used by other researchers for philological studies, machine translation, and semantic analysis.

---

### MITRA-parallel

**[MITRA-parallel](https://github.com/dharmamitra/mitra-parallel)** is a large-scale, sentence-aligned parallel corpus for Sanskrit, Buddhist Chinese, and Tibetan. It contains **1.74 million parallel sentence pairs** and is designed to support research in machine translation and semantic retrieval.

-   **Publication (currently under preperation)**: *MITRA: A Large-Scale Parallel Corpus and Multilingual Pretrained Language Model for Machine Translation and Semantic Retrieval for Pāli, Sanskrit, Buddhist Chinese, and Tibetan*
-   **License**: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
-   **Repository**: [dharmamitra/mitra-parallel](https://github.com/dharmamitra/mitra-parallel)

---

### SansTib

**[SansTib](https://github.com/sebastian-nehrdich/sanstib)** is a Sanskrit-Classical Tibetan parallel corpus that was automatically aligned at the sentence level. The corpus contains approximately **317,000 sentence pairs** and has been a foundational resource for developing bilingual sentence embedding models.

-   **Publication**: *SansTib, a Sanskrit - Tibetan Parallel Corpus and Bilingual Sentence Embedding Model* ([LREC 2022](http://www.lrec-conf.org/proceedings/lrec2022/pdf/2022.lrec-1.724.pdf))
-   **License**: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
-   **Repository**: [sebastian-nehrdich/sanstib](https://github.com/sebastian-nehrdich/sanstib)

---

### DharmaNexus text corpora

The source text collections behind [DharmaNexus](dharmanexus.md) and [MITRA Search](./mitra_tools/search.md): segmented, catalogued texts with metadata and translations, released per language. These are the corpora over which intertextual matching and search run.

#### Sanskrit

[dharmamitra/dharmanexus-sanskrit](https://github.com/dharmamitra/dharmanexus-sanskrit) aggregates Sanskrit texts from GRETIL, the Digital Sanskrit Buddhist Canon, Muktabodha and the ilx_skt meta-repository, catalogued hierarchically (collection → category → author → title) with segments, translations, prosopographical data and metadata.

-   **Format**: JSON
-   **License**: individual source licenses are respected (e.g. ilx_skt TEI markup is CC BY 4.0)
-   **Repository**: [dharmamitra/dharmanexus-sanskrit](https://github.com/dharmamitra/dharmanexus-sanskrit)

#### Pāli

[dharmamitra/dharmanexus-pali](https://github.com/dharmamitra/dharmanexus-pali) contains segmented Pāli texts organised by category, derived from the Chaṭṭha Saṅgāyana edition of the Tipiṭaka (Vipassana Research Institute) and SuttaCentral's segmented Pāli, with metadata and translations.

-   **Format**: TSV
-   **License**: underlying texts are public domain; attribute the Vipassana Research Institute; non-commercial use
-   **Repository**: [dharmamitra/dharmanexus-pali](https://github.com/dharmamitra/dharmanexus-pali)

#### Classical Chinese

[dharmamitra/dharmanexus-chinese](https://github.com/dharmamitra/dharmanexus-chinese) provides roughly 6,900 Chinese Buddhist texts from the Taishō Tripiṭaka, the Manji Shinsan Zokuzōkyō and Kanripo, segmented at the juan level, with a master catalogue mapping Kanripo / CBETA identifiers and per-text metadata (including "Ask Bunkankun" AI summaries).

-   **Format**: JSON
-   **License**: texts per original source; the "Ask Bunkankun 聞分館君" summaries are CC BY-SA 4.0
-   **Repository**: [dharmamitra/dharmanexus-chinese](https://github.com/dharmamitra/dharmanexus-chinese)