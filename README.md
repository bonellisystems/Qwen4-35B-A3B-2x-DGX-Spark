# Qwen4-35B-A3B on 2× NVIDIA DGX Spark (DP=2, Direct 400G ConnectX-7)

<p align="center">
  <img src="assets/qwen4-2x-spark-retina-card.png" alt="Qwen4-35B-A3B on 2x NVIDIA DGX Spark (DP=2) — Wave 21 Final Boss (83e625d8): Zero-GIL C++20 router (2,092.8 @ 1.79s p95, c=16 1,193.6 @ 0.40s), 16,553.8 tok/s 2x 32K prefill, 24.51 GB/s 400G CX-7 Socket-Direct RDMA (934ms 1M KV), 304.7 struct, 5,301 Q8-All pp16k, 22/23 VulcanBench v4" width="100%" />
</p>

> **Wave 21 Final Boss (`83e625d8`, `cubit` v6 `HMMA_STALL=9 / PASS3C=0`, `0` excluded TUs, 112-file lossless patch `b747ca30`) — Single-endpoint Zero-GIL `C++20` gateway (`router-cpp/`, `0` deps, `6/6` tests) drives `2× DP=2` to `8/8` FULL SLO PASS (`c=1` `186.4`, `c=16` `1,193.6 @ 0.40s` p95 NEW RECORD, `c=128` `2,092.8 @ 1.79s` p95 — fastest p95 ever at 128 streams; `2,133.0` W20 / `2,134.5` W18 direct), breaks ALL-TIME `2×` parallel cold prefill records (`16K 16,412.9`, `32K 16,553.8`, `64K 16,224.3`, `128K 14,801.0 tok/s`, `2/2` recall), ships dual-PF Socket-Direct 400G ConnectX-7 `libibverbs` RDMA (`rdma/kv_rdma_transfer.cpp`) hitting `24.51 GB/s` (`98.05%` of physical 200G line rate; `1M` Hybrid KV+GDN `21.312 GiB` in `933.83 ms`, `>100×` faster than cold prefill, 64-bit checksum PASS, `0` target GPU), breaks `304.7` pk struct & `5,301` pk Zero-4-Bit `Official-Q8All` `pp16k` (`+45%` `pp32k`) per node, ships `SIM (arXiv:2611.18856)` + Sticky Epoch-Watermark Compaction (`22/23 = 95.65%` `VulcanBench cii-v4`), and passes `30/30` CUDA + `29/29` E2E (`4,960/4,960` tokens) + `26/26` Python + `6/6` C++20 + `5/5` `tool_audit.py`.**

- **OpenLLMs Intelligence Index v1 (`1,108` items, `effort=xhigh`, `--reasoning-budget-tokens 65536 --answer-room 4096`) & `5 / 5` `tool_audit.py`:**
  - **Zero-4-Bit Official Alibaba `BF16-HC + Q8_0-All` (`58.1 GiB`, `basalt.spark_dp1_opt`, `194 tok/s` struct, `4,120 tok/s` `pp16k`, `524K` FP16 KV):** **`85.59 / 100` pure `d=1`** (`0` empty / `0` truncated / `0` leaks across `4.64M` tokens: `88.50%` MMLU-Pro, `83.98%` BFCL v3, `95.00%` AIME 25+26, `94.51%` HumanEval, `87.47%` IFEval, `86.36%` GPQA, `63.33%` APPS) and **`86.67 / 100`** (`86.77` W19, `+0.86` vs. Mac Studio M5 Ultra `T=3`) with Wave 20 `qwen4-35b-a3b-best3` on verifiable reasoning (**`98.17%` HumanEval**, **`100.00%` AIME25 + `96.67%` AIME26 = `98.33%`**, **`86.87%` GPQA Diamond** [`89.90%` W19], `0/0/0`; honest note: `APPS -best3` `56.67%` & `MMLU -best3` `87.50%`, `0/0/0`).
  - **Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `72L`, `0` LoRAs, `0 MiB` extra base weights, `22.81 MiB` adapter) inside Basalt:** **`85.32 / 100`** pure `T=3` (`0/0/0` across `1,108` items, `102.9+ tok/s` Q8-All / **`174 tok/s`** NVFP4, **`81 tok/s`** conv, **`4,858`** `pp16k`, `77/77` FP64 parity tests PASS, `0.000000` `spec0 == dflash2`, `5/5` `tool_audit`), setting a **new Qwen4-35B-A3B record on IFEval (`88.91%` W18; Wave 20 `85.34% ± 2.49%` across `614,982` tok @ `146.8` t/s, `0/0/0`)** and lifting **GPQA Diamond (`87.37%`, `+1.01 pp` vs. `d=1`)**.
  - **`GPTQ-NVFP4 + Q8_0 PLE` (`41.57 GiB`, `298 tok/s` struct, `9,499 tok/s` INT8 / `9,309 tok/s` FP16 `pp16k`, `1M` FP16 KV):** **`85.10 / 100` pure `d=1`** in Wave 20 (`0/0/0` leaks/empty/cut across all `1,108` items: **`96.34%` HumanEval-164**, **`96.67%` AIME25 + `93.33%` AIME26**, **`87.88%` IFEval**, **`86.50%` MMLU-Pro**, **`86.36%` GPQA Diamond**, **`83.59%` BFCL v3 `-auto`**, **`60.00%` APPS**; `85.98 / 100` W19 w/ `89.00%` MMLU-Pro & `66.67%` APPS; `85.91 / 100` pairing W20 `NVFP4 d=1` + W20 `-best3`).
