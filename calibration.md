# Speed calibration

The page's speeds are estimates from memory bandwidth. Real measurements make them trustworthy.

## How to measure (about 2 minutes per model)

1. Run the model with timing turned on:
   ```
   ollama run <tag> --verbose
   ```
2. Ask something that gives a long answer ("Explain how a bicycle works in 300 words").
3. When it finishes, Ollama prints stats. Note the **eval rate** (tokens/s). Ignore "prompt eval rate".
4. Add it to that machine in `machines.json`:
   ```json
   "measured": { "qwen3.8:27b": 14.2, "gpt-oss:20b": 31.5 }
   ```
   Keys are Ollama tags exactly as on the page. Then run `python3 build.py`. The page shows measured numbers as "14 (measured)" instead of "~14".

## Compare with the estimate

Record measured against estimated below. If estimates are consistently off by more than about 30 percent, tell Claude to adjust `EFF` / `MOE_EFF` in `src/template.html`.

| Machine | Model tag | Estimated tok/s | Measured tok/s | Date | Notes (ollama ps PROCESSOR) |
|---|---|---|---|---|---|
| Acer Nitro Laptop | gpt-oss:20b | 9.1 | 20.87 | 2026-11-10 | Second prompt in the same session (197 tokens, prompt eval 70.9 tok/s). `ollama ps` showed 71%/29% CPU/GPU, 14 GB, context 4096 (checked before this run). The first prompt after loading measured only 9.86 tok/s generation and 1.94 tok/s prompt eval, so always use the second run. The estimate was about 2.3 times too low. One data point: do not change `MOE_EFF` until more machines are measured. |
| Custom Build Desktop | gpt-oss:20b | 21 | 34.54 | 2026-11-21 | Long answer (649 tokens), model already loaded. `ollama ps` showed 14 GB, 34%/66% CPU/GPU, context 4096. A 31-token reply measured 41.51 tok/s but is too short to trust. The estimate was about 1.6 times too low. With the Acer (2.3 times too low) that is two machines more than 30 percent off in the same direction for a mixed GPU and CPU run of this model. |
| MacBook Air M2 (24 GB) | gpt-oss:20b | 12.5 | 20.83 | 2026-12-19 | First prompt of the session, but the model was already loaded (load duration 7 ms). Long answer (1,671 tokens, prompt eval 91 tok/s). `ollama ps` showed 12 GB, 100% GPU, context 65536, llama.cpp runner. The estimate was about 1.7 times too low, and this run was fully on the GPU, so the gap is not caused by CPU offload. With the Acer (2.3 times) and the desktop (1.6 times) that is three of three machines more than 30 percent too low for this model. Proposal only, not applied: raise `MOE_EFF` from 0.5 to about 0.85, which would fix the M2 and the desktop to within a few percent and leave the Acer about 1.35 times low. |
| MacBook Air M2 (24 GB) | qwen3.5:9b | 9.1 | 19.9 | 2026-12-19 | Two runs, 19.94 tok/s (9,743 tokens, 8 min) then 19.86 (25,727 tokens, 21 min), both with the model already loaded, so no sign of throttling on the fanless Air. `ollama ps`: 7.6 GB, 100% GPU, context 65536, **mlx** runner (gpt-oss used llamacpp). `ollama list` shows 7.6 GB for the Mac's default tag, not the 6.6 GB the page lists. 19.9 tok/s times 7.6 GB is about 150 GB/s, above the M2's 100 GB/s, so the mlx runner is doing something beyond reading all weights per token (speculative decoding, or part of the file not read per token); not determined. The estimate was about 2.2 times too low for a dense model, so the gap is not only a mixture-of-experts effect. Still unknown: whether PC runs of dense models are also low. A dense run on the desktop or Acer would show that. |

Run a prompt twice and record the second: the first one after loading is slow.

Useful first measurements: one model that fits fully in the Acer's 6 GB GPU, one that spills into RAM, one on the Threadripper box with the 2080 Ti, and one on the MacBook Air.
