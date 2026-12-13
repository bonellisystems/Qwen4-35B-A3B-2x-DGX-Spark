# Qwen4-35B-A3B on 2× NVIDIA DGX Spark (DP=2, Direct 400G ConnectX-7)

<p align="center">
  <img src="assets/qwen4-2x-spark-retina-card.png" alt="Qwen4-35B-A3B on 2x NVIDIA DGX Spark (DP=2) — Wave 24 Final (872b5a20): 180 INT8 / 178 FP16 MAX SLO (2,748.8 tok/s @ 1.07s p95!), 62.5ms 32K CX-7 RDMA & Auto 1P1D C++20 (134x less 64K freeze!), 22,137 eng 2x cold prefill, 99.39% HumanEval, 87.11% BFCL (>552B DeepSeek!), 112/112 CUDA bit-exact" width="100%" />
</p>

> **Wave 24 Final (`872b5a20`, `cubit` v6 strict `-T`, `0` excluded TUs, 163-file lossless patch `5b873c36`) — Rockets `2×` MAX Goodput SLO from `156 → 180` INT8 (`2,748.8 tok/s @ 1.07s` p95 — `+24` streams, `+394 tok/s`, & `-0.90s` TTFT!) and `152 → 178` pure lossless FP16 (`2,708.8 tok/s @ 1.07s` p95 — `+26` streams!) via Packed Multi-Slot Prefill (`Prefill::run_packed`) + O(1) Pointer-Swapped GDN `state_alt` (`83.1%` hit rate) + Fused `float4` `dyn_conv2_uniform`; slashes zero-copy `1P→1D` CX-7 RDMA **`2.45×–2.63×` faster than W23** (`36.8 ms` `16K` / **`62.5–63.4 ms` `32K`** / **`114.6 ms` `64K`** / **`216.7 ms` `128K`**, **`256/256` BIT-EXACT** + fail-closed 1-bit tamper reject) via 10-thread 4 MiB Merkle `XXH64` + 4-stage overlapped gather + multi-wave RDMA + `STATE_PREWARM` (`vmm=0.00 ms`); ships **Opt-In Automatic Transparent `1P1D`/`1P3D` Disaggregation directly inside `router-cpp/qwen4_router_cpp`** (`8/8` tests, `23/23` `serve/` tests), cutting live OpenAI `/v1/chat/completions` worst decode freeze **`70.16×` at `32K` (`3,195.9 → 45.55 ms`)** and **`134.00×` at `64K` (`6,687.8 → 49.91 ms`, `p99=42.85 ms`, `0` errors, `0` fallbacks!)**; preserves `22,137` eng (`19,919` E2E) `2×` cold prefill and `100%` stock-weight Frontier IQ (`99.39%` HE, `87.11%` NV / `85.16%` Q8All BFCL, `88.40` IQ v1, `22/23` Vulcan v4); and passes **`112/112` dual-build CUDA tests + `0` odd-`UR` `LDGSTS` + `compute-sanitizer` `0` err + `126/126` Python tests + `8/8` C++20 + `7/7` `tool_audit`.**

