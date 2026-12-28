# khipu-yachay (GitHub backing repo: WIRED)

Operational GitHub-side source mirror of the Hugging Face Space [SZLHOLDINGS/khipu-yachay](https://huggingface.co/spaces/SZLHOLDINGS/khipu-yachay), wired by the estate wiring lap on 2026-12-08. This repo carries the Space frontend, backend and Dockerfile so the app builds and runs from GitHub, aligned with the live Space.

## Scope and data boundary

This repository is the GitHub-side source mirror of the SZLHOLDINGS/khipu-yachay Hugging Face Space. The research preview displays a modern cord-arithmetic demonstration, a 702-identifier citation index from Open Khipu Repository v2.1.0, and a tiny supervised intent-router. The intent-router's stated training text is synthetic-only: it is trained on synthetic authored text and does not use an archaeological corpus as training labels.

## Run it

- ```bash
docker build -t khipu-yachay . && docker run -p 7860:7860 khipu-yachay
## What this is NOT

- The preview does not decode historical khipus.
- The intent-router does not use an archaeological corpus as training labels.
- The preview does not load the separate 1.5B Khipu weights.
- A classifier score is not truth.
- The Space is not live merely because source exists; publication must be pinned to a reviewed, merged GitHub revision with source-byte readback.

```
- Live instance: https://huggingface.co/spaces/SZLHOLDINGS/khipu-yachay

## Alignment facts

- Text files mirrored from the Space tree: 21
- Skipped (binary or >256KB): Dockerfile, data/okr_kh_index.jsonl, data/sources.jsonl, data/synthetic_eval.jsonl, data/synthetic_train.jsonl. Binaries remain on the Space; nothing was fabricated to fill them.
- Alignment receipt: SZLHOLDINGS/wave-logs mesh/2026-12-08/ouroboros/github-wiring-lap/

## Original backing README (verbatim, preserved)

> [object Object]

## Space card (from the Space README)

---
title: SZL Khipu Yachay — Living Cord Lab
emoji: 🪢
colorFrom: yellow
colorTo: green
sdk: docker
app_port: 7860
license: apache-2.0
short_description: Synthetic accounting and rights-aware Khipu research
---

# SZL Khipu Yachay — Living Cord Lab
<!-- HOLO3D:v1 -->
## SZL Holo-Stats 3D

![SZL Holo-Stats 3D](assets/holo_stats_3d.svg)

*Live hub metrics, isometric holo render, geometrically non-overlapping, 2026-11-26T23:35Z. Receipts: SZLHOLDINGS/wave-logs mesh/2026-11-26/ouroboros/holo3d-cards/*

<p align="center"><img src="https://huggingface.co/spaces/SZLHOLDINGS/khipu-yachay/resolve/main/holo/banner.svg" alt="SZL Holo Banner"></p>


This **research preview** displays a modern cord-arithmetic demonstration, a
702-identifier citation index from Open Khipu Repository v2.1.0, and a genuine
tiny **supervised intent-router trained on synthetic authored text**. It does not
decode historical khipus, use an archaeological corpus as training labels, or
load the separate 1.5B Khipu weights. A classifier score is not truth.

Canonical source: `szl-holdings/szl-khipu`, `research/khipu_yachay/`.
**Space publication must be pinned to a reviewed, merged GitHub revision with
source-byte readback.** The Space is not live merely because source exists.


---

## Hugging Face Space

See [SZLHOLDINGS/khipu-yachay](https://huggingface.co/spaces/SZLHOLDINGS/khipu-yachay) for the hosted project. Check its revision before comparing it with the files in this repository.


## Governance provenance

Governed asset of the SZLHOLDINGS estate (szl governance program, measured-truth doctrine); provenance receipts are published under github.com/szl-holdings governance repositories.
