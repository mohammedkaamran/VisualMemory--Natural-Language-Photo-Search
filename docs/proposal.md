# VisualMemory — Natural-Language Photo Search

**Course:** DSC 120A — Generative AI Project
**Team:** [Member A], [Member B], [Member C]
**Repository:** [GitHub link]
**Proposal date:** [YYYY-MM-DD]

---

## 1. Problem statement

People keep thousands of photos but rarely remember filenames or folders. They remember *what was in the picture*: "a bicycle beside the sea" or "two kids playing in the snow". Folder names and filename search cannot answer such questions.

VisualMemory is a personal photo-library application. Users create albums, upload photos and find them again by:
- typing a **natural-language description** (text-to-image search),
- uploading a **similar photo** (image-to-image search),
- combining either one with **filters** (album, date, dominant color, user tags).

A pretrained vision-language model (CLIP) places images and text in the same embedding space. The app shows *why* each result ranked highly and makes clear that "visually similar" does not mean "the same object or person".

We evaluate the system on held-out Flickr8k caption queries against a keyword baseline, on 25 difficult human-written queries, and on speed and storage at two collection sizes.

## 2. Intended users

- **Primary:** an individual with a large personal photo collection who wants to find pictures by describing them.
- **Secondary:** a small team (e.g. a student club or newsroom) sharing an image archive, where each person has private albums.
- **Evaluation setting:** the Flickr8k benchmark collection, kept separate from user-uploaded photos.

## 3. Functional requirements

### 3.1 From the original brief
| ID | Requirement |
|----|-------------|
| F1 | Index a curated image collection and its captions. |
| F2 | Generate image/text embeddings with a pretrained vision-language model (CLIP). |
| F3 | Search by text description and by uploaded image. |
| F4 | Rank and display matched pictures with retrieval scores. |
| F5 | Provide an explanation for selected matches. |
| F6 | Compare semantic retrieval with keyword matching. |

### 3.2 Product requirements (revised brief)
| ID | Requirement | How we will meet it |
|----|-------------|---------------------|
| P1 | Integrated, usable app with input validation, recoverable failures and retained state (not a notebook or script). | Streamlit multi-page web app; SQLite database; state survives restarts. |
| P2 | Photo library: create albums, upload/curate pictures, browse filtered results. | Albums page (create/rename/delete), upload widget, gallery with pagination. |
| P3 | Text-to-image and image-to-image search with ranked scores. | CLIP embeddings in a vector store; cosine similarity shown per result. |
| P4 | Compound search: description + album, date, color, tags, with transparent filtering. | Metadata filters applied in the vector store; a "filters applied" panel lists each filter and how many images it removed. |
| P5 | Comparison screen explaining rankings; similarity ≠ identity. | Side-by-side view: CLIP score, keyword score, matching captions/tags, filters passed and a fixed disclaimer. |
| P6 | Save queries, bookmark images, correct captions/tags, revisit prior results. | "Saved searches" and "Bookmarks" pages; caption/tag editor with edit history. |
| P7 | Background indexing queue with progress, duplicate detection and recovery from corrupt/unsupported images. | Upload jobs processed in the background with a progress bar; exact duplicates detected by file hash, near-duplicates by embedding similarity; bad files logged and skipped. |
| P8 | User data export/deletion. | Export a ZIP (photos + JSON metadata); deleting an image or account also deletes its embeddings, tags and saved results. |
| P9 | Search-quality analytics page. | Logs queries with zero results, low top scores or no clicks; shows the most common failures. |

## 4. Non-functional requirements

| ID | Requirement | How we will meet it |
|----|-------------|---------------------|
| N1 | Track image IDs and caption provenance. | Every image and caption row stores its source (`flickr8k` / `user_upload` / `user_edit`) and its original ID. |
| N2 | Never redistribute unlicensed Flickr images; keep user photos separate from benchmark images. | Images are never committed to Git; the benchmark is a read-only system collection; user uploads are stored per user. |
| N3 | Validate uploads; enforce user-specific album access. | File type/size checks with Pillow; login with hashed passwords; every database query is filtered by `user_id` in code. |
| N4 | Securely delete derived embeddings with a removed image. | A single delete function removes the file, the database rows and the vector-store entry; an automated test checks the image no longer appears in results. |
| N5 | Cached embeddings; bounded indexing and search latency on CPU. | Embeddings computed once and stored. Targets: search < 1 s at 8,000 images; indexing ≥ 5 images/s on a laptop CPU (confirmed in the hardware pilot). |
| N6 | Preserve held-out caption queries; never tune on their targets. | Ranking weights tuned on the **dev** split only; final numbers reported once on the **test** split. |
| N7 | Reproducible local startup, sample configuration without secrets, automated tests, documented compute budget. | `requirements.txt`, `config.example.yaml`, a `make setup` / `make run` script, `pytest` test suite; budget in §9. |

