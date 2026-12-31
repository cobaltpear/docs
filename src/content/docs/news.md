---
title: News
description: What changed in Cobalt Pear, newest first.
---

<!-- newest first -->
## 2026-12-31

- The app's HTML follows the standard (checked with html-validate before each release).

## 2026-12-28

- The «Stuck here?» button is now «Feedback»: tell us about a problem, something annoying or an idea. A LoRA link is added when you leave the box too, and links without https:// or Civitai download links work.
- Plugins run without eval, so the page's security policy is stricter.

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

## Earlier

- [November 2026](2026-11/)
- [October 2026](2026-10/)