- **OpenLLMs Intelligence Index v1 (`1,108` items, `effort=xhigh`, `--reasoning-budget-tokens 65536 --answer-room 4096`) & Track 3 General Frontier Verifiers (`36/36` unit tests, `5/5` `tool_audit.py`):**
  - **Zero-4-Bit Official Alibaba `BF16-HC + Q8_0-All` (`58.1 GiB`, `basalt.spark_dp1_opt` `96243ddb`, `193 tok/s` struct, `5,352` pk `pp16k`, `524K` FP16 KV):** **`85.59 / 100` pure `d=1`** -> **`87.78 / 100` (`+1.11` pts vs W21)** combining W20 `-best3` (`98.17%` HumanEval, `100.00%` AIME25 + `96.67%` AIME26 = `98.33%`, `86.87%` GPQA [`89.90%` W19]) + Wave 22 Track 3 `-auto` (**`95.28%` IFEval**, `+7.40 pp`, `93.00%` prompt_strict, `0/0/0`; **`83.98%` BFCL v3** `0` leaks, `+8.57 pp` `live_multiple`, `+6.25 pp` `live_parallel`). Best verified 7-pillar across Qwen4-35B-A3B: **`89.24 / 100`**.
  - **Execution-Verified Repair (`-r5`) & Parallel `Best-of-4` (`-best4`):** `APPS-Competition` (`32k`) jumps **`33.33% → 56.67%` (`+23.34 pp`**, `0/0/0/0`, `9` example repairs; `64K` `d=1` `70.00%`); `HumanEval-164` `-r5` hits **`98.17%` (`161/164`, `563.5 tok/s`)**; wired in both Python & Zero-GIL `C++20` router.
  - **Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `72L`, `0` LoRAs, `22.81 MiB` adapter):** **`85.32 / 100`** pure `T=3`, accelerated via `1D TMA loop_adapter` to **`181 ± 0 tok/s`** struct (broke `180`!), **`5,101 ± 26 tok/s`** `pp16k` (`+4.8%`), **`87`** conv, **`71`** prose.
  - **`GPTQ-NVFP4 + Q8_0 PLE` (`41.57 GiB`, `311 tok/s` struct, `10,064` pk INT8 / `9,778` FP16 `pp16k`, `1M` FP16 / `2M` INT8 KV):** `85.10` W20 / `85.98` W19 pure `d=1` -> **`87.02 / 100`** with W20 `-best3` + W22 `-auto` (`95.28%` IFEval).
- **Includes the Full 140-File Wave 22 Lossless GB10 Patch (`patches/basalt-gb10-dp1-opt.patch`, `96243ddb`, `9,320/9,320` E2E + `48/48` CUDA + `compute-sanitizer` `0` err + `0` odd-`UR` `LDGSTS` + `1,895/1,895` `serve/`):**
  - Per-Spark solo records: **`311 ± 0 tok/s`** struct (`+38.5%`), **`152` FP16 / `161` INT8** grammar, **`145 / 154`** conv, **`114 / 122`** prose, **`10,064` pk (`10,028`) INT8 / `9,778` FP16 `pp16384`**, **`9,313`** `pp65536` INT8, **`5,352` pk `Official-Q8All`**, **`181` `Looped T=3`**, `128` slots/Spark, `epoll` `serve/`, `STATE_EXPORT`/`STATE_IMPORT` RDMA disaggregation, Zero-GIL `C++20` gateway (`router-cpp/`), `SIM` Compaction (`22/23` VulcanBench v4), and dual-PF 400G CX-7 `libibverbs` RDMA (`rdma/`).
