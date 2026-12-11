# Qwen4-35B-A3B on 2× NVIDIA DGX Spark (DP=2, Direct 400G ConnectX-7)

<p align="center">
  <img src="assets/qwen4-2x-spark-retina-card.png" alt="Qwen4-35B-A3B on 2x NVIDIA DGX Spark (DP=2) — 86.41/100 OpenLLMs Intelligence Index v1, 128 streams, 2,134.5 tok/s full SLO PASS, 1,146.0 tok/s c=16, 16,711.9 tok/s 2x prefill, 7.46M lossless FP16 KV cells" width="100%" />
</p>

> **Wave 19 Release (`5f0b238d`, `cubit` v5 `0` excluded TUs, 99-file patch) — OpenLLMs Intelligence Index v1 (`1,108` items): `85.98 / 100` pure `d=1` (`0` empty / `0` cut / `0` leaks on `297 tok/s` `GPTQ-NVFP4 + Q8_0 PLE` w/ `89.00%` MMLU-Pro & `95.12%` HumanEval), `85.59 / 100` on Zero-4-Bit Official `BF16-HC + Q8_0-All` (`193 tok/s`), `85.32 / 100` on Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `72L`, `0` LoRAs, `174 tok/s` NVFP4, NEW `88.91%` IFEval record), and `86.77 / 100` with Parallel Best-of-3 (`97.56%` HumanEval, `96.67%` AIME 25+26, **`89.90%` GPQA Diamond**, `88.50%` MMLU-Pro, `83.98%` BFCL v3, `70.00%` / `66.67%` NVFP4 APPS, `5/5` `tool_audit` incl. Anthropic `/v1/messages`) — plus hard-measured `16,505.7 tok/s` 2× 32K (`16,711.9` 16K W18) cold prefill, **`2,131.7 tok/s` (`2,134.5` W18) full-capacity `c=128` concurrency (`p95 = 1.84–1.90s`, ALL 9/9 FULL SLO PASS `c=1..128`, `1,994.8` @ `c=64`, `758.4` @ `c=8`, `0` errors)**, `1M` lossless FP16 KV per Spark (`7.46M` cells, `+0 MiB` swap), `2,992/2,992` E2E + `28/28` CUDA parity + `102 / 102` programmatic intelligence, and zero-downtime rolling Dreaming across 2× NVIDIA DGX Sparks (`256 GB`, `546 GB/s`).**

- **OpenLLMs Intelligence Index v1 (`1,108` items, `effort=xhigh`, `--reasoning-budget-tokens 65536 --answer-room 4096`) & `5 / 5` `tool_audit.py`:**
  - **Zero-4-Bit Official Alibaba `BF16-HC + Q8_0-All` (`58.1 GiB`, `basalt.spark_dp1_opt`, `193 tok/s` struct, `4,084 tok/s` `pp16k`, `524K` FP16 KV):** **`85.59 / 100` pure `d=1`** (`0` empty / `0` truncated / `0` leaks across `4.64M` tokens: `88.50%` MMLU-Pro, `83.98%` BFCL v3, `95.00%` AIME 25+26, `94.51%` HumanEval, `87.47%` IFEval, `86.36%` GPQA, `63.33%` APPS) and **`86.77 / 100`** (`+0.96` vs. Mac Studio M5 Ultra `T=3`) with `qwen4-35b-a3b-best3` on verifiable reasoning (`97.56%` HumanEval, `96.67%` `58/60` AIME 25+26, **`89.90%` GPQA Diamond** `+3.54 pp` over `d=1`; honest note: `APPS -best3` `56.67%` & `MMLU -best3` `87.50%`, `0/0/0`).
  - **Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `72L`, `0` LoRAs, `0 MiB` extra base weights, `22.81 MiB` adapter) inside Basalt:** **`85.32 / 100`** pure `T=3` (`0/0/0` across `1,108` items, `102.9+ tok/s` Q8-All / **`174 tok/s`** NVFP4, `+11.1%` faster `80 tok/s` conv, `4,778` `pp16k`, `77/77` FP64 parity tests PASS, `0.000000` `spec0 == dflash2`, `5/5` `tool_audit`), setting a **new Qwen4-35B-A3B record on IFEval (`88.91%`, `+1.44 pp` vs. `d=1`; Wave 19 `87.11% ± 2.51%` within 1 SE)** and lifting **GPQA Diamond (`87.37%`, `+1.01 pp` vs. `d=1`)**.
  - **`GPTQ-NVFP4 + Q8_0 PLE` (`41.57 GiB`, `297 tok/s` struct, `9,361 tok/s` INT8 / `9,254 tok/s` FP16 `pp16k`, `1M` FP16 KV):** **`85.98 / 100` pure `d=1`** in Wave 19 (`0/0/0` leaks/empty/cut across all `1,108` items: **`95.12%` HumanEval-164**, **`89.00%` MMLU-Pro**, **`93.33%` AIME 25+26**, **`86.87%` GPQA Diamond**, **`87.68%` IFEval**, **`83.20%` BFCL v3 `-auto`**, **`66.67%` APPS-Competition**; `86.02 / 100` W18 w/ `70.00%` APPS & `+best3` HumanEval).
