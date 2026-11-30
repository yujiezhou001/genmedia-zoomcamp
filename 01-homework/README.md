# Homework 1: GPU media worker, "Wish redeemed"

Module 1 of [Production AI Agents for Generative Media](https://github.com/DataTalksClub/production-ai-agents-for-media-generation).

<p>
<img src="results/asset-01.png" width="150"> <img src="results/asset-02.png" width="150"> <img src="results/asset-03.png" width="150"> <img src="results/asset-04.png" width="150"> <img src="results/asset-05.png" width="150">
<br>
<img src="results/asset-06.png" width="150"> <img src="results/asset-07.png" width="150"> <img src="results/asset-08.png" width="150"> <img src="results/asset-09.png" width="150"> <img src="results/asset-10.png" width="150">
</p>

## The idea

**Wishfill** is a gift-redemption service I made up for this project. It's a fictional brand, not a real store. Each child's Christmas wish comes back as an online-order-style summary that says **Redeemed** instead of Paid. Sana draws a festive product photo of the wished-for gift. A page layout with the child's name and the item goes on top later, with Pillow, because Sana can't write readable text. I picked it because it turns the course's 200-kid wishlist into real records, and a familiar order-summary page makes the wish feel delivered.

The ten gifts are the first ten wishes in [data/kids.csv](../data/kids.csv), so Homework 3 can reuse the same prompt for all 200 kids.

**Stack:** Sana 1.6B (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`, text-to-image) on a Nebius Serverless AI Endpoint from the Sana template: one preemptible NVIDIA L40S 48 GB (`gpu-l40s-a`, preset `1gpu-8vcpu-32gb`) in eu-north1, called over HTTPS from a notebook on my laptop.

## How I measured

| What | Value |
|---|---|
| Startup + model load (clicking Create → first `/v1/models` answer) | 493.8 s (8.2 min) |
| Generation time, 10 images one at a time, measured on my laptop (network included) | 2.89–3.55 s, median 3.05 s |
| Settings | 1024×1024, 20 steps, guidance 4.5, seed 7, negative prompt, "pastel" style |
| Rate | $0.81/h all-in, from the console's cost estimate on 30 Nov 2026: preemptible L40S compute (about $0.75/h) plus the 500 GiB disk |
| Marginal cost per image, c = rate × median time | $0.00069 |
| Fixed cost per session, F = rate × (startup + load) | $0.111 |
| Projected cost per image, F / N + c | N = 1: $0.112 · N = 10: $0.0118 · N = 1000: **$0.00080** |

With the compute-only rate ($0.75/h) that the course's tables use, the projection at N = 1000 would be about $0.00074.

The whole session (Create → Delete) lasted 45.4 min, about $0.61. Most of that was idle time while I worked through the notebook step by step.

## Notes

**Style.** I previewed four looks for the telescope (studio, tree, pastel and festive, in [results/preview](results/preview/)) and picked **pastel**: the telescope looks crystal clear, and the snowflakes decorate the background without crowding it. In "studio" the ribbon made the telescope look like binoculars. "Tree" had a nice background but was too busy and pulled focus from the gift.

**What surprised me**
- Two of the ten images missed the wish. "A paint set" became a snowflake tin and "a storybook" became a wrapped gift box; the template's "gold ribbon" seems to push flat objects toward a present. With 200 records, I'd need an automatic check that each image shows the wish.
- Same prompt, seed and settings on the same Endpoint gave identical bytes: `asset-01.png` and `preview/pastel.png` have the same sha256.
- Startup cost more than all ten images together. Startup and generation time cost the same per second, so F/N equals c at N = 494 s ÷ 3.05 s ≈ 162, whatever the price. Beyond that, the GPU time per image dominates.
- Region matters: the L40S is only offered in eu-north1. My default project was in eu-west2, where the form fell back to a B300 at about $3.35/h.

## Files

- [hw1-gpu-media-worker.ipynb](hw1-gpu-media-worker.ipynb): the notebook, with the outputs of my run on 30 Nov 2026
- [results/](results/): the ten assets, the four style previews, and `metrics.json` (settings, timings, file hashes, cost)
- `common.py`, `image.py`, `models.py`, `share_card.py`: the course's helper code the notebook imports (Endpoint setup, image requests, cost math, share card), copied unchanged; see [Credits](../README.md#credits)

## How to run it

1. Set up the environment ([Setup](../README.md#setup)) and open the notebook with it as the kernel. The helper files sit next to the notebook, so cell 1 finds them.
2. Running the GPU cells starts a **new, billed** GPU session; my results above are already saved. Create an Endpoint from the [Sana template](https://console.nebius.com/serverless/endpoint/create?template=sana) (preemptible L40S in eu-north1, bearer token on), click Create, and run the cells top to bottom. The Endpoint URL and token are saved to `01-homework/.env` and new images go to `01-homework/runs/`; Git ignores both.
3. Delete the Endpoint as soon as the ten images are done: it bills every second it is running, even idle.