- **Hard-Measured `2×` Linear Scaling (`DP=2`, Wave 22 `96243ddb` via Single-Endpoint Zero-GIL `qwen4_router_cpp` + `split_pe`, ALL 10/10 INT8 & 9/9 FP16 FULL SLO PASS, `0` captures!):**
  - **Concurrency (`256` cluster slots):** `c=8` **`901.5 tok/s` FP16 (`0.18s` p95)**, `c=16` **`1,195.0 tok/s` (`0.34s` p95)**, `c=64` **`2,011.5 tok/s` (`0.87s` p95 — broke `2,000` at `c=64`!)**, `c=128` **`2,291.0 tok/s` (`1.62s` p95 — `+9.5%` & `-170 ms` vs W21!)**, **`c=152` pure FP16 MAX SLO PASS (`2,331.9 tok/s`, `15.34/u`, `1.88s` p95)**, **`c=156` INT8 MAX SLO PASS (`2,355.0 tok/s`, `15.10/u`, `1.97s` p95 — `99.3%` linear scaling vs `2 × 78`!)**, exact cliff `c=160` (`2,368.2`, `14.80/u`).
  - **2× Parallel Cold Prefill (ALL RUNGS NEW ALL-TIME RECORDS, `2/2` recall):** `--kv int8`: **`32K 17,934.4`**, **`64K 18,155.1` (`+11.9%`, broke `18K`!)**, **`128K 17,046.1` (`+15.2%`!)**; pure lossless `--kv fp16`: **`32K 17,315.7` (`+4.6%`)**, **`64K 17,073.5` (`+5.2%`)**, **`128K 15,590.8` (`+5.3%`)**.
  - **Live Real-Model `1P→1D` Disaggregated CX-7 RDMA Handoff (`rdma/` + `STATE_EXPORT`/`STATE_IMPORT`):** `cudaHostRegister` zero-copy dual-PF 200G RDMA (**`24.38–24.51 GB/s`** = `98%` physical 200G line rate; `1M` Hybrid KV+GDN `21.312 GiB` in `933.83 ms`) proved end-to-end on real Qwen4-35B-A3B: **`16K` (`403.18 MiB`)** exported (`crc64=da81616b247bd0b5`) → RDMA `XXH64 PASS` → imported on peer Spark in **`128.35 ms`** → `RESUME 16384` (`0.2 ms` prompt read) → **`64/64` bit-exact tokens** (`315 tok/s`); **`32K` (`743.25 MiB`)** imported in **`237.00 ms`** → `RESUME 32768` (`1.2 ms` prompt read) → **`64/64` bit-exact tokens** (**`128/128` total exact!**).
  - **128-World Mega `voxel-race` (`--thinking low`, `qwen4_router.py`, 1080p60, Wave 19 `5f0b238d`):** **`128/128` worlds OK (`0` errors, `1,676.26s`, `0` post-startup graph captures)** at **`2,755.8 tok/s` peak aggregate** & **`979.1 tok/s` sustained avg (`1.97×` vs `DP=1` 64w)**, generating `1,641,282` output tokens (`6.28M` prompt, `654` tool requests, `4096×2304` `16×8` contact sheet).
- **Full `1,037,428`-token (`1M`) Lossless FP16 KV per Spark:** `2,819.9 tok/s` prefill, `53.9–60.4 tok/s` decode at 1M depth, `3/3` needles, `28.2 GiB` RAM free/Spark, `+0 MiB` swap (`--prefill auto:16384`)
- **Zero-Downtime Rolling Maintenance & Tier 3 Dreaming:** Drain 1 Spark while the peer continues serving at `194–298 tok/s`!

### Sibling DGX Spark Cluster Repositories (Unified Wave 24 `872b5a20`)
- **1× DGX Spark:** `128 GB` unified | **`273 GB/s`** | `112` slots | **`92` INT8 / `90` FP16 MAX SLO (`1,390 t/s @ 1.08s`)** · **`11,110` pp16k** · **`99.39%` HE · `87.11%` BFCL (>552B DS!)** — [Qwen4-35B-A3B-1x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-1x-DGX-Spark)
- **2× DGX Spark (`DP=2`, this repo):** `256 GB` unified | **`546 GB/s`** | `224` slots | **`180` INT8 / `178` FP16 MAX SLO (`2,749 @ 1.07s`)** · **`62.5 ms` Auto `1P→1D` CX-7 RDMA (`134×` less freeze)** · **`22,137` 2× PF** — [Qwen4-35B-A3B-2x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-2x-DGX-Spark)
- **4× DGX Spark (`DP=4`):** `512 GB` unified | **`1,092 GB/s`** | `448` slots | **`360` MAX SLO on BOTH FP16 & INT8 (`5,490` pk @ `1.01s`, +48 vs M5U!)** · **`44,122` eng 4× PF** · **`88.40` IQ / `22/23` Vulcan** — [Qwen4-35B-A3B-4x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-4x-DGX-Spark)

---

## Architecture: Why `DP=2` (Not `TP=2`) on 2× DGX Sparks