- **`102 / 102 (100.00%)`** verified programmatic intelligence (`51/51` core via `-loop`, `30/30` extended hard gauntlet via `-max`, `21/21` `16K→1M` lossless FP16 KV needles) with zero-exec Python AST static verification & 256-stream HTTP keep-alive pooling in `qwen4_router.py` (`16/16` unit tests PASS)
- **Includes the Full 99-File Wave 19 Lossless GB10 Patch (`patches/basalt-gb10-dp1-opt.patch`, `5f0b238d`, `2,992/2,992` E2E parity + `28/28` dual-build CUDA unit parity PASS, `0` excluded `cubit` v5 TUs):**
  - Per-Spark single-stream speeds upgraded to **`297 ± 0 tok/s`** struct (`+32.3%`), **`138 ± 1 tok/s`** JSON grammar (`+38.8%`), **`106 ± 2 tok/s`** prose, **`9,361 tok/s`** INT8 / **`9,254 tok/s`** lossless FP16 `pp16384` (`+47.6%` / `+45.9%`), **`8,643 tok/s`** `pp65536` (`+45.6%`), **`579.0 tok/s`** at `c=8` per Spark (`+61.2%` over Flux v1.3.0), **`1,096.1 tok/s`** at `c=64` per Spark (FULL SLO PASS, `0` post-startup graph captures!), **`174 tok/s`** NVFP4 Looped `T=3`, **`193 tok/s`** Zero-4-Bit `Official-Q8All`, hybrid 1D TMA Bulk MoE, zero-spill `UQ=16` QSA, `36.5 KiB` 2-CTA/SM bitwise FP16 `attn_chunk_v2`, zero-spill streaming GDN, forced-keep in-place & async GDN batch commit overlap (`cm_`/`cs_` race-free), `32 KiB` static-SMEM BF16 TC Split-K, fused `i8row` shared-expert `gate+up`, `combine4` `float4` `__ldcs` PDL, sparse tail-pass trim, 0-stall graph scheduler, **Native CUDA `Looped-Qwen4 v2.2`**, standalone zero-loan Vision arena (`0.69s`), OpenAI `/v1/completions` integer token-ID prompt support, and the `fence.proxy.async.shared::cta;` Blackwell TMA fix.
