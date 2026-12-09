# Qwen4-35B-A3B on 2× NVIDIA DGX Spark (DP=2, Direct 400G ConnectX-7)

<p align="center">
  <img src="assets/qwen4-2x-spark-retina-card.png" alt="Qwen4-35B-A3B on 2x NVIDIA DGX Spark (DP=2) — 86.41/100 OpenLLMs Intelligence Index v1, 128 streams, 1,175.2 tok/s peak, 797.2 tok/s c=16 SLO PASS, 16,711.9 tok/s 2x prefill, 7.46M lossless FP16 KV cells" width="100%" />
</p>

> **OpenLLMs Intelligence Index v1 (`1,108` items): `85.59 / 100` pure `d=1` (`0` empty / `0` truncated / `0` leaks on Zero-4-Bit Official `BF16-HC + Q8_0-All` at `175.1 tok/s`), `85.32 / 100` on Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `72L`, `0` LoRAs, `159.2 tok/s` NVFP4, NEW **`88.91%` IFEval** record & `87.37%` GPQA, `0/0/0`), `85.48`–`86.02 / 100` on `281.7 tok/s` `GPTQ-NVFP4 + Q8_0 PLE`, and `86.41 / 100` with Parallel Best-of-3 (`97.56%` HumanEval, `96.67%` AIME 25+26, `87.37%` GPQA, `88.50%` MMLU-Pro, `83.98%` BFCL v3, `70.00%` NVFP4 APPS, `5/5` `tool_audit` incl. Anthropic `/v1/messages`) — plus hard-measured `16,711.9 tok/s` 2× cold prefill (`+36.4%`), `1,175.2 tok/s` peak (`c=96`, `1,174.4` @ `128` streams, `1,130.8` @ `c=64`, `797.2` @ `c=16` SLO PASS), `1M` lossless FP16 KV per Spark (`7.46M` cells, `+0 MiB` swap), `102 / 102` programmatic intelligence, and zero-downtime rolling Dreaming across 2× NVIDIA DGX Sparks (`256 GB`, `546 GB/s`).**

- **OpenLLMs Intelligence Index v1 (`1,108` items, `effort=xhigh`, `--reasoning-budget-tokens 65536 --answer-room 4096`) & `5 / 5` `tool_audit.py`:**
  - **Zero-4-Bit Official Alibaba `BF16-HC + Q8_0-All` (`58.1 GiB`, `basalt.spark_dp1_opt`, `175.1 tok/s` struct, `3,724 tok/s` `pp16k`, `524K` FP16 KV):** **`85.59 / 100` pure `d=1`** (`0` empty / `0` truncated / `0` leaks across `4.64M` tokens: `88.50%` MMLU-Pro, `83.98%` BFCL v3, `95.00%` AIME 25+26, `94.51%` HumanEval, `87.47%` IFEval, `86.36%` GPQA, `63.33%` APPS) and **`86.41 / 100`** (`+0.60` vs. Mac Studio M5 Ultra `T=3`) with `qwen4-35b-a3b-best3` on verifiable reasoning (`97.56%` HumanEval, `96.67%` `58/60` AIME 25+26, `87.37%` `173/198` GPQA Diamond; honest note: `APPS -best3` `56.67%` & `MMLU -best3` `87.50%`, `0/0/0`).
  - **Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `72L`, `0` LoRAs, `0 MiB` extra base weights, `22.81 MiB` adapter) inside Basalt:** **`85.32 / 100`** pure `T=3` (`0/0/0` across `1,108` items, `102.9 tok/s` Q8-All / **`159.2 tok/s`** NVFP4, `77/77` FP64 parity tests PASS, `0.000000` `spec0 == dflash2`, `5/5` `tool_audit`), setting a **new Qwen4-35B-A3B record on IFEval (`88.91%`, `+1.44 pp` vs. `d=1`)** and lifting **GPQA Diamond (`87.37%`, `+1.01 pp` vs. `d=1`)**.
  - **`GPTQ-NVFP4 + Q8_0 PLE` (`41.57 GiB`, `281.7 tok/s` struct, `9,123 tok/s` INT8 / `9,036 tok/s` FP16 `pp16k`, `1M` FP16 KV):** **`85.48 / 100` pure `d=1`**, **`85.76 / 100`** (`-auto` BFCL `82.42%`, `0` leaks), **`86.02 / 100`** (`-auto` BFCL + `-best3` HumanEval `95.73%`), featuring **`70.00%` (`21/30`) APPS-Competition** and **`87.88%` GPQA Diamond**.