| Spec | 2× NVIDIA DGX Spark (`DP=2`) |
|---|---|
| **Unified Memory** | **256 GB** LPDDR5X-8533 (`2 × 128 GB`) |
| **Aggregate Bandwidth** | **546 GB/s** (`2 × 273 GB/s`) |
| **Interconnect** | Direct dual-200G (`400 Gb/s`) ConnectX-7 RoCEv2 (`16.8 µs` 4KB, `39.1 GB/s` busbw) |
| **Model Footprint per Spark** | `41.57 GiB` (`100%` of experts + `Q8_0` PLE resident per node) |
| **Free Unified RAM (Cluster)** | **`128.2 GiB`** (`7.46M` FP16 / `14.9M` INT8 KV pool, `1M/2M` ctx per Spark) |
| **Max Engine Slots / MAX SLO** | **`256` slots** (`128`/Spark) · **`156` INT8 / `152` FP16 MAX SLO** (`0` err, `<2.0s` p95, `≥15/u`) |

**No Tensor Parallel (`TP=2`) is needed** for `Qwen4-35B-A3B`:
1. The entire `Q8_0`-PLE GPTQ-NVFP4 pack (`41.57 GiB`) plus a full **`1M` lossless FP16 KV cache** fits comfortably on a single 128 GB Spark with **`10.6 GiB` RAM still free**.
2. `TP=2` adds `80` AllReduce barriers per token (`40` layers × `2` collectives) over ConnectX-7 and breaks Basalt's 8-token DFlash2 block-diffusion loop — cutting single-stream and multi-stream throughput dramatically.
3. **`DP=2` + Consistent-Hash KV-Prefix Routing (`qwen4_router.py`)** keeps zero cross-node decode hops, preserves full **`295.2 tok/s`** struct / **`193.1 tok/s`** code speed per stream, doubles concurrent capacity (**ALL 9/9 FULL SLO PASS from `c=1` through `c=128`**: `c=16` at **`1,146.0 tok/s`**, `c=64` at **`1,974.8 tok/s`**, `c=96` at **`2,007.9 tok/s`**, `c=128` max slots at **`2,134.5 tok/s` @ `1.89s` p95 TTFT!**), doubles cold prefill (**`16,711.9 tok/s`**), and supports **Native CUDA `Looped-Qwen4 v2.2` (`T=3`, `166.6 tok/s`)**, **Opt-In Looping (`-loop` / `-max`)**, and **zero-downtime rolling Tier 3 Dreaming** (drain one Spark while the peer stays online).

---

## 2× DGX Spark Max Concurrent Streams (`c=1` → `c=188`, Wave 24 `872b5a20`) & Unified Cliff Graph

<p align="center">
  <img src="assets/qwen4-max-slo-cliff-chart.png" alt="Wave 24 MAX Goodput SLO and Exact Cliff Curves across DP=1 (92/90), DP=2 (180/178), and DP=4 (360/360 beating M5 Ultra W17 312 by +48 streams)" width="100%" />
</p>

Measured via `bench/bench_concurrency.py` through our single-endpoint Zero-GIL `router-cpp/qwen4_router_cpp` (`--workers 8 --pool-size 512 --max-per-backend 112`) across 2× DGX Sparks running Wave 24 `basalt.spark_dp1_opt` (`SHA256: 872b5a20`, `--max-context 1048576 --max-running 112` per Spark = `224` active slots, `split_pe` pinning, `max_tokens=256`, `0` post-startup graph captures):