- **Hard-Measured `2×` Linear Scaling (`DP=2`, Wave 19 `5f0b238d`, ALL 9/9 FULL SLO PASS `c=1..128`!):**
  - **Concurrency (`1M` FP16 KV/Spark):** `c=8` **`758.4 tok/s`** (`117.9` dec/stream, **`0.28s`** p95), `c=16` **`1,135.5 tok/s`** (`89.3` dec/stream, **`0.47s`** p95 — `+42.4%` vs `v2`!), `c=32` **`1,470.8 tok/s`** (`59.0` dec, **`0.81s`** p95 — `+53.6%`!), `c=64` **`1,994.8 tok/s`** (`38.8` dec, **`1.24s`** p95 — `+76.4%`!), `c=96` **`2,001.6 tok/s`** (`24.9` dec, **`1.77s`** p95), and **`c=128` max slots FULL SLO PASS at `2,124.3–2,131.7 tok/s`** (`2,134.5` W18, `16.65` wall / **`19.86` dec/stream** = `2,542 tok/s` pure decode, **`1.84–1.90s` p95 TTFT** — **`+81.5%` vs `v2` `1,174.4`, beating prior 4× baseline `2,094.9` on just 2 Sparks!!**).
  - **2× Parallel Cold Prefill (`2/2` needle recall at every rung):** **`16,373.2 tok/s`** (`16K`, `2.06s`; `16,711.9` W18), **`16,505.7 tok/s`** (`32K`, `4.09s`, **`+35.2%`**), **`16,256.3 tok/s`** (`64K`, `8.32s`, **`+38.7%`**), **`14,763.4 tok/s`** (`128K`, `18.34s`, **`+34.0%`**).
  - **128-World Mega `voxel-race` (`--thinking low`, `qwen4_router.py`, 1080p60):** **`128/128` worlds OK (`0` errors, `1,676.26s`, `0` post-startup graph captures)** at **`2,755.8 tok/s` peak aggregate** & **`979.1 tok/s` sustained avg (`1.97×` vs `DP=1` 64w)**, generating `1,641,282` output tokens (`6.28M` prompt, `654` tool requests, `4096×2304` `16×8` contact sheet).
- **Full `1,037,428`-token (`1M`) Lossless FP16 KV per Spark:** `2,819.9 tok/s` prefill, `53.9–60.4 tok/s` decode at 1M depth, `3/3` needles, `28.2 GiB` RAM free/Spark, `+0 MiB` swap (`--prefill auto:16384`)
- **Zero-Downtime Rolling Maintenance & Tier 3 Dreaming:** Drain 1 Spark while the peer continues serving at `193–297 tok/s`!

### Sibling DGX Spark Cluster Repositories
- **1× DGX Spark:** `128 GB` unified | **`273 GB/s`** | `64` max streams | **`1,096.1 tok/s`** `c=64` SLO PASS | **`9,361 tok/s`** pp16k (`9,254` FP16) | `64w` Mega `voxel-race` **`1,783.5` pk** — [Qwen4-35B-A3B-1x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-1x-DGX-Spark)
- **2× DGX Spark (`DP=2`, this repo):** `256 GB` unified | **`546 GB/s`** | `128` max streams | **`2,131.7 tok/s`** (`2,134.5` W18) `c=128` SLO PASS (`1.84–1.90s` p95!) | **`16,505.7 tok/s`** 2× 32K prefill | `128w` Mega `voxel-race` **`2,755.8` pk (`979.1` avg, `1.97×`)** — [Qwen4-35B-A3B-2x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-2x-DGX-Spark)
- **4× DGX Spark (`DP=4`):** `512 GB` unified | **`1,092 GB/s`** | `256` max streams | **`4,254.9 tok/s` `c=256` SLO PASS (`1.83s` p95!)** | **`32,892.8 tok/s` 4× 32K prefill** | `256w` Mega `voxel-race` **`5,343.0` pk (`1,836.7` avg, `3.69×`!)** — [Qwen4-35B-A3B-4x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-4x-DGX-Spark)

---

## Architecture: Why `DP=2` (Not `TP=2`) on 2× DGX Sparks