- **`102 / 102 (100.00%)`** verified programmatic intelligence (`51/51` core via `-loop`, `30/30` extended hard gauntlet via `-max`, `21/21` `16K→1M` lossless FP16 KV needles) with zero-exec Python AST static verification in `qwen4_router.py`
- **Includes the Full 67-File Lossless GB10 + Hybrid 1D Hardware TMA Bulk MoE + Zero-Spill `UQ=16` QSA + `hc_fp8_mix` PDL + Native CUDA `Looped-Qwen4 v2.2` Patch (`patches/basalt-gb10-dp1-opt.patch`):**
  - Per-Spark single-stream speeds upgraded to **`281.7 tok/s`** struct (`+25.5%`), **`128.7 tok/s`** JSON grammar (`+29.5%`), **`99.5` (`103.2` peak)** prose, **`9,123 tok/s`** INT8 / **`9,036 tok/s`** lossless FP16 `pp16384` (`+43.9%` / `+42.5%`), **`8,508 tok/s`** `pp65536` (`+43.3%`), **`412.5 tok/s`** at `c=8` per Spark (`+14.8%` over Flux v1.3.0), **`588.2 tok/s`** at `c=64` per Spark, `159.2 tok/s` NVFP4 Looped `T=3`, bit-exact `Q8_0` decode expert unrolling + `down_sub8` PDL L2 prefetch (`175.1 tok/s` struct on `Official-Q8All`, `0.00000000` parity) + `--experts-q8-0` converter, **Native CUDA `Looped-Qwen4 v2.2` (`loop_adapter.{hpp,cu}` + virtual-layer aliasing)**, standalone zero-loan Vision arena (`0.69s`), OpenAI `/v1/completions` integer token-ID prompt support, and the missing `fence.proxy.async.shared::cta;` Blackwell TMA fix (`0.000000` across `1,200/1,200` + `600/600` tokens `--spec 0/2 == --drafter dflash2`, `6/6` FP64 union oracle).
- **Hard-Measured `2×` Linear Scaling (`DP=2`, `basalt.spark_dp1_opt`, Zero Projections):**
  - **Concurrency (`1M` FP16 KV/Spark):** `c=8` **`636.5 tok/s`** (`107.1` dec/stream, `0.83s` p95), `c=16` Max Burst-SLO PASS **`797.2 tok/s`** (`74.2 tok/s` dec/stream, `1.59s` p95 TTFT — up from `755.6` / `1.71s`), `c=64` **`1,130.8 tok/s`** (`+16.5%`), **`c=96` peak `1,175.2 tok/s`** (`9.23s` p95), and **`c=128` max slots `1,174.4 tok/s`** (`17.28` dec/stream, `128/128` zero errors, `12.25s` p95 — up from `1,141.9` / `13.13s`).
  - **2× Parallel Cold Prefill (`2/2` needle recall at every rung):** **`16,711.9 tok/s`** (`16K`, `2.02s`, **`+36.4%`**), **`16,026.6 tok/s`** (`32K`, `4.21s`), **`15,983.9 tok/s`** (`64K`, `8.46s`, **`+36.4%`**), **`14,509.0 tok/s`** (`128K`, `18.66s`, **`+31.7%`**).
- **Full `1,037,428`-token (`1M`) Lossless FP16 KV per Spark:** `2,819.9 tok/s` prefill, `53.9–60.4 tok/s` decode at 1M depth, `3/3` needles, `28.2 GiB` RAM free/Spark, `+0 MiB` swap (`--prefill auto:16384`)
- **Zero-Downtime Rolling Maintenance & Tier 3 Dreaming:** Drain 1 Spark while the peer continues serving at `186–281.7 tok/s`!

