---
title: News
description: What changed in Cobalt Pear, newest first.
---

<!-- newest first -->
## 2026-12-27

- A «Stuck here?» button sits at the bottom right of the app. Write what happened and send it: you see exactly what goes out first, with anything that looks like a key hidden as \*\*\*.
- Pages now carry a Content-Security-Policy: only Cobalt Pear's own scripts run. Base model tabs on the popular page fill up to 30.
- The popular page's All tab now shows 100 checkpoints and 100 LoRAs.
- Models that mix base models across versions now show up under the base Cobalt Pear takes.
- The popular page opens with every tab closed, each showing what it holds, so you see all base models at once.
- The popular page now says how its list is made: models with a new version in the last 30 days, most downloaded first.
- The popular page has the app's menu on top, and says «last 30 days» where it said «this month».
- Clearer words across the app: one word for one thing, plain sentences, and checks for accessibility (WCAG 2.2 AA) and a steady screen while it loads. The popular list now includes Early Access models too.
- The Popular on Civitai page shows more: every model of this month's list that can be downloaded, with LoRAs (LoCon and DoRA included) in one list, and a tab for every base model the app takes.
- Models has two tabs now: RunPod and Civitai. The Civitai tab lists this month's popular Civitai checkpoints — press Add. The full list, with LoRAs, embeddings and VAEs by base model: [Popular on Civitai](https://cobaltpear.github.io/popular.html).
- Embeddings (Textual Inversion) and VAEs from Civitai links, Hires fix, and an optional Face fix for SDXL-family workers (update your worker to use them).

## 2026-12-26

- A Krea 2 Turbo link now makes a Krea 2 worker — it takes both, with 10 steps and CFG 1 for Turbo. Krea 2 Turbo workers you already have keep running.

## 2026-12-25

- Anima Turbo models work too: paste the link as for any Anima model.

## 2026-12-21

- Sparse attention turns on by itself when the creator recommends it in the model's description too, or names VSA / SLA
- Fine-tune: with the beta scheduler, its two values (alpha and beta) can be set too.

## 2026-12-19

- FLUX.2 Klein 9B Universal: paste any FLUX.2 Klein 9B model link from Civitai (Models → ＋ Your own worker) and run it on your own RunPod worker.

## 2026-12-15

- Fine-tune, Bulk requests and workers on Modal are now free for everyone. Plus is about one thing: adding as many workers of your own as you like, until the month in its name.

## 2026-11-09

- Qwen Image 2 Universal: paste any Qwen Image 2 or 2.1 model link from Civitai (Models → ＋ Your own worker) and run it on your own RunPod worker.
- New Universal workers, one per model family: Illustrious, NoobAI (eps and v-pred), Pony, Krea 2, Krea 2 Turbo and MOSS Image. Paste a model's Civitai link in «Your own worker» and Cobalt Pear picks the right one.
- SDXL Universal now takes SDXL 1.0 checkpoints (and Lightning, Turbo, Hyper). A Pony, Illustrious or NoobAI copy of it stops at the next build with a message naming the new repo: make a copy of that one instead.

## 2026-11-08

- Anima: paste any Anima model's Civitai or Hugging Face link in «Your own worker» (Anima Universal). Continue is now for MiniMax H3 videos only.

## 2026-11-07

- Models: «＋ Your own worker» is now the last tab, set apart. Paste a Hugging Face model link there (SDXL, FLUX.1, Z-Image) to run it on your own Universal worker with LoRAs — this replaces the Custom button on list models.

## 2026-10-31

- Continue: videos join without a flash or a color jump, each part is about 5 seconds, and Wan and other picture-to-video models continue from the last frame

## 2026-10-30

- Continue: make the next scene from where a MiniMax H3 video ends
- MiniMax H3: Sparse on/off switch — fast sparse attention, on by itself when the Civitai model says so
- A MiniMax H3 model from Civitai: paste its link in «Your own worker» for video with sound from your picture (MiniMax H3 Universal).
- The «Any Civitai» workers are now called Universal (SD 1.5, SDXL, FLUX.1, Chroma, Z-Image) — same repos, same links. Set up: a «Stuck here?» button on each step.

## 2026-10-29

- Plus: \*\*Bulk requests\*\* — one prompt per line, «×3» for several of one; RunPod makes them in one batch, and they come in even if you close the page. [How it works](/docs/bulk-requests/)
- Pricing: the launch price lasts until December 31, 2026, and Plus includes 12 months of updates or more from the day you buy.
- Text is one size bigger.
- Manual, Setup, News and Feedback moved from the top menu to the bottom of About.
- Pick the picture's shape: landscape, square or portrait. Make it is gone, so nothing passes through a Cobalt Pear server and the app records nothing about you. Plus is now on the Pricing page.

## 2026-10-28

- About is back in the menu
- A Pricing page in the menu — Cobalt Pear is free to use; you pay RunPod only for GPU time.
- The setup steps, About and the pack fields moved to the manual, with a new Cost and speed page. Make it names the models it makes and shows which one it's on; Make it, by hand and the Civitai token each sit in a box of their own. LoRAs built in: one block for all your models, with a Copy button for each line.
- News moved to the manual — the News link at the top opens it.

## 2026-10-27

- Settings: Backup — save your models, endpoint IDs, LoRAs and settings to a file and load them back after clearing site data or in another browser (keys and tokens are left out).
- Settings: Plugins — add features from a plugin file. Only plugins signed by Cobalt Pear are taken; a changed or unknown one is refused, since a plugin can read your RunPod key.

## 2026-10-26

- Any FLUX.1, Chroma, Z-Image or SD 1.5 model from Civitai (FLUX.1 and Z-Image from Hugging Face too) — not just SDXL.
- LoRAs: build them into your worker and pick which ones each picture uses, or add them by link.
- LoRAs on A1111 workers, up to 8 LoRAs per model, LoRAs built into a worker, and a Custom button on Hugging Face SDXL models.
- Add your own LoRAs by pasting a Civitai or Hugging Face link (up to 4), and see a warning when one has no effect
- News is grouped by day.

## 2026-10-25

- Edit and picture-to-video templates: your picture now reaches the worker.
- Add any SDXL model from Civitai with its link, make a pack by filling in boxes, and clearer setup steps for RunPod and Civitai

## 2026-10-24

- Models: each model you added shows what it is — Text To Image, Image To Video…, NSFW, Gated, or Custom for your own worker. «Use as picture» no longer changes your models; with none that takes a picture, the picture says it is left out.
- Picture: pick one you made here, right from the Picture button — and «Use as picture» under every result, even before you have a model that takes one.
- Negative: with several models chosen, leave it empty and each gets its own — type words to send the same to all, ✕ to go back. Feedback is now in the top menu.
- Chat: all models sit in one list, grouped like the Models tabs — click to tick them on or off, so the row stays short however many you have.
- Make it: pick any of 127 models, tick «Let Cobalt Pear make it», and it's ready on your RunPod in a few minutes.
- Cobalt Pear is out. Start with Z-Image Turbo from the Models list — no GitHub, no build.