| Spec | 2× NVIDIA DGX Spark (`DP=2`) |
|---|---|
| **Unified Memory** | **256 GB** LPDDR5X-8533 (`2 × 128 GB`) |
| **Aggregate Bandwidth** | **546 GB/s** (`2 × 273 GB/s`) |
| **Interconnect** | Direct dual-200G (`400 Gb/s`) ConnectX-7 RoCEv2 (`16.8 µs` 4KB, `39.1 GB/s` busbw) |
| **Model Footprint per Spark** | `41.57 GiB` (`100%` of experts + `Q8_0` PLE resident per node) |
| **Free Unified RAM (Cluster)** | **`128.2 GiB`** (`7.46M` lossless FP16 KV cells, `1M` ctx per Spark) |
| **Max Concurrent Streams** | **`128`** (`64` per Spark) |

**No Tensor Parallel (`TP=2`) is needed** for `Qwen4-35B-A3B`:
1. The entire `Q8_0`-PLE GPTQ-NVFP4 pack (`41.57 GiB`) plus a full **`1M` lossless FP16 KV cache** fits comfortably on a single 128 GB Spark with **`10.6 GiB` RAM still free**.
2. `TP=2` adds `80` AllReduce barriers per token (`40` layers × `2` collectives) over ConnectX-7 and breaks Basalt's 8-token DFlash2 block-diffusion loop — cutting single-stream and multi-stream throughput dramatically.
3. **`DP=2` + Consistent-Hash KV-Prefix Routing (`qwen4_router.py`)** keeps zero cross-node decode hops, preserves full **`295.2 tok/s`** struct / **`193.1 tok/s`** code speed per stream, doubles concurrent capacity (**ALL 9/9 FULL SLO PASS from `c=1` through `c=128`**: `c=16` at **`1,146.0 tok/s`**, `c=64` at **`1,974.8 tok/s`**, `c=96` at **`2,007.9 tok/s`**, `c=128` max slots at **`2,134.5 tok/s` @ `1.89s` p95 TTFT!**), doubles cold prefill (**`16,711.9 tok/s`**), and supports **Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `166.6 tok/s`)**, **Opt-In Looping (`-loop` / `-max`)**, and **zero-downtime rolling Tier 3 Dreaming** (drain one Spark while the peer stays online).

---

## 2× DGX Spark Max Concurrent Streams (`c=1` → `c=128`, Hard Measured Wave 19 `5f0b238d`)

Measured via `bench/bench_concurrency.py` across 2× DGX Sparks over 200G ConnectX-7 running Wave 19 `basalt.spark_dp1_opt` (`SHA256: 5f0b238d`, `--max-context 1048576 --max-running 64 --kv fp16` per Spark, `max_tokens=256`, `0` post-startup graph captures):

| Concurrent Streams (`c`) | Completed | Aggregate tok/s (Wave 19 vs. `v2` / Baseline) | Per-Stream Wall | Per-Stream Decode | p50 TTFT | p95 TTFT | Burst SLO |
|---:|---:|---:|---:|---:|---:|---:|---|
| `1` | `1/1` | **`142.8 tok/s`** *(warm `178.6` wall / `205.4–216.2` dec)* | `142.8 tok/s` | **`216.2 tok/s`** | `0.61s` | `0.61s` | **PASS** |
| `4` | `4/4` | **`417.1 tok/s`** *(dec `154.6`)* | `104.3 tok/s` | **`154.6 tok/s`** | `0.41s` | `0.84s` | **PASS** |
| `8` | `8/8` | **`758.4 tok/s`** *(vs `636.5` / `581.3`)* | **`94.8 tok/s`** | **`117.9 tok/s`** | **`0.28s`** | **`0.28s`** | **PASS** |
| `16` | `16/16` | **`1,135.5 tok/s`** *(vs `797.2` / `720.2`, **`+42.4%`**)* | **`71.0 tok/s`** | **`89.3 tok/s`** | **`0.47s`** | **`0.47s`** | **PASS** |
| `32` | `32/32` | **`1,470.8 tok/s`** *(vs `957.5` / `903.5`, **`+53.6%`**)* | **`46.0 tok/s`** | **`59.0 tok/s`** | **`0.76s`** | **`0.81s`** | **PASS** |
| `64` | `64/64` | **`1,994.8 tok/s`** *(vs `1,130.8` / `970.5`, **`+76.4%`**)* | **`31.2 tok/s`** | **`38.8 tok/s`** | **`1.18s`** | **`1.24s`** | **PASS** |
| `96` | `96/96` | **`2,001.6 tok/s`** *(vs `1,175.2` / `1,048.2`, **`+70.3%`**)* | **`20.9 tok/s`** | **`24.9 tok/s`** | **`1.46s`** | **`1.77s`** | **PASS** |
| **`128` (Max Slots, 2× Back-to-Back)** | **`128/128`** | **`2,124.3–2,131.7 tok/s`** *(W18 `2,134.5`, vs `1,174.4`, **`+81.5%`**)* | **`16.7 tok/s`** | **`19.86 tok/s`** | **`1.73–1.78s`** | **`1.84–1.90s`** | **FULL SLO PASS (0 err)** |