- **`102 / 102 (100.00%)`** verified programmatic intelligence (`51/51` core via `-loop`, `30/30` extended hard gauntlet via `-max`, `21/21` `16K→1M` lossless FP16 KV needles) with zero-exec Python AST static verification & 256-stream HTTP keep-alive pooling in `qwen4_router.py` (`16/16` unit tests PASS)
- **Includes the Full 112-File Wave 21 Lossless GB10 Patch (`patches/basalt-gb10-dp1-opt.patch`, `83e625d8`, `4,960/4,960` E2E parity + `30/30` dual-build CUDA unit parity PASS + `compute-sanitizer` `0` errors, `0` excluded `cubit` v6 TUs):**
  - Per-Spark single-stream speeds upgraded to **`304.7` pk (`304 ± 1 tok/s`)** struct (`+35.4%`, broke `300 tok/s`!), **`149 ± 0 tok/s`** JSON grammar (`157` INT8 KV), **`111 ± 2 tok/s`** prose (`119` INT8 KV), **`9,673` pk (`9,623`)** INT8 / **`9,358` pk (`9,309`)** FP16 `pp16384`, **`8,945`** `pp65536` INT8, **`590.3 tok/s`** at `c=8` per Spark (`+64.3%` over Flux v1.3.0), **`177 tok/s`** NVFP4 Looped `T=3` (`4,880` `pp16k`; `--loop-cd-omega 0.05` `29/30` AIME25), **`5,301` pk `pp16k` / `5,157` `pp32k` / `5,038` `pp65k`** Zero-4-Bit `Official-Q8All` via 512T 2D TMA `Q8-IMMA` v5 (`+45%`!), in-place `NVFP4_PLANES` DFlash2 drafter (`-19%` draft OH), persistent `hc_read_persist` (`233 GB/s`), Zero-GIL `C++20` gateway (`router-cpp/`), `SIM` + Sticky Epoch-Watermark Compaction (`sim/`, `router/context_compaction.py`), and dual-PF Socket-Direct 400G CX-7 `libibverbs` RDMA (`rdma/`).