## 5. Dataset and license review

- **Benchmark dataset:** Flickr8k: about 8,000 images, 5 human captions each, published splits (6,000 train / 1,000 dev / 1,000 test). Source: https://huggingface.co/datasets/intro/flickr8k
- **Rights:** the images originate from Flickr and remain the property of their original photographers. The dataset is distributed for research use. Therefore:
  - images are downloaded by script and stored locally under `data/` (listed in `.gitignore`),
  - no images, embeddings derived from them or dataset copies are committed or published,
  - screenshots in the README/report use a small number of images only where permitted, or our own photos,
  - [TODO: record the exact terms from the dataset page before v0.1].
- **User photos:** stored only on the local machine running the app; never mixed into the benchmark index.
- **Model:** `openai/clip-vit-base-patch32` (MIT license) via Hugging Face `transformers`; used as-is, with no training or fine-tuning.
- **No paid LLM API is required.**

## 6. Architecture

```
 ┌───────────────────────── Streamlit web app ─────────────────────────┐
 │ Login │ Albums & Upload │ Search │ Compare │ Saved/Bookmarks │      │
 │       │                 │        │         │ Export/Delete │ Analytics│
 └───┬──────────┬───────────────┬──────────┬──────────────┬────────────┘
     │          │               │          │              │
     ▼          ▼               ▼          ▼              ▼
 ┌────────┐ ┌───────────────┐ ┌───────────────────────────────────────┐
 │ Auth   │ │ Indexing queue│ │ Search engine                         │
 │ (users,│ │ validate →    │ │  text → CLIP text emb ─┐              │
 │ hashed │ │ hash/dedupe → │ │  image → CLIP img emb ─┼→ vector search│
 │ pwds)  │ │ CLIP embed →  │ │  keyword → BM25 on captions+tags ─┐   │
 └────────┘ │ color/date →  │ │  metadata filters (user, album,  │   │
            │ store         │ │  date, color, tags)              ▼   │
            └──────┬────────┘ │  hybrid fusion (weights from dev)   │
                   │          └───────────────┬──────────────────────┘
                   ▼                          ▼
 ┌──────────────────────────────────────────────────────────────────┐
 │ Storage                                                          │
 │  SQLite: users, albums, images, captions/tags (+history),        │
 │          saved searches, bookmarks, query log, job status        │
 │  ChromaDB: CLIP embeddings + metadata (user, album, date, color) │
 │  Local files: user photos (per user) | Flickr8k (read-only)      │
 └──────────────────────────────────────────────────────────────────┘

 Offline: evaluation scripts → Recall@K, MRR, latency, DB size → reports/
```

**Tech stack:** Python 3.11, Streamlit, SQLite, ChromaDB, Hugging Face `transformers` + PyTorch (CPU), Pillow, `rank_bm25`, pytest. Google Colab is optional for the one-time embedding of the 8,000-image collection.

## 7. Baseline and improved pipeline

| System | Description | Role |
|--------|-------------|------|
| **B0: Keyword** | BM25 over captions (and user tags). | Required baseline |
| **S1: CLIP** | Cosine similarity between the CLIP text embedding of the query and the CLIP image embeddings. | Semantic retrieval |
| **S2: Hybrid (improved)** | Weighted fusion of CLIP and BM25 scores, plus metadata filtering. Weights tuned on the dev split only. | Improved pipeline |
| *(optional)* S3 | Larger CLIP model (ViT-L/14) to measure the accuracy vs. speed trade-off. | Cost/latency trade-off |

**Avoiding leakage:** for each evaluation image, one caption is held out as the query, and the keyword index contains only the remaining four captions. Held-out queries are never used for tuning.

## 8. Evaluation plan