### Sibling DGX Spark Cluster Repositories
- **1× DGX Spark:** `128 GB` unified | **`273 GB/s`** | `64` max streams | **`588.2 tok/s`** peak | **`9,123 tok/s`** pp16k (`9,036` FP16) — [Qwen4-35B-A3B-1x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-1x-DGX-Spark)
- **2× DGX Spark (`DP=2`, this repo):** `256 GB` unified | **`546 GB/s`** | `128` max streams | **`1,175.2 tok/s`** peak (`1,174.4` @ 128u) | **`16,711.9 tok/s`** 2× 16K prefill — [Qwen4-35B-A3B-2x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-2x-DGX-Spark)
- **4× DGX Spark (`DP=4`):** `512 GB` unified | **`1,092 GB/s`** | `256` max streams | `2,094.9+ tok/s` peak | `24,185+ tok/s` 4× prefill — [Qwen4-35B-A3B-4x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-4x-DGX-Spark)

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
3. **`DP=2` + Consistent-Hash KV-Prefix Routing (`qwen4_router.py`)** keeps zero cross-node decode hops, preserves full **`281.7 tok/s`** struct / **`193.1 tok/s`** code speed per stream, doubles concurrent capacity (`c=16` SLO PASS at **`797.2 tok/s`**, `c=64` at **`1,130.8 tok/s`**, `c=96` peak at **`1,175.2 tok/s`**, `c=128` at **`1,174.4 tok/s`**), doubles cold prefill (**`16,711.9 tok/s`**), and supports **Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `159.2 tok/s`)**, **Opt-In Looping (`-loop` / `-max`)**, and **zero-downtime rolling Tier 3 Dreaming** (drain one Spark while the peer stays online).

---

## 2× DGX Spark Max Concurrent Streams (`c=1` → `c=128`, Hard Measured `basalt.spark_dp1_opt`)

Measured via `bench/bench_concurrency.py` across 2× DGX Sparks running our final `basalt.spark_dp1_opt` binary (`--max-context 1048576 --max-running 64 --kv fp16` per Spark, `max_tokens=256`):

| Concurrent Streams (`c`) | Completed | Aggregate tok/s (Opt vs. Baseline) | Per-Stream Wall | Per-Stream Decode | p50 TTFT | p95 TTFT | Burst SLO |
|---:|---:|---:|---:|---:|---:|---:|---|
| `1` | `1/1` | **`170.0 tok/s`** *(vs `144.9`)* | `170.0 tok/s` | **`206.3 tok/s`** | `0.26s` | `0.26s` | PASS |
| `4` | `4/4` | **`453.8–456.7 tok/s`** *(vs `410.4`)* | `113.4–114.2 tok/s` | `136.8–145.1 tok/s` | `0.34s` | `0.46s` | PASS |
| `8` | `8/8` | **`636.5 tok/s`** *(vs `581.3`)* | `79.6 tok/s` | **`107.1 tok/s`** | **`0.81s`** | **`0.83s`** | PASS |
| **`16` (Max Burst-SLO)** | **`16/16`** | **`797.2 tok/s`** *(vs `720.2`)* | **`49.8 tok/s`** | **`74.2 tok/s`** | **`1.54s`** | **`1.59s`** | **PASS** |
| `24` | `24/24` | **`898.8 tok/s`** *(vs `839.2`)* | `37.5 tok/s` | `63.8 tok/s` | `2.53s` | `2.53s` | Burst queue |
| `32` | `32/32` | **`957.5 tok/s`** *(vs `903.5`)* | `29.9 tok/s` | `53.7 tok/s` | `3.39s` | `3.40s` | Burst queue |
| `64` | `64/64` | **`1,130.8 tok/s`** *(vs `970.5`)* | `17.7 tok/s` | **`33.8 tok/s`** | **`5.96s`** | **`6.72s`** | Batch |
| **`96` (Peak)** | **`96/96`** | **`1,175.2 tok/s`** *(vs `1,048.2`)* | `12.2 tok/s` | **`22.3 tok/s`** | **`9.03s`** | **`9.23s`** | **Peak (0 err)** |
| **`128` (Max Slots)** | **`128/128`** | **`1,174.4 tok/s`** *(vs `1,063.9`)* | **`9.2 tok/s`** | **`17.28 tok/s`** | **`12.12s`** | **`12.25s`** | **Max Slots (0 err)** |

---

## 2× Parallel Cold Prefill & 16K → 1M Lossless FP16 Context Ladder

### 2× Parallel Cold Prefill (`bench/bench_parallel_prefill.py`, Hard Measured `basalt.spark_dp1_opt`)