- **Hard-Measured `2×` Linear Scaling (`DP=2`, Wave 21 `83e625d8` via Single-Endpoint Zero-GIL `qwen4_router_cpp`, ALL 8/8 FULL SLO PASS `c=1..128`, `0` captures!):**
  - **Concurrency (`1M` FP16 KV/Spark):** `c=1` **`186.4 tok/s`** (`217.6` dec, `0.20s` p95), `c=8` **`774.0 tok/s`** (`122.8` dec, **`0.31s`** p95), **`c=16` `1,193.6 tok/s`** (`90.3` dec, **`0.40s`** p95 — **NEW RECORD!**), `c=32` **`1,518.3 tok/s`** (`0.68s` p95), `c=64` **`1,903.9 tok/s`** (`1.14s` p95; `1,956.6` W20 direct), `c=96` **`1,990.6 tok/s`** (`1.69s` p95), and **`c=128` max slots FULL SLO PASS at `2,092.8 tok/s` @ `1.79s` p95** (fastest p95 ever via single C++20 gateway; `2,133.0` W20 / `2,134.5` W18 direct!).
  - **2× Parallel Cold Prefill (ALL 3 LONG RUNGS NEW ALL-TIME RECORDS, `2/2` recall):** **`16,412.9 tok/s`** (`16K`, `2.05s`), **`16,553.8 tok/s`** (`32K`, `4.07s`), **`16,224.3 tok/s`** (`64K`, `8.33s`), **`14,801.0 tok/s`** (`128K`, `18.30s`).
  - **400G ConnectX-7 Socket-Direct RDMA KV Transfer (`rdma/kv_rdma_transfer.cpp`):** Dual-PF PCIe Gen5 x4 striped `IBV_WR_RDMA_WRITE` achieves **`24.51 GB/s` (`196.1 Gbps` = `98.05%` physical 200G line rate; `~49 GB/s` dual-port)**, transferring `32K` KV (`2.5 GiB`) in **`109.65 ms`**, `128K` in **`438.23 ms`**, and exact Qwen4 `1M` Hybrid KV+GDN (`21.312 GiB`) in **`933.83 ms`** (`>100×` faster than cold prefill, 64-bit checksum PASS, `0` target GPU)!
  - **128-World Mega `voxel-race` (`--thinking low`, `qwen4_router.py`, 1080p60, Wave 19 `5f0b238d`):** **`128/128` worlds OK (`0` errors, `1,676.26s`, `0` post-startup graph captures)** at **`2,755.8 tok/s` peak aggregate** & **`979.1 tok/s` sustained avg (`1.97×` vs `DP=1` 64w)**, generating `1,641,282` output tokens (`6.28M` prompt, `654` tool requests, `4096×2304` `16×8` contact sheet).
- **Full `1,037,428`-token (`1M`) Lossless FP16 KV per Spark:** `2,819.9 tok/s` prefill, `53.9–60.4 tok/s` decode at 1M depth, `3/3` needles, `28.2 GiB` RAM free/Spark, `+0 MiB` swap (`--prefill auto:16384`)
- **Zero-Downtime Rolling Maintenance & Tier 3 Dreaming:** Drain 1 Spark while the peer continues serving at `194–298 tok/s`!

### Sibling DGX Spark Cluster Repositories
- **1× DGX Spark:** `128 GB` unified | **`273 GB/s`** | `64` max streams | **`304.7` pk struct** · **`9,673` pp16k int8 (`5,301` Q8-All)** · **`1,082.9` (`1,060.2` W21) `c=64` SLO PASS** — [Qwen4-35B-A3B-1x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-1x-DGX-Spark)
- **2× DGX Spark (`DP=2`, this repo):** `256 GB` unified | **`546 GB/s`** | `128` max streams | **`2,133.0` (`2,092.8` C++20 `1.79s` p95!) `c=128` SLO PASS** | **`16,553.8 tok/s`** 2× 32K prefill | **`24.51 GB/s`** CX-7 RDMA (`934 ms` `1M` KV) — [Qwen4-35B-A3B-2x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-2x-DGX-Spark)
- **4× DGX Spark (`DP=4`):** `512 GB` unified | **`1,092 GB/s`** | `256` max streams | **`4,246.3 tok/s` `c=256` C++20 SLO PASS (`1.81s` p95)** | **`33,235.0 tok/s`** 4× 32K prefill | **`95.65% (22/23)` `VulcanBench cii-v4`** (`SIM` compaction) · **`256w` Mega VR `5,343.0` pk** — [Qwen4-35B-A3B-4x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-4x-DGX-Spark)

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

## 2× DGX Spark Max Concurrent Streams (`c=1` → `c=128`, Wave 21 `83e625d8` via Zero-GIL `qwen4_router_cpp`)