---

## 2× Parallel Cold Prefill & 16K → 1M Lossless FP16 Context Ladder

### 2× Parallel Cold Prefill (`bench/bench_parallel_prefill.py`, Hard Measured Wave 19 `5f0b238d`)

| Context Rung | Total Prompt Tokens | Per-Spark Tokens | Wall Time | 2× Aggregate Cold Prefill (vs. Baseline) | Recall |
|---|---:|---:|---:|---:|---:|
| **16K** | `33,694` | `16,847` | **`2.06s`** | **`16,373.2 tok/s`** *(`16,711.9` W18, +33.6% vs `12,251`)* | **2/2 (100%)** |
| **32K** | `67,438` | `33,719` | **`4.09s`** | **`16,505.7 tok/s`** *(+35.2% vs `12,209`)* | **2/2 (100%)** |
| **64K** | `135,222` | `67,611` | **`8.32s`** | **`16,256.3 tok/s`** *(+38.7% vs `11,721`)* | **2/2 (100%)** |
| **128K** | `270,792` | `135,396` | **`18.34s`** | **`14,763.4 tok/s`** *(+34.0% vs `11,017`)* | **2/2 (100%)** |

### Single-Stream Doubling Context Ladder per Spark (`16K → 1M`, Lossless `--kv fp16`, `+0 MiB` Swap)

| Context Rung | Exact Prompt Tokens | Cold Prefill (`basalt.spark_dp1_opt`) | TTFT | Decode at Depth | Multi-Needle Recall | Free RAM/Spark | Swap Delta |
|---|---:|---:|---:|---:|---:|---:|---:|
| **16K** | `16,920` | **`8,105.4 tok/s`** (`9,038` eng) | `2.09s` | `86.2–96.4 tok/s` | **3/3** | `61.1 GiB` | **+0 MiB** |
| **32K** | `33,792` | **`7,905.1 tok/s`** (`8,615` eng) | `4.28s` | `101.4 tok/s` | **3/3** | `60.2 GiB` | **+0 MiB** |
| **64K** | `67,684` | **`7,786.8 tok/s`** (`8,463` eng) | `8.69s` | `83.0–86.1 tok/s` | **3/3** | `58.6 GiB` | **+0 MiB** |
| **128K** | `135,469` | **`7,099.6 tok/s`** | `19.08s` | `77.5 tok/s` | **3/3** | `55.6 GiB` | **+0 MiB** |
| **256K** | `271,719` | **`6,001.8 tok/s`** | `45.27s` | `74.3 tok/s` | **3/3** | `49.8 GiB` | **+0 MiB** |
| **512K** | `544,538` | **`4,626.4 tok/s`** | `117.70s` | `69.3 tok/s` | **3/3** | `38.4 GiB` | **+0 MiB** |
| **1M** | **`1,037,428`** | **`2,819.9 tok/s`** | `367.9s` | **`53.9–60.4 tok/s`** | **3/3** | **`28.2 GiB`** | **+0 MiB** |

