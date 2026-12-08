# Qwen4-35B-A3B on 2× NVIDIA DGX Spark (DP=2, Direct 400G ConnectX-7)

<p align="center">
  <img src="assets/qwen4-2x-spark-retina-card.png" alt="Qwen4-35B-A3B on 2x NVIDIA DGX Spark (DP=2) — 86.27/100 OpenLLMs Intelligence Index v1, 128 streams, 1,063.9+ tok/s, 7.46M lossless FP16 KV cells" width="100%" />
</p>

> **OpenLLMs Intelligence Index v1 (`1,108` items): `85.59 / 100` pure `d=1` (`0` empty / `0` truncated / `0` leaks on Zero-4-Bit Official `BF16-HC + Q8_0-All`), `85.48`–`86.02 / 100` on `259.5 tok/s` `GPTQ-NVFP4 + Q8_0 PLE`, and `86.27 / 100` with Parallel Best-of-3 (`97.56%` HumanEval, `96.67%` AIME 25+26, `88.50%` MMLU-Pro, `83.98%` BFCL v3, `70.00%` APPS, `5/5` `tool_audit` incl. Anthropic `/v1/messages`) — plus `102 / 102` programmatic intelligence, `1M` lossless FP16 KV per Spark (`7.46M` cells, `+0 MiB` swap), up to `128` concurrent streams (`1,063.9+ tok/s`), and zero-downtime rolling Dreaming across 2× NVIDIA DGX Sparks (`256 GB`, `546 GB/s`).**

- **OpenLLMs Intelligence Index v1 (`1,108` items, `effort=xhigh`, `--reasoning-budget-tokens 65536 --answer-room 4096`) & `5 / 5` `tool_audit.py`:**
  - **Zero-4-Bit Official Alibaba `BF16-HC + Q8_0-All` (`58.1 GiB`, `basalt.q8opt`, `170.1 tok/s` struct, `524K` FP16 KV):** **`85.59 / 100` pure `d=1`** (`0` empty / `0` truncated / `0` leaks across `4.64M` tokens: `88.50%` MMLU-Pro, `83.98%` BFCL v3, `95.00%` AIME 25+26, `94.51%` HumanEval, `87.47%` IFEval, `86.36%` GPQA, `63.33%` APPS) and **`86.27 / 100`** with `qwen4-35b-a3b-best3` (`97.56%` HumanEval, `96.67%` `58/60` AIME 25+26).
  - **`GPTQ-NVFP4 + Q8_0 PLE` (`41.57 GiB`, `259.5 tok/s` struct, `1M` FP16 KV):** **`85.48 / 100` pure `d=1`**, **`85.76 / 100`** (`-auto` BFCL `82.42%`, `0` leaks), **`86.02 / 100`** (`-auto` BFCL + `-best3` HumanEval `95.73%`), featuring **`70.00%` (`21/30`) APPS-Competition** and **`87.88%` GPQA Diamond**.
- **`102 / 102 (100.00%)`** verified programmatic intelligence (`51/51` core via `-loop`, `30/30` extended hard gauntlet via `-max`, `21/21` `16K→1M` lossless FP16 KV needles) with zero-exec Python AST static verification in `qwen4_router.py`
- **Includes the Full 45-File Lossless GB10 Patch (`patches/basalt-gb10-dp1-opt.patch`):**
  - Per-Spark single-stream speeds upgraded to **`259.5 tok/s`** struct (`+15.6%`), **`122.0 tok/s`** JSON grammar (`+22.7%`), **`8,444 tok/s`** `pp16384` (`+33.2%`), **`7,872 tok/s`** `pp65536` (`+32.6%`), `399.1 tok/s` at `c=8` per Spark (`+11.1%` over Flux v1.3.0), bit-exact `Q8_0` decode expert unrolling + `down_sub8` PDL L2 prefetch (`170.1 tok/s` struct on `Official-Q8All`, `0.00000000` parity) + `--experts-q8-0` converter, standalone zero-loan Vision arena (`0.69s`), OpenAI `/v1/completions` integer token-ID prompt support, and the missing `fence.proxy.async.shared::cta;` Blackwell TMA fix (`0.000000` across `1,200/1,200` tokens `--spec 0 == --drafter dflash2`).
- **`2×` Linear Scaling with Zero Cross-Node Decode Overhead (`DP=2`):**
  - **Baseline Measured 2× Cluster (`basalt.cubit_v2`):** `c=16` Burst-SLO PASS **`720.2 tok/s`** (`71.8 tok/s` dec/stream, `1.92s` p95 TTFT), `c=128` max slots **`1,063.9 tok/s`** (`128/128` zero errors), `2×` parallel cold prefill **`12,251 tok/s`** (`16K`) / **`11,017 tok/s`** (`128K`) — and per-Spark `basalt.spark_dp1_opt` boosts each node by `+14%`–`+33%` (`~16,200 tok/s` 2× cold prefill, `~798 tok/s` at `c=16`, `~1,156 tok/s` at `c=128`).