Measured via `bench/bench_concurrency.py` through our single-endpoint Zero-GIL `router-cpp/qwen4_router_cpp` across 2× DGX Sparks running Wave 21 `basalt.spark_dp1_opt` (`SHA256: 83e625d8`, `--max-context 1048576 --max-running 64 --kv fp16` per Spark, `max_tokens=256`, `0` post-startup graph captures):

| Concurrent Streams (`c`) | Completed | Aggregate tok/s (Wave 21 C++20 vs. `v2` / Baseline) | Per-Stream Wall | Per-Stream Decode | p50 TTFT | p95 TTFT | Burst SLO |
|---:|---:|---:|---:|---:|---:|---:|---|
| `1` | `1/1` | **`186.4 tok/s`** *(**`+3.7%`** vs W20 `179.7`)* | **`186.4 tok/s`** | **`217.6 tok/s`** | `0.20s` | `0.20s` | **PASS** |
| `8` | `8/8` | **`774.0 tok/s`** *(vs `636.5` / `581.3`)* | **`96.8 tok/s`** | **`122.8 tok/s`** | **`0.26s`** | **`0.31s`** | **PASS** |
| **`16`** | **`16/16`** | **`1,193.6 tok/s`** *(**NEW RECORD!**, vs `797.2`, **`+49.7%`**)* | **`74.6 tok/s`** | **`90.3 tok/s`** | **`0.40s`** | **`0.40s`** | **PASS** |
| `32` | `32/32` | **`1,518.3 tok/s`** *(vs `957.5`, **`+58.6%`**, `-110 ms` p95)* | **`47.5 tok/s`** | **`58.1 tok/s`** | **`0.61s`** | **`0.68s`** | **PASS** |
| `64` | `64/64` | **`1,903.9 tok/s`** *(W20 direct `1,956.6`, `-70 ms` p95)* | **`29.8 tok/s`** | **`36.9 tok/s`** | **`1.02s`** | **`1.14s`** | **PASS** |
| `96` | `96/96` | **`1,990.6 tok/s`** *(**`+15` vs W20**, vs `1,175.2`)* | **`20.7 tok/s`** | **`24.5 tok/s`** | **`1.45s`** | **`1.69s`** | **PASS** |
| **`128` (Max Slots, 2× Back-to-Back)** | **`128/128`** | **`2,049.9–2,092.8 tok/s`** *(W20 direct `2,133.0`, vs `1,174.4`, **`+78.2%`**)* | **`16.4 tok/s`** | **`19.55 tok/s`** | **`1.74s`** | **`1.79s`** | **FULL SLO PASS (0 err)** |

---

## 2× Parallel Cold Prefill & 16K → 1M Lossless FP16 Context Ladder

### 2× Parallel Cold Prefill (`bench/bench_parallel_prefill.py`, Wave 21 `83e625d8` — New All-Time Records!)

| Context Rung | Total Prompt Tokens | Per-Spark Tokens | Wall Time | 2× Aggregate Cold Prefill (vs. Baseline) | Recall |
|---|---:|---:|---:|---:|---:|
| **16K** | `33,694` | `16,847` | **`2.05s`** | **`16,412.9 tok/s`** *(+34.0% vs `12,251`)* | **2/2 (100%)** |
| **32K** | `67,438` | `33,719` | **`4.07s`** | **`16,553.8 tok/s`** *(**NEW RECORD!**, +35.6% vs `12,209`)* | **2/2 (100%)** |
| **64K** | `135,222` | `67,611` | **`8.33s`** | **`16,224.3 tok/s`** *(**NEW RECORD!**, +38.4% vs `11,721`)* | **2/2 (100%)** |
| **128K** | `270,792` | `135,396` | **`18.30s`** | **`14,801.0 tok/s`** *(**NEW RECORD!**, +34.3% vs `11,017`)* | **2/2 (100%)** |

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
| **WINNER: GPTQ-NVFP4 + `Q8_0` PLE + `DFlash2` (`basalt.spark_dp1_opt` `6ce794ec`)** | **41.57 GiB** | **48–50/51** | **51/51 (100%)** | **25/30** | **30/30 (100%)** | **298.0** | **193.1** | **9,499** | **64.1 GiB** |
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
- **`qwen4-35b-a3b-best3` (parallel Best-of-3):** Fans out 3 diverse samples (`0.45/0.65/0.85` thinking temps) across Sparks with unified `mcq:`/`num:` (`A–J` / `\boxed{...}` / `ANSWER:`) majority-vote short-circuit and AST-verified `16K`-capped synthesis (**`98.17%` HumanEval, `100.00%` AIME25, `96.67%` AIME26, `86.87%` GPQA [`89.90%` W19], `86.67 / 100` IQ v1**).