---

## Quant Selection & 100.00% Intelligence (`102 / 102`)

We head-to-head tested 5 top quants/engines (all lossless `--kv fp16` / BF16):

| Contender | Pack Size | 51-Check (`d=1`) | 51-Check (`-loop`) | Hard 30 (`d=1`) | Hard 30 (`-max`) | Struct | Code 512 | pp16k | Free RAM/Spark |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **WINNER: GPTQ-NVFP4 + `Q8_0` PLE + `DFlash2` (`basalt.spark_dp1_opt` `5f0b238d`)** | **41.57 GiB** | **48–50/51** | **51/51 (100%)** | **25/30** | **30/30 (100%)** | **297.0** | **193.1** | **9,361** | **64.1 GiB** |
| `RadixArk` NVFP4 + `Q8_0` PLE + `DFlash2` | 41.57 GiB | 50/51 | 50/51 (98%) | 23/30 | — | 225.1 | 152.9 | 6,331 | 64.1 GiB |
| Full 8-Bit `UD-Q8_K_XL` + Spliced `DFlash2` + Vision | 57.10 GiB | 48/51 | — | 22/30 | — | 168.6 | 119.3 | 3,432 | 47.9 GiB |
| Stock GPTQ-NVFP4 + `IQ4_NL` PLE + `DFlash2` | 32.80 GiB | 49/51 | — | — | — | 225.8 | 160.8 | 6,426 | 54.9 GiB |
| Official `vLLM` `FP8` + Native MTP | 56.0 GiB | 48/51 | — | — | — | — | 45.5 | 3,120 (`27K`) | ~22 GiB KV |

**Verified Direct Dual-200G (`400 Gb/s`) ConnectX-7 RoCEv2 Link (`NCCL 2.31.2`):** `4KB`: **`16.8 µs`**, `64KB`: **`60.0 µs`**, `16MB`: **`858.1 µs`** (`19.55 GB/s` algbw / **`39.1 GB/s`** busbw).

---

## Opt-In Recurrent Looping, Auto Routing, Best-of-3 Consensus & Zero-Downtime Rolling Dreaming

The consistent-hash KV-prefix-aware OpenAI + Anthropic (`/v1/messages`) gateway (`router/qwen4_router.py`, **`5/5` `tool_audit.py` PASS**) routes matching system prompts deterministically to the same Spark (maximizing per-Spark KV checkpoint hits) while spilling over if one Spark has `>= 2` more active streams, and exposes:

- **`qwen4-35b-a3b` (`d=1`, default):** Zero-overhead passthrough (`295.2 tok/s` NVFP4 / `192.6 tok/s` Official `Q8_0`-All; `85.48–85.59 / 100` OpenLLMs IQ v1).
- **`qwen4-35b-a3b-auto` (task-adaptive):** Auto-routes tool calls to `effort=low, temp=0.0` (`82.42–83.98%` BFCL v3, `0` leaks) and hard Olympiad/proof prompts to `xhigh` (or optional `--loop-t3-backends`).
- **`qwen4-35b-a3b-loop` (`d=2`, fast loop):** KV-cache-hot Pass 2 on the exact same Spark (**`51/51 = 100.0%`** in `121.1s`, `236.8 tok/s` Pass-2 SSE).
- **`qwen4-35b-a3b-max` (`d=2`, max-IQ):** High-effort thinking on Pass 1 + Pass 2 with `>= 2048` token budget + AST verifier + truncation guard (**`102/102 = 100.00%`**).
- **`qwen4-35b-a3b-best3` (parallel Best-of-3):** Fans out 3 diverse samples (`0.45/0.65/0.85` thinking temps) across Sparks with unified `mcq:`/`num:` (`A–J` / `\boxed{...}` / `ANSWER:`) majority-vote short-circuit and AST-verified `16K`-capped synthesis (**`97.56%` HumanEval, `96.67%` AIME 25+26, `89.90%` GPQA Diamond, `86.77 / 100` IQ v1**).