| # | Test | Measure | Success criterion |
|---|------|---------|-------------------|
| E1 | ≥ 100 held-out caption queries (we plan all 1,000 test images) | Recall@1/5/10, MRR for B0, S1, S2 | S2 ≥ S1 > B0 on Recall@10; all results reported, including where B0 wins |
| E2 | 25 difficult human-written queries: negation ("a beach with no people"), multiple objects ("dog and ball on grass"), ambiguity ("bank") | Manual relevance of the top 5 results, rated by 2 team members (agreement reported) | Failures documented by category; no hand-picking |
| E3 | Two collection sizes: 1,000 and 8,000 images | Indexing time, query latency (median, 95th percentile), database/disk growth | Search < 1 s at 8,000 images on CPU |
| E4 | Explanation factuality | For 30 sampled results, check whether the shown captions/tags actually describe the image | % factual reported; explanations never claim identity |
| E5 | Automated tests | Upload validation, duplicate detection, filter correctness, access control (user B cannot see user A's album), deletion removes embeddings | All tests pass in CI before each release |
| E6 | Usability review with ≥ 3 people outside the team | Task completion, time on task, logged difficulties | ≥ 1 improvement made (or a justified decision not to change) |

All failures and trade-offs are reported, not just a showcase of good results.

## 9. Compute and cost budget

- **API cost:** $0 (no paid LLM; CLIP runs locally).
- **Hardware:** a standard laptop CPU. One-time embedding of 8,000 images estimated at a few minutes to ~30 minutes on CPU, or < 5 minutes on a free Colab GPU (to be measured in the hardware pilot, week 1).
- **Storage:** CLIP ViT-B/32 embeddings are 512 floats, about 2 KB per image, so about 16 MB for 8,000 images, plus the database. Actual growth is measured in E3.

## 10. Five end-to-end user journeys

| # | Journey | Steps | Measurable success criteria |
|---|---------|-------|-----------------------------|
| J1 | **Import & index** *(includes failure/recovery)* | Sign up → create album "Holiday" → upload 20 photos, including 1 corrupt file and 1 duplicate | 18 valid photos indexed with a visible progress bar; corrupt file reported and skipped without a crash; duplicate flagged; restarting the app keeps everything |
| J2 | **Multi-filter text search** | Search "dog running on the beach" with album = Holiday, color = blue, date = 2025 | Every result satisfies all filters (checked automatically); scores shown; latency < 1 s |
| J3 | **Similar-image search & explanation** | Upload a beach photo as the query → open the comparison screen for the top 2 results | Ranked similar images shown with scores; comparison screen shows score breakdown, matching tags/captions and the similarity ≠ identity notice |
| J4 | **Save, bookmark & correct** | Save the search → bookmark 2 images → correct a wrong tag → log out and back in → rerun the saved search | Saved search and bookmarks persist; the corrected tag is stored with history and changes keyword/hybrid results |
| J5 | **Export & delete** | Export my data → delete one image → delete my account | ZIP contains photos + metadata JSON; the deleted image never appears in any search again (automated check); after account deletion no rows or embeddings remain for that user |

Each journey has a reproducible script of inputs and expected outputs in `tests/journeys/`.

## 11. Milestones and releases

| Week | Milestone | Release |
|------|-----------|---------|
| 1 | Repo, proposal, backlog, hardware pilot (time CLIP on CPU) | — |
| 2 | Flickr8k download script, CLIP embeddings, BM25 baseline, first Recall@K numbers | **v0.1**: feasibility & baseline |
| 3 | Database schema, login, albums, upload + indexing queue | — |
| 4 | Text/image search with filters, comparison screen | — |
| 5 | Saved searches, bookmarks, caption/tag correction, export/delete | **v0.2**: integrated end-to-end workflow |
| 6 | Hybrid pipeline (dev tuning), full evaluation E1–E4, analytics page | — |
| 7 | Usability review (E6), fixes, journey tests J1–J5 | — |
| 8 | Final report, README, demo video | **v1.0**: tested product & final evidence |

*(Weeks to be aligned with the course deadline.)* Each release gets a Git tag, a short changelog and a reproducible demo/test command.

## 12. Risks and mitigations

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| CLIP indexing too slow on a laptop | Medium | Hardware pilot in week 1; embed the benchmark once on Colab; cache results |
| Scope is large for the team's coding experience | High | Build in priority order (backlog); use high-level libraries (Streamlit, ChromaDB); cut optional S3 first |
| CLIP handles negation poorly | High (known weakness) | Report it honestly in E2 as a limitation |
| Image rights | Low | Never commit or publish images; document terms |
| Data leakage in evaluation | Medium | Held-out caption excluded from the keyword index; tune on dev only |
| Deleted data left behind in the vector store | Medium | One central delete function + automated test |

## 13. Team responsibilities

All three members must be able to explain the full system, so each member also reviews the others' pull requests.

| Member | Main responsibilities |
|--------|-----------------------|
| [Member A] | Data & AI core: Flickr8k download, CLIP embedding, vector store, hybrid ranking, indexing queue, duplicate detection |
| [Member B] | Evaluation & quality: BM25 baseline, Recall@K/MRR scripts, difficult-query set, latency/size benchmarks, automated tests, analytics page |
| [Member C] | Product & UX: Streamlit app, login/albums, filters UI, comparison screen, saved searches/bookmarks, export/delete, usability review, README & demo |
| All | Weekly `PROGRESS.md` entries, backlog grooming, code review, final report |