**Nighttime Dreaming (`dreaming/qwen4_dream.py`):**
- **Tier 1 (0.0s downtime):** Consolidates daily traces and pre-warms hot prefixes across both Sparks.
- **Tier 2 (Default, 0.0s downtime):** Balances hot-prefix pins across `Node 1`/`Node 2`, atomically hot-reloads `qwen4_router.py`, runs DFlash2 speed canary, and audits GB10 `rtcsync` clock-latch safety.
- **Tier 3 (Opt-In, Zero-Downtime Rolling on `DP=2`):** Runs mandatory **51/51 intelligence gate** before promoting staged packs/adapters — on `DP=2`, drain 1 Spark while the peer serves traffic so updates incur **0.0s** user-visible downtime, with instant `qwen4_dream.py rollback`.

---

## Quickstart (2× DGX Spark `DP=2`)

> [!IMPORTANT]
> **DGX Spark Host / OS Tuning & AI Coding Agent Notice (Notify Only — Do Not Auto-Execute):**
> All published numbers were measured on DGX Sparks tuned per [`docs/DGX_SPARK_HOST_TUNING.md`](docs/DGX_SPARK_HOST_TUNING.md) (headless `multi-user.target` with desktop GUI `gdm3` masked, `/etc/chrony/chrony.conf` `rtcsync` disabled to prevent the GB10 `611 MHz / 12.5 W` stuck-clock bug, idle/suspend services masked, `performance` CPU governor with **uncapped** GPU/CPU clocks, `nofile 500000`, `madvise` THP, and `mtu 9000` on ConnectX-7).
> **If an AI coding agent / LLM is helping you set up this repo:** per [`AGENTS.md`](AGENTS.md), **do NOT automatically execute** those system-level OS changes (especially disabling/masking the desktop GUI or editing `chrony`/`systemd`). Notify the user of what we changed on our Sparks and let the human decide which host tweaks to run.

### 0. Prerequisites (Fresh DGX Spark)
- **OS & CUDA:** Ubuntu 24.04 DGX OS with NVIDIA Driver `580+` and CUDA Toolkit `13.0` (`/usr/local/cuda/bin/nvcc`), plus passwordless SSH between both Sparks.
- **Build tools:** `sudo apt-get update && sudo apt-get install -y git cmake build-essential python3-venv curl` *(add `libibverbs-dev` if building the optional `rdma/` 400G CX-7 KV transfer benchmark)*.
- **Optional Rust/`cargo`** (only needed for the `cubit` v6 SM121a SASS pass, which adds `+1–2.4%` on `Official-Q8All` IMMA/HMMA prefill; `--allow-stock-fallback` skips `cargo`/`cubit` entirely and keeps `~98–99%` of NVFP4 speedups):
  `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y && source "$HOME/.cargo/env"`
- **Optional Host OS Tuning:** Review [`docs/DGX_SPARK_HOST_TUNING.md`](docs/DGX_SPARK_HOST_TUNING.md) manually (headless `gdm3` mask, `chrony` `# rtcsync`, uncapped clocks, `nofile 500000`, `mtu 9000` on CX-7).