| Concurrent Streams (`c`) | Completed | `--kv int8` Agg (`p95 TTFT`) | `--kv fp16` Agg (`p95 TTFT`) | Per-Stream Wall (`int8` / `fp16`) | Per-Stream Decode (`int8` / `fp16`) | Burst SLO (`int8` / `fp16`) |
|---:|---:|---:|---:|---:|---:|---|
| `1` | `1/1` | **`188.0 tok/s`** (`0.19s`) | — | `188.0` | `218.9` | **PASS** |
| `8` | `8/8` | **`845.8 tok/s`** (`0.22s`) | — | `105.7` | `121.9` | **PASS** |
| `32` | `32/32` | **`1,576.5 tok/s`** (`0.41s`) | — | `49.3` | `58.3` | **PASS** |
| `64` | `64/64` | **`2,071.6 tok/s`** (`0.52s`, `-350ms`!) | — | `32.4` | `37.5` | **PASS** |
| `128` | `128/128` | **`2,609.1 tok/s`** (`0.74s`, **`+318 t/s`!**) | — | `20.38` | `22.95` | **PASS** |
| `160` (W23 cliff) | `160/160` | **`2,675.5 tok/s`** (`0.95s`, **`-1.06s`!**) | **`2,604.6 tok/s`** (`0.94s`) | `16.72 / 16.28` | `19.0 / 18.5` | **PASS / PASS** |
| `176` | `176/176` | **`2,686.1 tok/s`** (`1.05s`) | **`2,701.1 tok/s`** (`1.03s`) | `15.26 / 15.35` | `17.3 / 17.2` | **PASS / PASS** |
| **`178` (FP16 MAX SLO)** | **`178/178`** | — | **`2,708.8 tok/s`** (`1.07s`, **`+26 thr`!**) | — / **`15.22`** | — / **`17.02`** | **— / MAX SLO!** |
| **`180` (INT8 MAX SLO)** | **`180/180`** | **`2,748.8 tok/s`** (`1.07s`, **`+24 thr`!**) | `2,657.2 tok/s` (`1.08s`) | **`15.27`** / `14.76` | **`17.09`** / `16.84` | **MAX SLO! / CLIFF** |
| `184` (INT8 Cliff) | `184/184` | `2,737.4 tok/s` (`1.04s`) | `2,692.2 tok/s` (`1.06s`) | `14.88 / 14.63` | `16.7 / 16.4` | **CLIFF / CLIFF** |
| `188` | `188/188` | `2,678.8 tok/s` (`1.20s`) | — | `14.25` | `16.3` | Over SLO (`0` err) |

---

## 2× Parallel Cold Prefill, Live `1P→1D` CX-7 RDMA & `16K → 1M` Context Ladder

### 2× Parallel Cold Prefill (`bench/bench_parallel_prefill.py`, Wave 23 `758d0aa8` — Broke `22.1K` Eng / `19.9K` E2E!)

| Context Rung | Total Prompt Tokens | `--kv int8` E2E Wall (`Engine Sum`) | `--kv fp16` E2E Wall (`Engine Sum`) | Recall |
|---|---:|---:|---:|---:|
| **16K** | `33,694` | **`19,918.5`** (**`22,137` eng**) | **`19,679.7`** (**`21,709` eng**) | **2/2 (100%)** |
| **32K** | `67,438` | **`19,390.3`** (**`20,246` eng**) | **`18,712.4`** (**`19,756` eng**) | **2/2 (100%)** |
| **64K** | `135,222` | **`19,522.3`** (**`20,101` eng**) | **`18,753.0`** (**`19,336` eng**) | **2/2 (100%)** |
| **128K** | `270,792` | **`18,276.6`** (**`18,571` eng**) | **`16,964.6`** (**`17,270` eng**) | **2/2 (100%)** |

### Live Sub-64 ms Pipelined `1P → 1D` CX-7 RDMA & Automatic `qwen4_router_cpp` `1P1D` (Wave 24 `872b5a20`)

10-thread 4 MiB Merkle `XXH64` + 4-stage overlapped GPU gather (`uint4` packed `region_copy.cu`) + multi-wave pipelined dual-PF 200G CX-7 RDMA (`24.37 GB/s`) + `STATE_PREWARM` (`vmm=0.00 ms`):

| Depth (`FP16` State) | Payload | `shm://` `EXPORT` (`vs W23`) | Multi-Wave RDMA (`wire + verify`) | `shm://` `IMPORT` (`vmm=0`) | **Total E2E Handoff (Pre-Warmed)** | **Greedy Parity** |
|---|---:|---:|---:|---:|---:|:---:|
| **`16K`** | `422.8 MB` | **`8.92 ms`** (`3.2×` W23) | `20.54 ms` (`17.43 + 1.74`) | `4.44 ms` | **`36.77 ms`** (`41.64` cold, **`2.42×`**) | **`64/64` EXACT** |
| **`32K`** | `779.3 MB` | **`15.75–16.16 ms`** (`3.1×`) | `35.92 ms` (`31.98 + 1.58`) | `7.88 ms` | **`62.47–63.38 ms`** (`64.59` cold, **`2.45×`**!) | **`64/64` EXACT** |
| **`64K`** | `1,492.5 MB` | **`29.77 ms`** (`3.6×`) | `66.65 ms` (`61.11 + 3.01`) | `14.83 ms` | **`114.63 ms`** (**`2.51×`** vs W23!) | **`64/64` EXACT** |
| **`128K`** | `2,918.8 MB` | **`55.49 ms`** (`4.0×`) | `127.67 ms` (`119.28 + 5.19`) | `28.76 ms` | **`216.65 ms`** (**`2.63×`** vs W23!) | **`64/64` (`256/256`!)** |