- **Full `1,037,428`-token (`1M`) Lossless FP16 KV per Spark:** `2,819.9 tok/s` prefill, `53.9–60.4 tok/s` decode at 1M depth, `3/3` needles, `28.2 GiB` RAM free/Spark, `+0 MiB` swap (`--prefill auto:16384`)
- **Zero-Downtime Rolling Maintenance & Tier 3 Dreaming:** Drain 1 Spark while the peer continues serving at `186–259.5 tok/s`!

### Sibling DGX Spark Cluster Repositories
- **1× DGX Spark:** `128 GB` unified | **`273 GB/s`** | `64` max streams | `578.1 tok/s` peak | `8,444 tok/s` pp16k — [Qwen4-35B-A3B-1x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-1x-DGX-Spark)
- **2× DGX Spark (`DP=2`, this repo):** `256 GB` unified | **`546 GB/s`** | `128` max streams | `1,063.9+ tok/s` peak — [Qwen4-35B-A3B-2x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-2x-DGX-Spark)
- **4× DGX Spark (`DP=4`):** `512 GB` unified | **`1,092 GB/s`** | `256` max streams | `2,094.9+ tok/s` peak — [Qwen4-35B-A3B-4x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-4x-DGX-Spark)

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
3. **`DP=2` + Consistent-Hash KV-Prefix Routing (`qwen4_router.py`)** keeps zero cross-node decode hops, preserves full **`228.5 tok/s`** struct / **`171.9 tok/s`** code speed per stream, doubles concurrent capacity (`c=16` SLO PASS at **`720.2 tok/s`**, `c=128` at **`1,063.9 tok/s`**), doubles cold prefill (**`12,251 tok/s`**), and supports both **Opt-In Looping (`-loop` / `-max`)** and **zero-downtime rolling Tier 3 Dreaming** (drain one Spark while the peer stays online).

---

## 2× DGX Spark Max Concurrent Streams (`c=1` → `c=128`)

Measured via `bench/bench_concurrency.py` across 2× DGX Sparks (`--max-context 1048576 --max-running 64 --kv fp16` per Spark, `max_tokens=256`):

| Concurrent Streams (`c`) | Completed | Aggregate tok/s | Per-Stream Wall | Per-Stream Decode | p50 TTFT | p95 TTFT | Burst SLO |
|---:|---:|---:|---:|---:|---:|---:|---|
| `1` | `1/1` | `144.9 tok/s` | `144.9 tok/s` | `168.5 tok/s` | `0.25s` | `0.25s` | PASS |
| `4` | `4/4` | `410.4 tok/s` | `102.6 tok/s` | `134.1 tok/s` | `0.48s` | `0.51s` | PASS |
| `8` | `8/8` | `581.3 tok/s` | `72.7 tok/s` | `104.0 tok/s` | `0.93s` | `0.96s` | PASS |
| **`16` (Max Burst-SLO)** | **`16/16`** | **`720.2 tok/s`** | **`45.0 tok/s`** | **`71.8 tok/s`** | **`1.92s`** | **`1.92s`** | **PASS** |
| `24` | `24/24` | `839.2 tok/s` | `35.0 tok/s` | `60.2 tok/s` | `2.88s` | `2.96s` | Burst queue |
| `32` | `32/32` | `903.5 tok/s` | `28.2 tok/s` | `53.0 tok/s` | `3.69s` | `3.97s` | Burst queue |
| `64` | `64/64` | `1,062.3 tok/s` | `16.6 tok/s` | `33.7 tok/s` | `7.18s` | `7.54s` | Batch |
| `96` | `96/96` | `1,048.2 tok/s` | `10.9 tok/s` | `22.5 tok/s` | `11.40s` | `11.60s` | Batch |
| **`128` (Max Slots)** | **`128/128`** | **`1,063.9 tok/s`** | `8.3 tok/s` | **`17.23 tok/s`** | `15.38s` | `15.45s` | **Max Slots (0 err)** |

---

## 2× Parallel Cold Prefill & 16K → 1M Lossless FP16 Context Ladder

### 2× Parallel Cold Prefill (`bench/bench_parallel_prefill.py`, Unique Salted Prompts Simultaneously on Both Sparks)

