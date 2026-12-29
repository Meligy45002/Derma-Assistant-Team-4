# Derma Assistant — Team 4

**Team 4's skin-disease AI project: the original data-engineering notebook plus the full Derma Assistant application — a bilingual (English / Arabic) multi-agent triage & referral prototype for 16 skin conditions.**

[Project page](https://meligy45002.github.io/Derma-Assistant-Team-4/) · [Main repository](https://github.com/Meligy45002/Derma_Assistant) · [Application project page](https://meligy45002.github.io/Derma_Assistant/) · [Notebook](derma-assistant.ipynb)

> **Not medical advice.** Derma Assistant is a research prototype for triage guidance only. It does not diagnose, and its outputs must be reviewed by dermatologists before any real-world use.

## What is in this repository

| Part | What it is |
| --- | --- |
| `derma-assistant.ipynb` | The team's original Kaggle notebook (preserved unchanged) that builds the skin-image dataset: inspects CSVs, merges three public datasets, maps labels to diseases, cleans and resizes images and creates grouped train/val splits. |
| `api/`, `eczema_rag/`, `skin_api/`, `config/`, `web/`, `tests/` | The full application source — API, retrieval and safety pipeline, optional vision adapter, web UI and tests. |
| `docs/`, `Presentation and Documentation/`, `Presentation` PDFs | Plans, evaluation protocol and the graduation presentation. |

## The data-engineering notebook

`derma-assistant.ipynb` prepares the **skin-image dataset** from three public Kaggle sources:

1. **Inventory** — finds every CSV under `/kaggle/input` and prints its columns.
2. **Inspect** — reads HAM10000 metadata, a patient clinical-images metadata file and SkinDisNet metadata; prints row counts and per-disease counts.
3. **Merge & relabel** — walks each dataset's image folders, matches files to metadata rows and maps heterogeneous labels (`nv`, `mel`, `bcc`, `akiec`, `bkl`, `vasc`, `df`, `ACK`, `SEK`, `SCC`, …) onto a shared disease vocabulary, keeping a group ID per lesion / patient.
4. **Clean** — resizes images to 224 px (aspect-preserving padding), rejects images that are too small (< 100 px), blurry (Laplacian variance < 15), too dark / bright or low-contrast, and flags near-duplicates with a 64-bit dHash (Hamming distance ≤ 4).
5. **Split** — creates train/validation splits with `StratifiedGroupKFold`, grouped by lesion / patient so the same lesion cannot appear in both splits.

The notebook reads from Kaggle input paths (`/kaggle/input/...`) and expects the HAM10000, patient clinical-images and SkinDisNet datasets to be attached to a Kaggle session. Nothing from those datasets is committed here.

## The application

The full bilingual triage pipeline lives in this repository and is documented in detail in the [main repository README](https://github.com/Meligy45002/Derma_Assistant) —

- **Scope** — 16 skin conditions in a config-driven registry.
- **Core flow** — optional photo + symptoms + location → urgency → top-3 possible conditions → cited guideline evidence → doctor / hospital finder → Safety Reviewer → printable Care Summary (EN / AR).
- **Guardrails** — deterministic red-flag rules, fail-closed scope check, claim grounding with quotes and chunk IDs, no invented drugs or doses.
- **Run it** — `pip install -r requirements.txt`, create `.env` from `.env.example`, then `uvicorn api.main:app --reload` (see the main README for details).

## Team & attribution

Derma Assistant is the graduation project of **Team 4**. This repository is the team's working copy; the primary, actively maintained version is [`Derma_Assistant`](https://github.com/Meligy45002/Derma_Assistant). The README in that repository is the canonical project documentation.

## License

[MIT](LICENSE)