**Nighttime Dreaming (`dreaming/qwen4_dream.py`):**
- **Tier 1 (0.0s downtime):** Consolidates daily traces and pre-warms hot prefixes across both Sparks.
- **Tier 2 (Default, 0.0s downtime):** Balances hot-prefix pins across `spark1`/`spark2`, atomically hot-reloads `qwen4_router.py`, runs DFlash2 speed canary, and audits GB10 `rtcsync` clock-latch safety.
- **Tier 3 (Opt-In, Zero-Downtime Rolling on `DP=2`):** Runs mandatory **51/51 intelligence gate** before promoting staged packs/adapters — on `DP=2`, drain 1 Spark while the peer serves traffic so updates incur **0.0s** user-visible downtime, with instant `qwen4_dream.py rollback`.

---

## Quickstart (2× DGX Spark `DP=2`)

```bash
# 1. Build patched GB10 lossless + 0-excluded-TU cubit v5 sm_121 Basalt (`5f0b238d`) & splice Q8_0 PLE (on both nodes, or rsync over ConnectX-7)
#    Automatically applies 99-file patches/basalt-gb10-dp1-opt.patch (adaptive 4+2+2 w8a8_vhead, bit-exact coalesced dense_sk, DFlash2 graphs, GDN split overlap)
./scripts/build_basalt_cubit.sh
python3 scripts/splice_ple_q8.py \
  --src ~/qwen4/models/basalt-jesdga/Qwen4-35B-A3B-NVFP4.basalt \
  --checkpoint ~/qwen4/models/qwen4-fp8 \
  --out ~/qwen4/models/spark-nvfp4-q8ple/Qwen4-35B-A3B-NVFP4-Q8PLE-Spark.basalt

# 2. Configure ConnectX-7 peers & launch 2x DP=2 cluster (1M FP16 KV, 128 max streams)
cp configs/spark_2x.env.example ~/qwen4/spark_2x.env
./scripts/start_2x_spark_dp2.sh                           # Default: NVFP4 + Q8_0 PLE
# Or Zero-4-Bit Official Alibaba BF16-HC + Q8_0-All (58.1 GiB, 85.59 pure d=1 / 86.41 best3):
# ./scripts/build_official_q8all_pack.sh && QWEN4_PACK=official-q8all ./scripts/start_2x_spark_dp2.sh
# Or Native CUDA Looped-Qwen4 v2.2 (T=3, 72L, 0 LoRAs, 88.91% IFEval record):
# QWEN4_PACK=official-q8all QWEN4_LOOP_ADAPTER=~/qwen4/models/looped-qwen4-v22/default_t3/loop_adapter_mlx.safetensors QWEN4_LOOP_T=3 ./scripts/start_2x_spark_dp2.sh

# 3. Verify & benchmark
python3 -m unittest discover -s tests -v
python3 bench/bench_concurrency.py --backends http://127.0.0.1:8091,http://10.20.0.12:8091 --levels 1,4,8,16,24,32,64,96,128
python3 bench/bench_parallel_prefill.py --backends http://127.0.0.1:8091,http://10.20.0.12:8091
python3 bench/bench_hard_intel_30.py --url http://127.0.0.1:8080/v1/chat/completions --model qwen4-35b-a3b-max
```

---

## Credits & Acknowledgments