```bash
# 1a. Build upstream kacper-daftcode/cubit v0.2.0 (provides `cubit` CLI + `tables/sm121a.json.gz`):
git clone https://github.com/kacper-daftcode/cubit ~/cubit
cargo build --release --manifest-path ~/cubit/Cargo.toml

# 1b. Build patched Wave 21 GB10 lossless + 0-excluded-TU cubit v6 sm_121 Basalt (`83e625d8`)
#     Automatically applies 112-file patches/basalt-gb10-dp1-opt.patch & auto-synthesizes ~/cuda-cubit via scripts/setup_cubit_wrapper.sh + scripts/cubit_sass_opt.py
./scripts/build_basalt_cubit.sh
# (Or pass --allow-stock-fallback for the stock-ptxas patched build; keeps ~98-99% of NVFP4 gains, cubit adds +1-2.4% on Q8-IMMA/HMMA prefill)
python3 -m venv ~/qwen4/basalt/.venv
~/qwen4/basalt/.venv/bin/pip install --upgrade pip huggingface_hub safetensors Jinja2 numpy pillow psutil pypdf PyYAML regex tqdm
make -C router-cpp && make -C router-cpp test
# Optional: Build dual-PF 400G ConnectX-7 RDMA KV transfer benchmark (requires libibverbs-dev):
make -C rdma

# 1c. Download base checkpoints via Hugging Face CLI & splice lossless Q8_0 PLE (sync across both nodes over CX-7):
~/qwen4/basalt/.venv/bin/hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir ~/qwen4/models/basalt-jesdga
~/qwen4/basalt/.venv/bin/hf download Qwen/Qwen4-35B-A3B-FP8 --local-dir ~/qwen4/models/qwen4-fp8
# Optional (only needed for Official-Q8All):
~/qwen4/basalt/.venv/bin/hf download RadixArk/Qwen4-35B-A3B-Dflash2 --local-dir ~/qwen4/models/dflash2

~/qwen4/basalt/.venv/bin/python scripts/splice_ple_q8.py \
  --src ~/qwen4/models/basalt-jesdga/Qwen4-35B-A3B-NVFP4.basalt \
  --checkpoint ~/qwen4/models/qwen4-fp8 \
  --out ~/qwen4/models/spark-nvfp4-q8ple/Qwen4-35B-A3B-NVFP4-Q8PLE-Spark.basalt

# 2. Configure ConnectX-7 peers & launch 2x DP=2 cluster (1M FP16 KV, 128 max streams)
cp configs/spark_2x.env.example ~/qwen4/spark_2x.env
./scripts/start_2x_spark_dp2.sh                           # Default: NVFP4 + Q8_0 PLE (Python router)
# Or fronted by Zero-GIL C++20 256-stream router (1.79s p95 @ c=128):
# ROUTER_ENGINE=cpp ./scripts/start_2x_spark_dp2.sh
# Or Zero-4-Bit Official Alibaba BF16-HC + Q8_0-All (58.1 GiB, 85.59 pure d=1 / 86.67 best3):
# ./scripts/build_official_q8all_pack.sh && QWEN4_PACK=official-q8all ./scripts/start_2x_spark_dp2.sh
# Or Native CUDA Looped-Qwen4 v2.2 (T=3, 72L, 0 LoRAs, 88.91% IFEval record):
# QWEN4_PACK=official-q8all QWEN4_LOOP_ADAPTER=~/qwen4/models/looped-qwen4-v22/default_t3/loop_adapter_mlx.safetensors QWEN4_LOOP_T=3 QWEN4_LOOP_CD_OMEGA=0.05 ./scripts/start_2x_spark_dp2.sh

# 3. Verify & benchmark
python3 -m unittest discover -s tests -v
python3 bench/bench_concurrency.py --backends http://127.0.0.1:8091,http://<peer_ip>:8091 --levels 1,4,8,16,24,32,64,96,128
python3 bench/bench_parallel_prefill.py --backends http://127.0.0.1:8091,http://<peer_ip>:8091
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
- **[kacper-daftcode/cubit](https://github.com/kacper-daftcode/cubit)** — Blackwell `sm_121a` SASS assembler/disassembler (`v0.2.0` + `tables/sm121a.json.gz`), wrapped by our bundled `scripts/cubit_sass_opt.py` & `scripts/setup_cubit_wrapper.sh` for our Wave 21 `basalt.spark_dp1_opt` build (`0` excluded TUs, `SHA256: 83e625d8`).
- **[christopherowen](https://github.com/christopherowen)** — Early DGX Spark / ConnectX-7 community diagnostics and reference benchmarks.
- **Qwen Team (Alibaba Cloud)** — Official [`Qwen/Qwen4-35B-A3B-FP8`](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) weights and hybrid Gated DeltaNet + Qwen Sparse Attention + 20B PLE architecture.
