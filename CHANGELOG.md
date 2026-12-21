# Changelog

Newest first. Versions are in `VERSION` and shown on the page.

## 1.26.0 (2026-12-21)
- Refresh. Added Mistral 5 Nano (preview; Mistral AI, released Dec 17): a 95.2B mixture-of-experts model with 6.7B active per token and a 1M context. Ollama's default tag is 53-54 GB, so only the 128 GB desktop can hold it. Listed but not ranked, so no recommendation changed. License marked unverified: it is a modified MIT license with a $1 billion annual-revenue gate according to InfoWorld, and I read it from no maker or Ollama page. Vision is unconfirmed (Ollama's description says image input, its tags page says text only). Ollama support came with v0.40.25 (Dec 19); the Dec 19 note here that it had no tag was true that morning.
- Correction to 1.24.0: the Muse Glimmer 30B entry is the original model, released Aug 10, 2026 (Ollama's launch post, Hugging Face and Phoronix agree), so its release date is now filled in and confirmed. I had left it open as possibly "Glimmer 1.5". Muse Glimmer 1.5 is a separate model released Dec 18; Ollama v0.40.25 added a muse-glimmer-1.5 entry, but I have not read its page, so it is not added. I also removed my Dec 19 line that said NVIDIA/AMD support needed Ollama 0.40.25: I could not confirm it from a release note. The same entry's fit text now matches the page: only the desktop can run it, not the Air.
- benchlm.ai Dec 21: Ornith 1.5 397B 63.1 (too big), Flash Next 59.9, Qwen4 35B-A3B 57.6, Inkling 2 Mini 56.2, Qwen3.8 27B 53.5, Bonsai 2 27B 45.6, Muse Glimmer 30B 45.2, Bolt 74B 43.2. Neither Mistral 5 model is ranked there yet.
- Ollama v0.40.25 (Dec 19): adds NemoChonk (Mistral 5) and muse-glimmer-1.5; headless Linux users can sign in without a browser opening. Releasebot lists no environment variable or install changes, so the cheat sheet is unchanged.
- Not added: Mistral 5 Flash (422B total, 24B active, about 258 GB at MXFP4 per third-party write-ups; too large for any machine here, and I have not read its Ollama page). Nemotron 3.5 Decision 8B is still waiting on your decision about a Decision category.
- Model count 68 to 69; tests updated.

## 1.25.0 (2026-12-19)
- New collapsed panel "What changes the speed (and what we measured)": nine plain-language factors (memory speed, mixture-of-experts vs dense, where the model runs, quantization, the engine and build, context length, heat/power/other programs, thinking tokens, how to measure fairly), each with a "how to check on your machine" line. The factors are general explanations, not sourced measurements, and the panel says so. A table below them is built from the machines' `measured` data (estimate vs measured, with the ratio), so it updates as measurements are added. Its examples are from your own runs: Acer, desktop and MacBook Air M2.
- No data, ranking or formula changes. Tests: 4 new checks.

## 1.24.2 (2026-12-19)
- Measured Qwen3.5 9B on the MacBook Air M2: 19.9 tokens/s (two runs, 19.94 and 19.86; 100% GPU; Ollama's mlx runner). Page estimate was 9.1, about 2.2 times too low, and this is a dense model, so the underestimate is not only a mixture-of-experts effect. Ollama's default Mac tag is 7.6 GB (the page lists the 6.6 GB PC file), and 19.9 tok/s at that size exceeds the M2's 100 GB/s, so the mlx runner likely uses a speed-up the formula does not model. Four measurements on three machines are now all 1.6 to 2.3 times above the estimate. The formula is still not changed; the Mac-vs-PC question needs a dense measurement on a PC first. No recommendation changed.
- Added a note to Qwen3.5 9B: a 200-word question produced 9,743 and 25,727 thinking tokens, so waits are long unless thinking is off.

## 1.24.1 (2026-12-19)
- Measured gpt-oss 20B on the MacBook Air M2: 20.8 tokens/s (second-run rule: the model was already loaded; 1,671 tokens; `ollama ps` showed 12 GB, 100% GPU, context 65536). The page's estimate was 12.5, about 1.7 times too low, so the page now shows 20.8 (measured) for that machine and model. That makes three machines in a row (Acer 2.3x, desktop 1.6x, M2 1.7x) where the MoE estimate is too low. The speed formula is not changed: a `MOE_EFF` raise from 0.5 to about 0.85 is proposed in `calibration.md` and waits for approval. No recommendation changed.

## 1.24.0 (2026-12-19)
- Refresh. Added Muse Glimmer 30B (Meta, dense, Apache 2.0 per Ollama's page; the 30b tag is an 18 GB Q4_K_M file plus a 1.4 GB image projector, with tools, vision and thinking). Listed but not ranked, so no recommendation changed. Unverified: Ollama's page gives no version number, so I could not tell whether its tag is the August release or the Dec 18 "Glimmer 1.5" that some write-ups describe; its page gave no context length (LM Studio's says 131K); and one write-up says NVIDIA/AMD support needs Ollama 0.40.25, still a pre-release on Dec 19.
- benchlm.ai Dec 19: Ornith 1.5 397B 63 (too big), Flash Next 60, Qwen4 35B-A3B 57.7 (unchanged from Dec 15), Inkling 2 Mini 56.2, Qwen3.8 27B 53.6, Bonsai 2 27B 45.6, Muse Glimmer 30B 45.2, Bolt 74B 43.2. DeepSeek V4.1 Flash 1214 is 78.7 but cloud-only on Ollama.
- Ollama releases since Dec 16: v0.40.23 (Dec 17) adds Nemotron 3.5 Decision 8B, Clef 2 and d3.1-nano; v0.40.24 (Dec 18) adds MolmoWeb2 (2B to 27B browser agents), makes Clef 2 run on Windows and Linux, and adds `ollama launch pi`. Releasebot lists no environment variable or install changes, so the cheat sheet is unchanged.
- Considered and not added: Nemotron 3.5 Decision 8B (NVIDIA; a decision/scoring model that returns option scores, not text, through its own `--ask` flag and API; needs a new Decision category, so it is proposed, not added; Ollama's tags show both OpenMDW-1.1 and the NVIDIA Nemotron Open Model License, so the license is unsettled). Mistral 5 Nano (95B, 6.7B active, modified-MIT license, preview weights on Hugging Face Dec 17; no Ollama tag found, so it fails the inclusion rule) and Mistral 5 Flash (422B). GLM 5.3 Flash (320B, 18B active; Ollama's tag is cloud-only per a Sept write-up and local files start near 109 GB). MolmoWeb2 (browser agents that run through Ai2's Chrome extension; new category). Clef 2 and d3.1-nano (not read). Muse Glimmer's Ollama page and the Pi adapter for Qwen4 (Atomic Chat, a 102k-parameter LoRA; its gains come from small samples) are noted only.
- Model count 67 to 68; tests updated.

## 1.23.0 (2026-12-16)
- Refresh. Added Nemotron 3.5 Bolt 74B-A9B (NVIDIA; Ollama page lists OpenMDW-1.1, a 22 GB IQ2_XXS file plus about 3 GB of vision and draft files, no Apple silicon support). Of your machines only the Custom Build Desktop can hold it; speed unmeasured, and a 2-bit file loses quality. Listed but not ranked, so no recommendation changed.
- benchlm.ai Dec 15: Qwen4 35B-A3B is now 57.7 (third of 37), up from 52.4 on Dec 10, so its score is still settling. Others: Flash Next 59.7, Inkling 2 Mini 56.3, Qwen3.8 27B 53.6, Bonsai 2 27B 45.7, Bolt 74B 43.2, Laguna S 2.1 42.8, gpt-oss 120B 36.8, Ornith 9B 35.5, gpt-oss 20B 29.6.
- Ollama v0.40.23-rc0 (Dec 14) adds Nemotron Bolt and Inkling 2 Small (594B, too big for any machine here) and faster MLX for Qwen4 and Qwen3.8 Flash. No CLI, install or environment changes, so the cheat sheet is unchanged.
- DeepSeek V4.1 Flash 1214 (Dec 14; 763B, MIT) is on Ollama but Ollama recommends a 512 GB Mac Studio for local use; no machine here can hold it, so it is not added. It is also available through Ollama Cloud.
- Model count 66 to 67; tests updated.

## 1.22.1 (2026-12-10)
- Refresh. No models added or removed; no recommendation changed.
- benchlm.ai (read Dec 10) now scores Qwen4 35B-A3B at 52.4, below Qwen3.8 27B (53.7) and Inkling 2 Mini (56.4). Alibaba's own coding table had it well ahead of Qwen3.8 27B, so the desktop measurement matters before ranking it. Others: Flash Next 59.7, Bonsai 2 27B 45.7, Laguna S 2.1 42.8, gpt-oss 120B 36.8, Ornith 9B 35.5, gpt-oss 20B 29.6. The page's date stamp was not shown this time.
- Ollama: newest release is still v0.40.22 (Dec 5); nothing new, so the cheat sheet is unchanged.
- Qwen-SVG (Qwen, Dec 10 announcement on X): a research approach that writes images, text and audio as code. No downloadable model, Ollama tag or license was found, so it is not added.

## 1.22.0 (2026-12-08)
- Refresh. Added Qwen4 35B-A3B (Alibaba, Dec 4; Apache 2.0 per articles; about 3.8B active; 37 GB GGUF tag for PCs, 35 GB NVFP4 default for Apple silicon; needs Ollama v0.40.21+). Of your machines only the Custom Build Desktop can hold it; speed there is unmeasured. Listed but not ranked, so no recommendation changed. Proposed for the coding-agent ranking after a measurement. License and release date flagged unconfirmed (Ollama's page not read).
- Ollama v0.40.21 (Dec 4) adds Qwen4; v0.40.22-rc0 (Dec 5) speeds Inkling 2 Mini on Metal and improves Qwen4 reasoning options. No CLI, install or environment changes, so the cheat sheet is unchanged.
- benchlm.ai Dec 6: Flash Next 60.3, Inkling 2 Mini 55.9, Qwen3.8 27B 53.6, Bonsai 2 27B 45.6, Laguna S 2.1 42.7, gpt-oss 120B 36.8, Ornith 9B 35.5, gpt-oss 20B 29.4, Gemma 4 12B 27.3. Qwen4 appears on that list but its score was not read.
- Model count 65 to 66; tests updated.

## 1.21.3 (2026-12-06)
- Added the 16-inch 2019 MacBook Pro (6-core Intel Core i7, 16 GB DDR4-2667, Intel UHD 630, macOS Tahoe 26.7.3; reinstalled Dec 5, previously ran Omarchy) as a machine. Ollama's macOS page says Intel Macs run CPU only, so it is treated like the Beelink: models run on the CPU, with an estimated 42.7 GB/s of memory bandwidth (dual-channel DDR4-2667, unverified). The page's picks for it are small models (Phi-4-mini for chat and reasoning, Qwen2.5-Coder 7B for code at about 5 tok/s estimated, Granite 4 3B for agents); gpt-oss 20B does not fit in its usable memory. Estimates only; no measurement yet.
- Machine count 7 to 8; tests updated. No model changes.

## 1.21.2 (2026-12-04)
- Mid-week check. No models added or removed; no recommendation changed.
- Ollama v0.40.20 was finalized on Dec 3 (release candidates Dec 2 and 3). Per Releasebot: new library models MedGemma 2 (Google, health) and Molmo 3 (Ai2, vision-language, 4B and 8B; Apple silicon only for now, so your MacBook Air could run it). `ollama launch claude` now fixes local model context limits, and `ollama show` can list more than one license. No install or environment-variable changes, so the cheat sheet is unchanged.
- Not added: Molmo 3 and MedGemma 2. Their Ollama pages could not be read (license, size, context unconfirmed), and MedGemma 2 would need a new health category, which needs your approval. Revisit once a page can be read.
- benchlm.ai Dec 3 (unchanged from yesterday's refresh) also places Nemotron 3.5 Super VL 120B at 45.6 and Muse Glimmer 30B at 45.2; neither is added (no Ollama page read).

## 1.21.1 (2026-12-03)
- Refresh. No models added or removed; no recommendation changed (no ranked list was touched).
- benchlm.ai ranking of Dec 3 replaces Nov 23: Flash Next 60.3, Inkling 2 Mini 55.4, Qwen3.8 27B 53.6, Bonsai 2 27B 45.6, Laguna S 2.1 42.7, gpt-oss 120B 36.8, Ornith 9B 35.5, gpt-oss 20B 29.6, Gemma 4 12B 27.3. Every tracked model dipped slightly and the order is unchanged. MiMo V2.6 9B is still unranked there.
- Ollama v0.40.20 (Nov 28) is the newest release found. v0.40.19 and v0.40.20 are speed and memory fixes (Inkling 2 Mini, Apple MLX, llama-server updates). No new library models and no CLI, install or environment changes, so the cheat sheet is unchanged.
- Amazon Ergo (released Dec 1; 1.1T total, 55B active, 626 GB at its smallest) not added: no Ollama tag, and no machine here can hold it.
- Still not added, pending an Ollama page: Muse Glimmer 30B, Nemotron 3.5 Super VL 120B.
- No Ollama page could be read for any new model this time (only releases and rankings), so new Ollama-only releases after Nov 28 could be missed.

## 1.21.0 (2026-11-26)
- Refresh. Added Laguna S 2.1 118B-A8B (poolside; tools and thinking; Ollama page lists OpenMDW-1.1 and a 96 GB default file, the readme says 75 GB). Of your machines only the Custom Build Desktop (128 GB RAM) could hold it; speed there is unmeasured. Listed but not ranked, so no recommendation changed.
- benchlm.ai Nov 23 ranking replaces Nov 21: Flash Next 60.5 (was 60.4), others unchanged for models listed here (Inkling 2 Mini 56, Qwen3.8 27B 54.1, Bonsai 2 27B 45.8, gpt-oss 120B 37.3, Ornith 9B 35.6, gpt-oss 20B 30.2, Gemma 4 12B 27).
- Ollama: v0.40.18 (Nov 24) is still the newest release found; no changes to the cheat sheet's commands.
- Candidates seen but not added: Muse Glimmer 30B (Meta, Apache 2.0, dense; Ollama support was only promised, no Ollama page read), Nemotron 3.5 Super VL 120B (no Ollama page read). Both need an Ollama tag and a read of its page first.
- Model count 64 to 65.

## 1.20.0 (2026-11-26)
- Added Inkling 2 Mini (Thinking Machines Lab, 26.4B total, about 5.4B effective per token, about 20 GB, 1M context). Ollama v0.40.18 (Nov 24) runs it on Windows and Linux; v0.40.17 had Apple silicon only. Ollama says it fits 32 GB of unified memory or VRAM or more, so of your machines only the Custom Build Desktop (11 GB VRAM + 128 GB RAM, split between GPU and CPU) could run it, and its speed there is unmeasured. The 24 GB MacBook Air and 16 GB Acer are below Ollama's floor.
- It is listed but not ranked: no task's `ranked` list changed, so no recommendation changed. Proposed for approval after a measurement on the desktop (coding agent first). Benchmark scores are the maker's own; benchlm.ai's Nov 21 ranking has it third of 36.
- License is shown as unconfirmed (Apache 2.0 plus an acceptable-use policy per articles; Ollama's page does not state one and no maker page was read). Release date likewise.
- Model count 63 to 64; tests updated.

## 1.19.2 (2026-11-22)
- Refresh. No models added or removed; no recommendation changed (before/after snapshots of every machine and task match).
- benchlm.ai ranking of Nov 21 replaces Nov 13: Flash Next 60.4 (was 54.06), Qwen3.8 27B 54.1, Bonsai 2 27B 45.8 (was 51.66, gap to Qwen3.8 27B widening), Ornith 1.5 9B 35.6 (was 32.5), gpt-oss 120B 37.3 (was 31.93), gpt-oss 20B 30.2, Gemma 4 12B 27 (was 34.11). Notes updated; these are third-party aggregate scores that swing between runs.
- Ollama v0.40.17 (Nov 21) checked. It adds Inkling 2 Mini (Thinking Machines Lab, 26.4B total / 3.4B active, about 20 GB), but only for Apple silicon with 32 GB or more, so it fits none of the listed machines through Ollama. Not added; revisit when Ollama supports PCs and an independent benchmark exists. Its coding scores are the maker's own.
- No changes found to the cheat sheet's commands.

## 1.19.1 (2026-11-21)
- Measured speed for the Custom Build Desktop running gpt-oss:20b: 34.54 tokens/s (649-token answer, 34%/66% CPU/GPU, context 4096). The page estimated about 21. Recorded as `measured` (34.5) and in `calibration.md`.
- With the Acer's measurement (20.87 vs 9.1), both machines run this partly-on-CPU model faster than the formula says. The formula is unchanged; a proposed adjustment is waiting for approval.

## 1.19.0 (2026-11-14)
- New "Ollama cheat sheet (add, remove, update, check)" section, from `ollama.json`: pull, run, launch, ls, ps, show, stop, rm, cp, updating Ollama and models, create, environment variables (context length, keep alive, host, model folder) and how to set them on each OS, logs, speed and disk checks. Each row says whether it comes from Ollama's own docs or a third-party guide, with a link. The build checks every row has a source.
- Third-party only (not on Ollama's CLI page): `ollama show`, `ollama cp`, `--verbose`, updating a model by pulling it again, disk-use commands. The official CLI page also does not say how to update Ollama or models; the FAQ covers updating Ollama.

## 1.18.0 (2026-11-13) refresh and a model change log
- New: a "Models added and removed" section on the page, built from the `log` in `models.json` (date, added or removed, model, optional note). Rebuilt from the git history: 25 models were added between 2026-10-24 and 2026-11-06, none removed. The build now fails if a listed model has no entry. `REFRESH.md` has a step for keeping it.
- No models added or removed in this refresh. Checked: Ollama 0.40.17-rc0 (Nov 10, no new models; Vulkan mmap, concurrent MLX generation, llama.cpp update); benchlm's Nov 13 ranking of 37 Ollama models; a November roundup of open releases (csuite.so, updated Nov 12).
- Considered and not added (inclusion rule): GLM-4.7-Flash (19 GB, 198K context, Ollama page states no license, last updated 5 months ago; benchlm 38.74, below Qwen3.8 27B), LFM2.5 24B-A2B (15 GB, LFM Open License v1.0, tools and thinking; benchlm 34.44, below gpt-oss 20B at 36.88), Muse Glimmer 30B (Meta, Apache-2.0, Aug 10; 18 GB class, benchlm 32.2), Qwen3.5-122B-A10B (81 GB), Ornith-1.5-397B (242 GB), Kimi K3.1 Pro (cloud tag only). Ripple Preview was already ruled out on Nov 10.
- benchlm scores updated in notes: Qwen3.8 27B 54.06 and Flash Next 54.06 (tied), Bonsai 2 27B 51.66, Ornith 1.5 9B 32.5 (Gemma 4 12B now scores higher at 34.11), gpt-oss 120B 31.93 (still 21st).
- Not verified: why gpt-oss 120B's benchlm score dropped; Ripple Preview and Muse Glimmer Ollama sizes.

## 1.17.6 (2026-11-10)
- Correction: the 9.86 tokens/s recorded in 1.17.5 was the first prompt after loading the model, which is slow. A second prompt measured 20.87 tokens/s, so the Acer's measured speed for gpt-oss:20b is now 20.9 (the page's estimate, 9.1, was about 2.3 times too low for this partly-on-GPU case). `calibration.md` now says to record the second run.

## 1.17.5 (2026-11-10)
- First real speed measurement: Acer Nitro Laptop running gpt-oss:20b generates 9.86 tokens/s (`ollama run --verbose`, 71%/29% CPU/GPU, 14 GB, context 4096). The page estimated 9.1. Recorded as `measured` (9.9) and in `calibration.md`.

## 1.17.4 (2026-11-10)
- "This computer will run all the time" now explains why: Windows restarts itself for updates, and Ollama on Windows starts at sign-in rather than boot, so the service can go down; Windows also idles at about 3.5 to 4 GB RAM versus under 0.5 GB for headless Linux (one review). Added how to expose Ollama to other computers (OLLAMA_HOST).
- Power use checked: no reliable evidence either way (forum readings go both ways and trace to drivers), so the page says it is not a reason.
- Sources: Microsoft Learn (restarts, active hours), Ollama FAQ, two forum threads.

## 1.17.3 (2026-11-10) refresh
- No new models added. Ollama 0.40.16 (Nov 9) read: adds Ripple Preview, uses about 27 GiB less memory for Qwen3.8 Flash Next on Apple silicon, Windows on ARM CUDA 13.5, a llama.cpp update, and Claude Code routing fixes in `ollama launch`. No change to the steps.
- Not added: Ripple Preview (Ricursive Intelligence, 65B dense, Apache-2.0, 38.8 GB default tag; the vendor claims 80.52 on Terminal-Bench 2.1; Ollama's page lists a 2M context against the maker's 1M). Dense, so on the 128 GB desktop it would run at about 1 token/s; it fits no other machine here. LongCat-2.5 (MIT, 1.6T total, 48B active) needs rack-scale hardware.
- benchlm's Nov 10 ranking: order of the models we track is unchanged apart from Qwen3.6-27B and Qwen3.5-27B swapping places; notes updated. gpt-oss 120B's score fell from 40.74 to 32.09 in three days (cause not found); noted on the model.
- Recommendations: none changed.

## 1.17.2 (2026-11-08) refresh
- No new models added. Ollama 0.40.15 final (Nov 6) re-read: nothing beyond what 1.17.0 covered, plus Kimi Code CLI in `ollama launch`. The Nov 7 ranking at benchlm.ai was re-read; the order of the models we track is unchanged and scores moved by under 1 point (notes updated: Qwen3.8 27B 54.62, Bonsai 2 27B 53.77, Flash Next 55.87, Ornith 9B 33.66). MiMo V2.6 9B is not on benchlm's list; its Ollama page was read on Nov 6.
- Seen and not added: Ripple-65B Preview (Apache-2.0, 65B dense, Nov 4; no Ollama build found), Kimi K3.1 Pro (2.8T; rack-scale hardware), Inkling 2 Small (not public yet). A third decision-model family (Celeris-1.1 Decision) now sits beside the d3 and AutoTrust models.
- Recommendations: none changed.

## 1.17.1 (2026-11-06)
- Added Qwen 3.8 Flash Next 125B in Unsloth's 3-bit file (89.5 GB; 125B mixture-of-experts, about 6B active; Qwen Community License 1.0). It was on benchlm's list but not in this one because the Ollama library tag is a 105 GB Apple-only build and the 4-bit file is too large for any machine here. Unsloth's Dynamic v3.1 files (Nov 4, 66 to 111 GB) make a 3-bit version possible on the desktop's 128 GB. Page estimate for the desktop: partly in RAM, about 5 tokens/s, against about 44 for Bonsai 2 27B and 4.5 for Qwen 3.8 27B. Quality: benchlm 56.12 vs 54.55 (Qwen 3.8 27B) and 54.0 (Bonsai), before quantization costs (Unsloth reports 88% top-answer match at 3-bit). Not ranked; no recommendation changed.

## 1.17.0 (2026-11-06) refresh
- Added Ornith 1.5 9B (DeepReinforce, built on Qwen3.5 9B, MIT per two articles since Ollama's page names no maker or license; maker-claimed 70.6 on SWE-bench Verified) and MiMo V2.6 9B (Xiaomi, MIT, 256K context, vision, tools, thinking, added to Ollama in 0.40.15; no benchmark read).
- Finance task: Qwen 3.8 27B's 48.6% is now cited to benchlm's Finance Agent v2 table (verified 2026-10-29) instead of a vendor summary. In November the benchmark moved to v2.1, whose scores are not comparable; no v2.1 score for Qwen 3.8 27B was found.
- Ollama 0.40.15 (2026-11-03) reviewed: MiMo V2.6 9B, AutoTrust decision models, YaRN long context for Qwen3 and Qwen3.5, launcher changes. No change to the steps.
- Recommendations: none changed (49 machine-task pairs compared). Proposals awaiting approval: rank Bonsai 2 27B (benchlm Nov 5: 54.0 vs Qwen 3.8 27B 54.55), Ornith 1.5 9B and MiMo V2.6 9B for coding agent and automations; a Decision category for the AutoTrust and d3 models.

## 1.16.0 (2026-11-04)
- New task: Financial analysis (filings, statements, numbers), with the approach written as steps: give clean labeled text and units, make the model quote its source for every figure, have it write the math as code instead of calculating, check each figure against the source line, and treat modeling and judgement as a draft. Each step is tied to a source (Finance Agent v2 via sec-api.io, an ACL 2024 paper on financial table math, finextract's 10-K test, a vendor blog).
- Ranking is editorial where no finance score was found, and the page says so. Qwen 3.8 27B leads on the one public benchmark found (48.6%, a vendor's summary of Vals AI's leaderboard); the better-scoring open models there need multi-GPU servers and are not listed. Minimum speed for this task is 4 tokens/s because accuracy matters more than speed.
- Tasks can now list evidence links and a checked date (shown under "More detail").
- Not added: Ling 3.0 Flash Fin and Fin-R1 7B (no Ollama tag or license/weights found); Bonsai 2 27B still awaits ranking approval.

## 1.15.0 (2026-11-04) refresh
- Added Bonsai 2 27B (ternary, PrismML, Apache-2.0 plus Qwen terms; Ollama tag bonsai-2:27b, 8.3 GB). Maker claims 98.2% of full-precision Qwen3.8 27B on its own suite; benchlm.ai's Oct 29 ranking has it level with Qwen3.8 27B. Release date not found. Needs Ollama 0.40.6 or later; stock LM Studio may not load it.
- Ollama 0.40.14 reviewed (no model, speech or platform changes). Download sizes of Qwen3.8 27B, Gemma 4 31B, Granite 4.2 8B and LFM3 1.7B matched benchlm's Oct 28 reading of Ollama's library.
- Recommendations: none changed (the new model is not yet ranked). Proposal awaiting approval: rank Bonsai 2 27B for coding agent, chat, reasoning and vision. By the page's estimate it fits entirely in the desktop's 11 GB card (about 44 tok/s, against 4.5 for Qwen3.8 27B with offload), and runs on the Acer (about 7) and MacBook Air (about 7) where Qwen3.8 27B does not fit. The speed estimate assumes ordinary kernels and is unverified for ternary weights.
- Not added: Ornith-1.5 9B (Ollama's page states no license or maker). Not covered: Mistral Large 4 and DeepSeek V4.1 Flash (too large to run locally).

## 1.14.0 (2026-10-31)
- New collapsible "Get more from it: memory and context files" under each tool: six general tips for small local models, plus for opencode, Hermes, Aider, Cline and Continue the file names and locations, notes and a copyable example file, with sources. Other tools say they have not been looked up yet.
- Aider's entry comes from a community guide and Continue's from a docs mirror (the official pages could not be fetched); both are labeled on the page. The advice to start Cline with two Memory Bank files, and the "short specific lines" tip, are this page's rules of thumb, and say so.

## 1.13.0 (2026-10-30) monthly refresh
- Added LFM3 1.7B (text, 256K context, tools) and LFM3-Audio 2B (speech: Ollama's page lists speech to text, text to speech and translation; its release notes confirm text to speech on Linux and Windows from 0.40.13). Both are Liquid AI under the LFM Open License v1.0; release dates are unconfirmed (Ollama added them 2026-10-27).
- opencode: Ollama now offers `ollama launch opencode` (note added; manual steps unchanged). Hermes: added the `hermes setup` wizard option. Hermes and opencode docs re-read 2026-10-30; the other tools' docs could not be fetched this session, so their `checked` dates stay at 2026-10-24.
- Not added: Mistral Large 4 (open weights since 2026-10-29, about 1T parameters with 52B active; on Ollama it is a cloud model, and it needs multiple data-center GPUs), the d3 decision models (a new category, proposal below), Laguna XS.2.1 (Ollama's page names no maker). Proposals awaiting approval: a Decision category for d3 (Apache-2.0, 2B to 27B); LFM3 1.7B as a phone and low-RAM chat candidate.

## 1.12.0 (2026-10-26)
- Five models from PocketPal's built-in list added to the data (SmolLM3 3B, LFM2 2.6B, Qwen3 1.7B, LFM2.5 1.2B, Gemma 3 1B), with makers, licenses and sources read from their cards where available. Phone recommendations (chat, reasoning) now prefer these, so the pick can be downloaded with one tap; Phi-4-mini stays as a stronger option that needs the Hugging Face route. The phone ranking is editorial: no benchmark compares these on the Pixel.

## 1.11.1 (2026-10-26)
- Phone: the page now says when the recommended model is not in PocketPal's built-in list (it needs the + button and a Hugging Face search) and lists the models that are built in. The list was read from the app on the owner's phone, so it may differ by version.

## 1.11.0 (2026-10-26)
- New machine: Pixel 9a (phone, 8 GB, Tensor G4). Phones run models in an app, not Ollama, so the page shows a phone path instead of the Ollama steps and OS advice.
- New tool: PocketPal AI (Android and iPhone, MIT). Offered for the chat and reasoning tasks; tasks that only have computer tools say so on a phone.
- The memory and speed numbers for the phone (3.5 GB kept for Android, 51 GB/s) are rough guesses and the page labels the speed as an upper bound until measured with the app's Benchmark.

## 1.10.0 (2026-10-26)
- "Which operating system?" advice under Connect a tool, per machine, task and tool: stay on macOS / Linux / Windows, or consider Linux. Uses the page's fit model to say whether a lighter OS would change the recommended model, plus reported speed gaps, WSL2 cost, graphics-memory and RAM overhead, Ollama's NVIDIA/AMD support by OS, and tool notes (opencode recommends WSL; Hermes runs natively on Windows). An "always-on server" toggle tips Windows machines toward Linux. Evidence and sources in `os.json`; weak evidence is labeled as such.

## 1.9.0 (2026-10-26)
- "Your stack" diagram under Connect a tool: You > Tool > Engine > Settings > Model > Hardware for the selected machine, task and tool, with the address the tool uses. A checkbox shows the two-computer version (tool on one computer, model on another) with the network address and the OLLAMA_HOST note. LM Studio shows its own engine and port. Each tool in `clients.json` now has `address` and `engine`.

## 1.8.0 (2026-10-26)
- Tutorials under each tool's setup steps (collapsed): first task, example prompts with copy buttons, a walkthrough, keys and commands, and what to watch out for. Written for opencode, Aider, Cline, Continue, Hermes Agent and Open WebUI from each tool's own docs; LM Studio, Goose and AnythingLLM have none yet because their usage docs were not read.
- Screenshot slots: a real screenshot placed in `screens/` with the name a step expects is embedded in the page. None are included: they cannot be captured from the build environment and the page does not fake them.

## 1.7.0 (2026-10-26)
- New "Speech" category and two models: Phonon (Gradium, text to speech, the speech feature in Ollama's Oct 24 blog post, v0.40.11; macOS on Apple silicon for now, Windows/Linux "coming soon"; English is Apache-2.0, the 40M language models are CC BY-NC noncommercial) and Granite 4.1 Speech 2B (IBM, speech to text; a community upload on Ollama, not an official library model).
- Gemma 4 E2B/E4B/12B notes: Google says they can transcribe speech (30 second clips) but Ollama's audio input support is not confirmed.
- No speech task or recommendation yet: Ollama has not documented a speech-to-text feature of its own (checked 2026-10-26).

## 1.6.0 (2026-10-24)
- Code help as I type: re-checked against Continue's docs. Qwen2.5-Coder 7B and 1.5B (new in the list) now lead; Phi-4 mini and DeepSeek-Coder-V2 removed from this task (not confirmed for autocomplete); large models noted as no real gain.
- Code agent: Qwen 3.8 27B ranked first (applied when you asked for the list of improvements).
- Add-your-own-machine form (browser only), export/import, remove. RAM bandwidth can be worked out from speed and channels.
- Measured speeds (`measured` in `machines.json`) override estimates; `calibration.md` explains how to collect them.
- Page loads newer `data.json` from GitHub when available (falls back silently).
- New comparison table: chat vs reasoning vs documents. "Short by about N GB" lines for models that don't fit. "Sources last read" per model. Filter to hide unconfirmed models.
- `build.py --public`, MIT `LICENSE`, estimates disclaimer. External links must be https.

## 1.5.0 (2026-10-24) - monthly refresh
- Added Qwen 3.8 27B (Aug 14, 2026, Apache 2.0, 18 GB), Flint 40B (Recursive, Apache 2.0, MoE) and Nemotron 3.5 Bolt E4B (NVIDIA, OpenMDW license). None of them is ranked in `tasks.json` yet: ranking proposals are in the pull request.
- Confirmed from Ollama's pages: Gemma 3 license; Mistral 7B license and date (v0.3, May 22, 2024); DeepSeek-R1 license (MIT) and that Ollama's 8b tag is the May 2025 "0528" update. Corrected sizes/context for Gemma 3, Phi-4 mini, Qwen3 8B, Llama 3.1 8B.
- Could not confirm on Ollama's pages (their pages do not name licenses): Phi-4, Phi-4 mini, Qwen3, Qwen 3.5, Llama 3.1.

## 1.4.1 (2026-10-24)
- "Code help as I type" now says it needs an editor that supports extensions (Continue: VS Code and JetBrains).

## 1.4.0 (2026-10-24)
- Added tool setups: LM Studio (alternative to Ollama), Goose, AnythingLLM. Jan skipped: docs gave no usable setup details.

## 1.3.0 (2026-10-24)
- Added Hermes Agent (64K context step, remote-Ollama note). The chosen tool is remembered per task in the browser.

## 1.2.0 (2026-10-24)
- New "Connect a tool" section with verified steps and configs for Open WebUI, Continue, Cline, opencode, Aider, filled in with the recommended model's tag and a context size per task.
- "How the pieces fit together" explainer (engine, model, settings, tool).

## 1.1.0 (2026-10-24)
- Version and build date shown on the page; each source shows a "checked" date.
- Yellow banner when data is more than 30 days old; `freshness.py` report.

## 1.0.0 (2026-10-24)
- Models: maker, release date, license and Ollama page shown in the table and in an "About this model" box. Added Devstral Small 2 and Gemma 4 12B; relabeled the original Devstral; confirmed Gemma 4 and EmbeddingGemma 2 licenses; added caveats for Bonsai 2.
- Earlier work on the same day: model matrix, six machines, task-first recommendations, plain-language verdicts, coding comparison table, CPU-only and Apple-silicon handling, OS-specific install steps.

Release dates for 32 of 46 models and licenses for 22 are still unconfirmed (marked `?` on the page).