- **[bonellisystems/openllms-bench](https://github.com/bonellisystems/openllms-bench)** — Standardized 1,108-item **OpenLLMs Intelligence Index v1** (`iq_standard.py`) and 5-test OpenAI + Anthropic `tool_audit.py` suite.
- **`sliderforthewin` & `jasontitus` (`Looped-Qwen4-35B-A3B` / `loopedqwen-next`)** — `Looped-Qwen4 v2.2` recurrent-depth `FourStreamWorkspaceEntry` + `GroupedCrossPassMixer` architecture and trained `default_t3` adapter weights (`22.81 MiB`, `0` LoRAs) ported to native CUDA Blackwell `sm_121a` inside Basalt (`loop_adapter.{hpp,cu}` + virtual-layer aliasing).
- **[jesdga95/basalt](https://github.com/jesdga95/basalt)** (`jesdga`) — Native Blackwell NVFP4/FP8 inference engine, GPTQ error-feedback `Qwen4-35B-A3B-NVFP4` pack, DFlash2 block-diffusion runtime, `reasoning_budget_tokens` server support, and `.basalt` pack tooling.
- **[TheApathy/flux-engine](https://github.com/TheApathy/flux-engine)** (`TheApathy`) — Native Blackwell GB10 inference engine (`#1` on Spark Model Bench `tp1-128gb`) benchmarked head-to-head on our DGX Spark hardware and direct inspiration for Blackwell `discard.global.L2` dead-buffer L2 eviction and GB10 prefill kernel design insights.
- **[enntity/sparkmodelbench](https://enntity.github.io/sparkmodelbench/?tier=tp1-128gb&model=Qwen4-35B-A3B)** (`Enntity`) — Open DGX Spark `tp1-128gb` leaderboard and telemetry referenced during engine evaluation.
- **Maxrio9 & Niklas Lenz (`Nipale-ai`)** — Community `q80p_2048` 4+4 bit-planar LM head screening and Patch 0009 top-K thresholding ideas that inspired our lossless adaptive `4+2+2` `w8a8_vhead` in `patches/basalt-gb10-dp1-opt.patch`.
- **[Blackwellboy](https://github.com/Blackwellboy)** — DGX Spark `Qwen4-35B-A3B` Basalt community benchmarking and tuning notes referenced on Spark Model Bench.
- **[JMNI-Labs](https://huggingface.co/JMNI-Labs/Qwen4-35B-A3B-NVFP4-Hybrid)** — `Qwen4-35B-A3B-NVFP4-Hybrid` checkpoint evaluated with Flux Engine on DGX Spark.
- **[RadixArk](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4)** — Open-source `DFlash2` speculative block-diffusion drafter weights and `Qwen4-35B-A3B-NVFP4` ModelOpt checkpoint evaluated head-to-head.
- **[kaushikvira](https://huggingface.co/kaushikvira/Qwen4-35B-A3B-nvfp4-basalt)** — Basalt conversion of `RadixArk/Qwen4-35B-A3B-NVFP4` evaluated head-to-head.
- **[samurai-hps](https://huggingface.co/samurai-hps/Qwen4-35B-A3B-UD-Q8_K_XL-Basalt) & [Unsloth](https://huggingface.co/unsloth)** — Full 8-bit `UD-Q8_K_XL` GGUF and Basalt conversion evaluated head-to-head.
- **[sudoingX/qwen4-35b-mtp](https://github.com/sudoingX/qwen4-35b-mtp)** — Community `llama.cpp` MTP speculative-decoding (`--spec-type draft-mtp`) serve recipe and probe findings reviewed during evaluation.
- **[kacper-daftcode/cubit](https://github.com/kacper-daftcode/cubit)** — Blackwell `sm_121a` SASS optimizer (`cubit` v5) used for our Wave 19 `basalt.spark_dp1_opt` build (`0` excluded TUs, `SHA256: 5f0b238d`).
- **[christopherowen](https://github.com/christopherowen)** — Early DGX Spark / ConnectX-7 community diagnostics and reference benchmarks.
- **Qwen Team (Alibaba Cloud)** — Official [`Qwen/Qwen4-35B-A3B-FP8`](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) weights and hybrid Gated DeltaNet + Qwen Sparse Attention + 20B PLE architecture.