| Context Rung | Total Prompt Tokens | Per-Spark Tokens | Wall Time | 2× Aggregate Cold Prefill | Recall |
|---|---:|---:|---:|---:|---:|
| **16K** | `34,434` | `17,217` | `2.81s` | **`12,251 tok/s`** | **2/2 (100%)** |
| **32K** | `68,734` | `34,367` | `5.63s` | **`12,209 tok/s`** | **2/2 (100%)** |
| **64K** | `137,334` | `68,667` | `11.72s` | **`11,721 tok/s`** | **2/2 (100%)** |
| **128K** | `274,536` | `137,268` | `24.92s` | **`11,017 tok/s`** | **2/2 (100%)** |

### Single-Stream Doubling Context Ladder per Spark (`16K → 1M`, Lossless `--kv fp16`, `+0 MiB` Swap)

| Context Rung | Exact Prompt Tokens | Cold Prefill | TTFT | Decode at Depth | Multi-Needle Recall | Free RAM/Spark | Swap Delta |
|---|---:|---:|---:|---:|---:|---:|---:|
| **16K** | `16,920` | `6,345.0 tok/s` | `2.67s` | `71.2 tok/s` | **3/3** | `61.1 GiB` | **+0 MiB** |
| **32K** | `33,792` | `6,267.3 tok/s` | `5.39s` | `76.0 tok/s` | **3/3** | `60.2 GiB` | **+0 MiB** |
| **64K** | `67,684` | `6,065.9 tok/s` | `11.16s` | `81.4 tok/s` | **3/3** | `58.6 GiB` | **+0 MiB** |
| **128K** | `135,469` | `5,619.2 tok/s` | `24.11s` | `67.8 tok/s` | **3/3** | `55.6 GiB` | **+0 MiB** |
| **256K** | `271,719` | `4,956.8 tok/s` | `54.82s` | `69.1 tok/s` | **3/3** | `49.8 GiB` | **+0 MiB** |
| **512K** | `544,538` | `3,999.6 tok/s` | `136.15s` | `62.6 tok/s` | **3/3** | `38.4 GiB` | **+0 MiB** |
| **1M** | **`1,037,428`** | **`2,652.3 tok/s`** | `391.14s` | **`41.2 tok/s`** | **3/3** | **`10.6 GiB`** | **+0 MiB** |

---

## Quant Selection & 100.00% Intelligence (`102 / 102`)

We head-to-head tested 5 top quants/engines (all lossless `--kv fp16` / BF16):

| Contender | Pack Size | 51-Check (`d=1`) | 51-Check (`-loop`) | Hard 30 (`d=1`) | Hard 30 (`-max`) | Struct | Code 512 | pp16k | Free RAM/Spark |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **WINNER: GPTQ-NVFP4 + `Q8_0` PLE + `DFlash2` (`basalt.cubit_v2`)** | **41.57 GiB** | **49/51** | **51/51 (100%)** | **25/30** | **30/30 (100%)** | **228.5** | **171.9** | **6,380** | **64.1 GiB** |
| `RadixArk` NVFP4 + `Q8_0` PLE + `DFlash2` | 41.57 GiB | 50/51 | 50/51 (98%) | 23/30 | — | 225.1 | 152.9 | 6,331 | 64.1 GiB |
| Full 8-Bit `UD-Q8_K_XL` + Spliced `DFlash2` + Vision | 57.10 GiB | 48/51 | — | 22/30 | — | 168.6 | 119.3 | 3,432 | 47.9 GiB |
| Stock GPTQ-NVFP4 + `IQ4_NL` PLE + `DFlash2` | 32.80 GiB | 49/51 | — | — | — | 225.8 | 160.8 | 6,426 | 54.9 GiB |
| Official `vLLM` `FP8` + Native MTP | 56.0 GiB | 48/51 | — | — | — | — | 45.5 | 3,120 (`27K`) | ~22 GiB KV |

**Verified Direct Dual-200G (`400 Gb/s`) ConnectX-7 RoCEv2 Link (`NCCL 2.31.2`):** `4KB`: **`16.8 µs`**, `64KB`: **`60.0 µs`**, `16MB`: **`858.1 µs`** (`19.55 GB/s` algbw / **`39.1 GB/s`** busbw).

---

## Opt-In Recurrent Looping, Auto Routing, Best-of-3 Consensus & Zero-Downtime Rolling Dreaming

The consistent-hash KV-prefix-aware OpenAI + Anthropic (`/v1/messages`) gateway (`router/qwen4_router.py`, **`5/5` `tool_audit.py` PASS**) routes matching system prompts deterministically to the same Spark (maximizing per-Spark KV checkpoint hits) while spilling over if one Spark has `>= 2` more active streams, and exposes:

- **`qwen4-35b-a3b` (`d=1`, default):** Zero-overhead passthrough (`259.5 tok/s` NVFP4 / `170.1 tok/s` Official `Q8_0`-All; `85.48–85.59 / 100` OpenLLMs IQ v1).
- **`qwen4-35b-a3b-auto` (task-adaptive):** Auto-routes tool calls to `effort=low, temp=0.0` (`82.42–83.98%` BFCL v3, `0` leaks) and hard Olympiad/proof prompts to `xhigh` (or optional `--loop-t3-backends`).
- **`qwen4-35b-a3b-loop` (`d=2`, fast loop):** KV-cache-hot Pass 2 on the exact same Spark (**`51/51 = 100.0%`** in `121.1s`, `236.8 tok/s` Pass-2 SSE).
- **`qwen4-35b-a3b-max` (`d=2`, max-IQ):** High-effort thinking on Pass 1 + Pass 2 with `>= 2048` token budget + AST verifier + truncation guard (**`102/102 = 100.00%`**).
- **`qwen4-35b-a3b-best3` (parallel Best-of-3):** Fans out 3 diverse samples in parallel across Sparks with canonical `\boxed{...}` / `ANSWER: <num|MCQ>` majority-vote short-circuit and AST-verified synthesis (**`97.56%` HumanEval, `96.67%` AIME 25+26, `86.27 / 100` IQ v1**).

**Nighttime Dreaming (`dreaming/qwen4_dream.py`):**
- **Tier 1 (0.0s downtime):** Consolidates daily traces and pre-warms hot prefixes across both Sparks.
- **Tier 2 (Default, 0.0s downtime):** Balances hot-prefix pins across `spark1`/`spark2`, atomically hot-reloads `qwen4_router.py`, runs DFlash2 speed canary, and audits GB10 `rtcsync` clock-latch safety.
- **Tier 3 (Opt-In, Zero-Downtime Rolling on `DP=2`):** Runs mandatory **51/51 intelligence gate** before promoting staged packs/adapters — on `DP=2`, drain 1 Spark while the peer serves traffic so updates incur **0.0s** user-visible downtime, with instant `qwen4_dream.py rollback`.

---

## Quickstart (2× DGX Spark `DP=2`)

```bash
# 1. Build patched GB10 lossless + selective cubit v5 sm_121 Basalt & splice Q8_0 PLE (on both Sparks, or rsync over ConnectX-7)
#    Automatically applies patches/basalt-gb10-dp1-opt.patch (adaptive 4+2+2 w8a8_vhead, bit-exact coalesced dense_sk, DFlash2 graphs, GDN split overlap)
./scripts/build_basalt_cubit.sh
python3 scripts/splice_ple_q8.py \
  --src ~/qwen4/models/basalt-jesdga/Qwen4-35B-A3B-NVFP4.basalt \
  --checkpoint ~/qwen4/models/qwen4-fp8 \
  --out ~/qwen4/models/spark-nvfp4-q8ple/Qwen4-35B-A3B-NVFP4-Q8PLE-Spark.basalt

# 2. Configure ConnectX-7 peers & launch 2x DP=2 cluster (1M FP16 KV, 128 max streams)
cp configs/spark_2x.env.example ~/qwen4/spark_2x.env
./scripts/start_2x_spark_dp2.sh                           # Default: NVFP4 + Q8_0 PLE
# Or build & run Zero-4-Bit Official Alibaba BF16-HC + Q8_0-All (58.1 GiB, 85.59 pure d=1 / 86.27 best3):
# ./scripts/build_official_q8all_pack.sh && QWEN4_PACK=official-q8all ./scripts/start_2x_spark_dp2.sh

# 3. Verify & benchmark
python3 -m unittest discover -s tests -v
python3 bench/bench_concurrency.py --backends http://127.0.0.1:8091,http://10.20.0.12:8091 --levels 1,4,8,16,24,32,64,96,128
python3 bench/bench_parallel_prefill.py --backends http://127.0.0.1:8091,http://10.20.0.12:8091
python3 bench/bench_hard_intel_30.py --url http://127.0.0.1:8080/v1/chat/completions --model qwen4-35b-a3b-max
```

---

## Credits & Acknowledgments

- **[bonellisystems/openllms-bench](https://github.com/bonellisystems/openllms-bench)** — Standardized 1,108-item **OpenLLMs Intelligence Index v1** (`iq_standard.py`) and 5-test OpenAI + Anthropic `tool_audit.py` suite.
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
- **[kacper-daftcode/cubit](https://github.com/kacper-daftcode/cubit)** — Blackwell `sm_121a` SASS optimizer (`cubit` v5) used for our selective `basalt.spark_dp1_opt` build (4 TUs kept on stock `ptxas`).
- **[christopherowen](https://github.com/christopherowen)** — Early DGX Spark / ConnectX-7 community diagnostics and reference benchmarks.
- **Qwen Team (Alibaba Cloud)** — Official [`Qwen/Qwen4-35B-A3B-FP8`](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) weights and hybrid Gated DeltaNet + Qwen Sparse Attention + 20B PLE architecture.
