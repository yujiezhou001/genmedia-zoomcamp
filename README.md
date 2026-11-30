# GenMedia Zoomcamp

My journey through [Production AI Agents for Generative Media](https://github.com/DataTalksClub/production-ai-agents-for-media-generation), a free course by DataTalks.Club and Nebius (2026 cohort): running open image, video and audio models on serverless GPUs, and measuring what each asset costs.

| Module | My work | Folder |
|---|---|---|
| 1. Consistent media generation on serverless GPUs | Homework 1: "Wish redeemed", Sana on a Nebius L40S Endpoint | [01-homework](01-homework/) |

## Setup

You need Python 3.12 or 3.13 (I use 3.13) and [uv](https://docs.astral.sh/uv/). Create the environment:

```bash
uv sync
```

Then pick that environment as the notebook kernel. I keep mine outside any cloud-synced folder, because sync clients slow down or evict the many small files an environment holds:

```bash
UV_PROJECT_ENVIRONMENT=~/.virtualenvs/genmedia-zoomcamp uv sync
```

## Layout

| Path | What |
|---|---|
| [01-homework/](01-homework/) | Homework 1: the notebook, the course helper code it imports, and my results |
| [data/kids.csv](data/kids.csv) | The course's 200 sample records (id, name, age, wish), reused across modules |
| [assets/fonts/](assets/fonts/) | Inter fonts for the share card and pages |
| [pyproject.toml](pyproject.toml), [uv.lock](uv.lock) | Python dependencies |

## Credits

The helper code in `01-homework/` (`common.py`, `image.py`, `models.py`, `share_card.py`) and `data/kids.csv` are copied unchanged from the [course repository](https://github.com/DataTalksClub/production-ai-agents-for-media-generation) (commit 4422339, 29 Nov 2026), MIT License © 2026 Nebius and DataTalks.Club. See [LICENSE-course.txt](LICENSE-course.txt). The Inter fonts in `assets/fonts/` are © The Inter Project Authors, under the SIL Open Font License ([OFL.txt](assets/fonts/OFL.txt)).