| Context Rung | Total Prompt Tokens | Per-Spark Tokens | Wall Time | 2× Aggregate Cold Prefill (vs. Baseline) | Recall |
|---|---:|---:|---:|---:|---:|
| **16K** | `33,694` | `16,847` | **`2.02s`** | **`16,711.9 tok/s`** *(+36.4% vs `12,251`)* | **2/2 (100%)** |
| **32K** | `67,438` | `33,719` | **`4.21s`** | **`16,026.6 tok/s`** *(+31.3% vs `12,209`)* | **2/2 (100%)** |
| **64K** | `135,222` | `67,611` | **`8.46s`** | **`15,983.9 tok/s`** *(+36.4% vs `11,721`)* | **2/2 (100%)** |
| **128K** | `270,792` | `135,396` | **`18.66s`** | **`14,509.0 tok/s`** *(+31.7% vs `11,017`)* | **2/2 (100%)** |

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
| **WINNER: GPTQ-NVFP4 + `Q8_0` PLE + `DFlash2` (`basalt.spark_dp1_opt`)** | **41.57 GiB** | **48–50/51** | **51/51 (100%)** | **25/30** | **30/30 (100%)** | **281.7** | **193.1** | **9,123** | **64.1 GiB** |
| `RadixArk` NVFP4 + `Q8_0` PLE + `DFlash2` | 41.57 GiB | 50/51 | 50/51 (98%) | 23/30 | — | 225.1 | 152.9 | 6,331 | 64.1 GiB |
| Full 8-Bit `UD-Q8_K_XL` + Spliced `DFlash2` + Vision | 57.10 GiB | 48/51 | — | 22/30 | — | 168.6 | 119.3 | 3,432 | 47.9 GiB |
| Stock GPTQ-NVFP4 + `IQ4_NL` PLE + `DFlash2` | 32.80 GiB | 49/51 | — | — | — | 225.8 | 160.8 | 6,426 | 54.9 GiB |
| Official `vLLM` `FP8` + Native MTP | 56.0 GiB | 48/51 | — | — | — | — | 45.5 | 3,120 (`27K`) | ~22 GiB KV |

**Verified Direct Dual-200G (`400 Gb/s`) ConnectX-7 RoCEv2 Link (`NCCL 2.31.2`):** `4KB`: **`16.8 µs`**, `64KB`: **`60.0 µs`**, `16MB`: **`858.1 µs`** (`19.55 GB/s` algbw / **`39.1 GB/s`** busbw).

---

## Opt-In Recurrent Looping, Auto Routing, Best-of-3 Consensus & Zero-Downtime Rolling Dreaming

The consistent-hash KV-prefix-aware OpenAI + Anthropic (`/v1/messages`) gateway (`router/qwen4_router.py`, **`5/5` `tool_audit.py` PASS**) routes matching system prompts deterministically to the same Spark (maximizing per-Spark KV checkpoint hits) while spilling over if one Spark has `>= 2` more active streams, and exposes:

- **`qwen4-35b-a3b` (`d=1`, default):** Zero-overhead passthrough (`259.6 tok/s` NVFP4 / `175.1 tok/s` Official `Q8_0`-All; `85.48–85.59 / 100` OpenLLMs IQ v1).
- **`qwen4-35b-a3b-auto` (task-adaptive):** Auto-routes tool calls to `effort=low, temp=0.0` (`82.42–83.98%` BFCL v3, `0` leaks) and hard Olympiad/proof prompts to `xhigh` (or optional `--loop-t3-backends`).
- **`qwen4-35b-a3b-loop` (`d=2`, fast loop):** KV-cache-hot Pass 2 on the exact same Spark (**`51/51 = 100.0%`** in `121.1s`, `236.8 tok/s` Pass-2 SSE).
- **`qwen4-35b-a3b-max` (`d=2`, max-IQ):** High-effort thinking on Pass 1 + Pass 2 with `>= 2048` token budget + AST verifier + truncation guard (**`102/102 = 100.00%`**).
- **`qwen4-35b-a3b-best3` (parallel Best-of-3):** Fans out 3 diverse samples (`0.45/0.65/0.85` thinking temps) across Sparks with unified `mcq:`/`num:` (`A–J` / `\boxed{...}` / `ANSWER:`) majority-vote short-circuit and AST-verified `16K`-capped synthesis (**`97.56%` HumanEval, `96.67%` AIME 25+26, `87.37%` GPQA Diamond, `86.41 / 100` IQ v1**).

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
- **[kacper-daftcode/cubit](https://github.com/kacper-daftcode/cubit)** — Blackwell `sm_121a` SASS optimizer (`cubit` v5) used for our selective `basalt.spark_dp1_opt` build (4 TUs kept on stock `ptxas`).
- **[christopherowen](https://github.com/christopherowen)** — Early DGX Spark / ConnectX-7 community diagnostics and reference benchmarks.
- **Qwen Team (Alibaba Cloud)** — Official [`Qwen/Qwen4-35B-A3B-FP8`](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) weights and hybrid Gated DeltaNet + Qwen Sparse Attention + 20B PLE architecture.