- **Automatic Transparent OpenAI `1P1D` inside `router-cpp/qwen4_router_cpp` (`--prefill-backends`, `--decode-backends`, `--rdma-daemons`, `--disagg-threshold-chars 24000`):** Standard OpenAI `/v1/chat/completions` streaming & non-streaming clients get `100%` bit-exact `1P→1D` handoff (`64.8–67.3 ms` `32K`, `116.6–117.9 ms` `64K`, `0` errors, `0` fallbacks), slashing worst live decode freeze **`70.16×` at `32K` (`3,195.86 → 45.55 ms`, `p99=42.18 ms`)** and **`134.00×` at `64K` (`6,687.84 → 49.91 ms`, `p99=42.85 ms`)**! 1-bit tamper injection rejected fail-closed in both `kv_rdma_daemon` (`HTTP 502`) and Basalt `STATE_IMPORT`.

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
| **WINNER: GPTQ-NVFP4 + `Q8_0` PLE + `DFlash2` (`basalt.spark_dp1_opt` `96243ddb`)** | **41.57 GiB** | **48–50/51** | **51/51 (100%)** | **25/30** | **30/30 (100%)** | **311.0** | **193.1** | **10,064** | **64.1 GiB** |
| `RadixArk` NVFP4 + `Q8_0` PLE + `DFlash2` | 41.57 GiB | 50/51 | 50/51 (98%) | 23/30 | — | 225.1 | 152.9 | 6,331 | 64.1 GiB |
| Full 8-Bit `UD-Q8_K_XL` + Spliced `DFlash2` + Vision | 57.10 GiB | 48/51 | — | 22/30 | — | 168.6 | 119.3 | 3,432 | 47.9 GiB |
| Stock GPTQ-NVFP4 + `IQ4_NL` PLE + `DFlash2` | 32.80 GiB | 49/51 | — | — | — | 225.8 | 160.8 | 6,426 | 54.9 GiB |
| Official `vLLM` `FP8` + Native MTP | 56.0 GiB | 48/51 | — | — | — | — | 45.5 | 3,120 (`27K`) | ~22 GiB KV |

**Verified Direct Dual-200G (`400 Gb/s`) ConnectX-7 RoCEv2 Link (`NCCL 2.31.2`):** `4KB`: **`16.8 µs`**, `64KB`: **`60.0 µs`**, `16MB`: **`858.1 µs`** (`19.55 GB/s` algbw / **`39.1 GB/s`** busbw).

---

## Opt-In Recurrent Looping, Auto Routing, Best-of-3 Consensus & Zero-Downtime Rolling Dreaming

The consistent-hash KV-prefix-aware OpenAI + Anthropic (`/v1/messages`) gateway (`router/qwen4_router.py`, **`5/5` `tool_audit.py` PASS**) routes matching system prompts deterministically to the same Spark (maximizing per-Spark KV checkpoint hits) while spilling over if one Spark has `>= 2` more active streams, and exposes:

- **`qwen4-35b-a3b` (`d=1`, default):** Zero-overhead passthrough (`311 tok/s` NVFP4 / `193 tok/s` Official `Q8_0`-All; `85.59 / 100` OpenLLMs IQ v1).
- **`qwen4-35b-a3b-auto` (task-adaptive + general verifier):** Auto-routes tool calls to `effort=low, temp=0.0` (`83.98%` BFCL v3, `0` leaks, `+8.57 pp` `live_multiple`) and applies zero-contamination constraint verification on strict-instruction prompts (**`95.28%` IFEval, `+7.40 pp`!**).
- **`qwen4-35b-a3b-loop` / `-max` (`d=2`):** KV-cache-hot Pass 2 verification (**`51/51 = 100.0%`** / **`102/102 = 100.00%`**).
- **`qwen4-35b-a3b-best3` / `-best4` (parallel Best-of-3 / 4):** Fans out 3–4 diverse samples across Sparks with unified `mcq:`/`num:` majority-vote short-circuit and AST-verified `16K`-capped synthesis (**`98.17%` HumanEval, `98.33%` AIME, `89.90%` GPQA, `87.78 / 100` IQ v1**). Wired in both Python & C++20 router.
- **`qwen4-35b-a3b-r5` (execution-verified bounded repair, ≤5 attempts):** General example/test-verified code repair (**`+23.34 pp` `APPS-Competition` `32k` `33.3% → 56.7%`**, **`98.17%` HumanEval-164**, `0/0/0/0`). Wired in both Python & C++20 router.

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

# 1b. Build patched Wave 23 GB10 lossless + 0-excluded-TU cubit v6 sm_121 Basalt (`758d0aa8`)
#     Automatically applies 155-file patches/basalt-gb10-dp1-opt.patch & auto-synthesizes ~/cuda-cubit via scripts/setup_cubit_wrapper.sh + scripts/cubit_sass_opt.py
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

# 2. Configure ConnectX-7 peers & launch 2x DP=2 cluster (1M FP16 / 2M INT8 KV, 256 slots / MAX_RUNNING=112)
cp configs/spark_2x.env.example ~/qwen4/spark_2x.env
./scripts/start_2x_spark_dp2.sh                           # Default: NVFP4 + Q8_0 PLE (Python router)
# Or fronted by Zero-GIL C++20 512-stream router + Grace X925/A725 pinning (156 MAX SLO!):
# ROUTER_ENGINE=cpp SPLIT_PE_PIN=1 ./scripts/start_2x_spark_dp2.sh
# Or Zero-4-Bit Official Alibaba BF16-HC + Q8_0-All (58.1 GiB, 85.59 pure d=1 / 87.78 Frontier IQ):
# ./scripts/build_official_q8all_pack.sh && QWEN4_PACK=official-q8all ./scripts/start_2x_spark_dp2.sh
# Or Native CUDA Looped-Qwen4 v2.2 (T=3, 72L, 0 LoRAs, 181 struct / 5,101 pp16k):
# QWEN4_PACK=official-q8all QWEN4_LOOP_ADAPTER=~/qwen4/models/looped-qwen4-v22/default_t3/loop_adapter_mlx.safetensors QWEN4_LOOP_T=3 QWEN4_LOOP_CD_OMEGA=0.05 ./scripts/start_2x_spark_dp2.sh

# 3. Verify & benchmark
python3 -m unittest discover -s tests -v                  # 40/40 Python router & Frontier IQ tests
python3 bench/bench_concurrency.py --backends http://127.0.0.1:8080 --levels 1,4,8,16,32,64,128,144,152,156,160,168
python3 bench/bench_parallel_prefill.py --backends http://127.0.0.1:8091,http://<peer_ip>:8091 --rungs 32K,64K,128K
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
- **[kacper-daftcode/cubit](https://github.com/kacper-daftcode/cubit)** — Blackwell `sm_121a` SASS assembler/disassembler (`v0.2.0` + `tables/sm121a.json.gz`), wrapped by our bundled `scripts/cubit_sass_opt.py` & `scripts/setup_cubit_wrapper.sh` for our Wave 22 `basalt.spark_dp1_opt` build (`0` excluded TUs, `SHA256: 96243ddb`).
- **[christopherowen](https://github.com/christopherowen)** — Early DGX Spark / ConnectX-7 community diagnostics and reference benchmarks.
- **Qwen Team (Alibaba Cloud)** — Official [`Qwen/Qwen4-35B-A3B-FP8`](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) weights and hybrid Gated DeltaNet + Qwen Sparse Attention + 20B PLE architecture.
