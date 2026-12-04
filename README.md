# Strata-SSD Patch

A source patch for **Strata 0.2.11 / engine 0.1.57** on Linux CUDA. It adds a bounded SSD-backed expert tier, an exact-size RAM LRU, direct SSD reads for prefill and cache refill, and tiled prefill for Qwen3.8-Flash-Next UD-IQ4_XS. It carries SSD and expert-scheduling work from Bodhi37's fork onto Niko1221's Strata base. [Bodhi37's fork](https://github.com/bodhi37/strata) · [Upstream Strata](https://github.com/Niko1221/Strata)

[Download the patch](engine.patch) · [Prebuilt Linux engine](../../releases/tag/v0.2.11-qfn-iq4-xs) · [Complete Strata-SSD fork](https://github.com/Sol-Arbiter/Strata-SSD)

## Apply and build

From a clean upstream Strata checkout, pin the base and apply the patch. Replace `/path/to/Strata-SSD-Patch` with the directory containing the downloaded patch.

```sh
git checkout --detach c3b3f5035506f3e966f1b4b7b188aeaabae92f1d
git apply --check /path/to/Strata-SSD-Patch/engine.patch
git apply /path/to/Strata-SSD-Patch/engine.patch
cp -a /path/to/Strata-SSD-Patch/local-maintenance .
```

Use the llama.cpp checkout pinned below. The reference build used CUDA 13.4.92, GCC 16.2.1 and `sm_120`.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CUDA_ARCHITECTURES=120 -DSTRATA_ENABLE_CUDA=ON \
  -DSTRATA_NATIVE_EXPERTS=ON -DSTRATA_ORCA_Q4KS_MMQ=ON \
  -DSTRATA_MMQ_KQUANTS=ON -DSTRATA_GGML_DIR=/path/to/llama.cpp
cmake --build build --config Release --target strata
```

`STRATA_ORCA_Q4KS_MMQ=ON` enables the Q5_0 prompt kernel needed by this model's format mix. Keep `libstrata_kq.so` beside the engine. [Pinned llama.cpp checkout](https://github.com/ggml-org/llama.cpp/tree/3cf03257f219afbe7334045ff7c6a06ac68c627d) · [Upstream build guide](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/SOURCE_INSTALL.md)

## Model and files

**Qwen3.8-Flash-Next · Unsloth Dynamic v3.1 · UD-IQ4_XS.** Use revision `d96201194f103c906994f283f504209dc8d2a10c`. Keep the four IQ4_XS shards together and point `--native` at the first. [Pinned Unsloth files](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/tree/d96201194f103c906994f283f504209dc8d2a10c)

| Role | File or directory |
| --- | --- |
| Main model | `UD-IQ4_XS/Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00004.gguf` |
| Main model | `UD-IQ4_XS/Qwen3.8-Flash-Next-UD-IQ4_XS-00002-of-00004.gguf` |
| Main model | `UD-IQ4_XS/Qwen3.8-Flash-Next-UD-IQ4_XS-00003-of-00004.gguf` |
| Main model | `UD-IQ4_XS/Qwen3.8-Flash-Next-UD-IQ4_XS-00004-of-00004.gguf` |
| Q8_0 PLE table | `Q8_0/Qwen3.8-Flash-Next-Q8_0-00003-of-00006.gguf` |
| Q2_0 MTP drafter | `strata-q2-runtime/` with `dense.bin`, `dense.txt`, `experts.bin`, and `draft_vocab.bin` |
| Expert placement profile | `data/expert-profile.bin` from the pinned Strata checkout |
| Tokenizer | `strata-pack/tokenizer/`, exported from the IQ4_XS GGUF |
| CPU vision projector | `mmproj-BF16.gguf`, saved as `mmproj-Qwen3.8-Flash-Next-BF16.gguf` on the benchmark host |
| CPU vision tokenizer source | `Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00001-of-00002.gguf` |

The pinned Q8_0 shard has SHA-256 `34efd79a80a1ce540a517a5d56171924b66ce1c38b04c904f17ad6d8ef17cf20`. The benchmark used a stock-compatible GGUF metadata wrapper around the same Q8_0 PLE tensor bytes in both engines.

From the patched checkout, build `strata-pack` with `tools/iq_pack.py --gguf <first-IQ4_XS-shard> --out <pack-dir> --compat-bf16` and the pinned llama.cpp `gguf-py`. Use `tools/mtp_fetch.py fetch` and `verify` for the original draft tensors, followed by `tools/mtp_pack.py --experts q2_0` and `tools/mtp_rt.py`. Copy `data/draft_vocab.bin` into the resulting runtime directory. [Pinned Qwen drafter source](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/tree/de4b8e4d43b917e7706784d8bb445c9af86a3540)

## Full config

Copy the [full server config](strata-qfn-iq4-xs.example.json), replace the `/path/to/` values, and save it as `strata.json` in the patched checkout. The CPU vision settings use `strata-vision` from `tools/vision`, built with `STRATA_VISION_CUDA=OFF` and `LLAMA_DIR` set to the pinned llama.cpp checkout. The configured expert RAM tier includes **39.5 GiB** of exact-size LRU.

The reference desktop’s daily launcher grants Strata `CAP_IPC_LOCK`, so it can lock the **41.5 GiB** expert RAM tier with the shell’s normal **2.048 GiB** `RLIMIT_MEMLOCK`. The matched benchmark gave both engines a temporary **48 GiB** process limit. The command below sets that limit for the launch shell and the processes it starts.

```sh
# If this launch shell has a lower memory-lock limit
sudo prlimit --pid "$$" --memlock=51539607552:51539607552

python serve/server.py --engine strata --config strata.json --host 127.0.0.1 --port 18080
```

<details>
<summary>Full server JSON</summary>

```json
{
  "exe": "/path/to/strata",
  "args": [
    "--pack",
    "/path/to/strata-pack",
    "--native",
    "/path/to/UD-IQ4_XS/Qwen3.8-Flash-Next-UD-IQ4_XS-00001-of-00004.gguf",
    "--ple-gguf",
    "/path/to/Q8_0/Qwen3.8-Flash-Next-Q8_0-00003-of-00006.gguf",
    "--expert-profile",
    "/path/to/Strata/data/expert-profile.bin",
    "--expert-cache",
    "auto",
    "--vram-reserve-mib",
    "832",
    "--prefill",
    "auto:32768",
    "--spec",
    "4",
    "--spec-min-p",
    "0.70",
    "--pcie-frac",
    "0.35",
    "--adapt-every",
    "1",
    "--adapt-swaps",
    "160",
    "--adapt-decay",
    "0.97",
    "--mtp",
    "/path/to/strata-q2-runtime",
    "--max-context",
    "262144",
    "--kv",
    "int8",
    "--kv-resident",
    "32768",
    "--prompt-cache",
    "4",
    "--prompt-cache-every",
    "8192",
    "--pool-workers",
    "11",
    "--hot-ram-gib",
    "41.5",
    "--mmap-experts",
    "--expert-cache-per-layer",
    "--vision",
    "--conversation-cache-mib",
    "0",
    "--ple-io",
    "direct"
  ],
  "cwd": "/path/to/Strata",
  "tokenizer": "/path/to/strata-pack/tokenizer",
  "model_name": "Qwen3.8-Next-Pro",
  "log": "/path/to/strata-engine.log",
  "lib_dirs": [
    "/path/to/cuda/lib"
  ],
  "port": 18080,
  "gpu": 0,
  "gpus_asked": true,
  "open_browser": false,
  "host": "127.0.0.1",
  "sampling": {
    "temperature": 1.0,
    "top_p": 0.95,
    "top_k": 20,
    "min_p": 0.0,
    "presence_penalty": 0.0,
    "frequency_penalty": 0.0,
    "repetition_penalty": 1.0
  },
  "env": {
    "STRATA_PIN_GUARD": "1",
    "STRATA_ROUTE_TAIL_SKIP": "0",
    "STRATA_RESIDENT_HEADROOM_GIB": "7.5",
    "STRATA_PIN_RESERVE_GIB": "7.5",
    "STRATA_STATIC_TIER": "1",
    "STRATA_LRU_GIB": "39.5",
    "STRATA_LRU_EXACT": "1",
    "STRATA_ADAPT3": "1",
    "STRATA_DEBUG": "1",
    "STRATA_NO_PRESET": "1",
    "STRATA_POOL_FUSE": "1",
    "STRATA_PF_TILE": "2048",
    "STRATA_PREFILL_RING": "96",
    "STRATA_PF_FUSED": "0",
    "STRATA_REFILL_DIRECT": "1",
    "STRATA_CKPT_ROOT_ONLY": "1",
    "STRATA_ENGINE_NICE": "0",
    "STRATA_STAGER_CPUS": "1,2,3,4,5,6,7,8,9,10,11"
  },
  "vision": {
    "exe": "/path/to/strata-vision",
    "mmproj": "/path/to/mmproj-Qwen3.8-Flash-Next-BF16.gguf",
    "model": "/path/to/GSQ-RCO-IQ3_S/Qwen3.8-Flash-Next-GSQ-RCO-IQ3_S-00001-of-00002.gguf",
    "gpu": false,
    "max_tokens": 1024,
    "threads": 12
  },
  "reasoning_budget_tokens": 0,
  "answer_room": false
}
```

</details>

## Benchmarks

Measured on 4 December 2026 on an **RTX 5080 16 GB**, **Ryzen 9 9900X3D**, **64 GB DDR5-6000**, and **Samsung 9100 Pro 2 TB PCIe 5.0 NVMe**. Stock is the unpatched pinned upstream build. Each of the 14 pairs used the same submitted prompt on both engines and generated exactly **4,096 tokens** with zero prompt-cache reuse. Each timed run began with a fresh engine. Rates are native **tokens per second** and exclude model startup.

With the everyday Qwen3.8-Flash-Next UD-IQ4_XS inference settings, the patched engine measured **1,329.3–3,651.2 tok/s prefill** (median **3,276.4**) and **62.0–78.6 tok/s decode** (median **67.0**) across the 14 fresh-engine benchmark requests.

Strata SSD decoded faster in all 14 pairs, with a **27.4%** median paired gain. Prefill was faster in 13 pairs, with a **19.3%** median paired gain. Prefill was 17.0% slower on the 16,384-token fiction case.

| Prompt tokens | Topic | Stock prefill | Strata SSD prefill | Stock decode | Strata SSD decode |
| ---: | --- | ---: | ---: | ---: | ---: |
| 4,096 | JSON | 1,100.4 | 1,329.3 | 52.0 | 78.3 |
| 4,096 | Creative fiction | 1,204.2 | 1,482.0 | 49.0 | 62.8 |
| 8,192 | JSON | 1,826.4 | 2,330.9 | 57.8 | 78.6 |
| 8,192 | Creative fiction | 1,790.6 | 2,121.1 | 50.2 | 63.9 |
| 16,384 | JSON | 2,336.4 | 2,999.2 | 61.0 | 73.6 |
| 16,384 | Creative fiction | 2,257.0 | 1,872.5 | 51.3 | 65.0 |
| 32,768 | JSON | 2,762.9 | 3,190.3 | 58.6 | 75.3 |
| 32,768 | Creative fiction | 2,752.4 | 3,362.4 | 52.8 | 65.8 |
| 65,536 | JSON | 3,044.7 | 3,611.6 | 59.7 | 74.8 |
| 65,536 | Creative fiction | 2,992.8 | 3,551.6 | 48.3 | 65.4 |
| 131,072 | JSON | 3,046.6 | 3,651.2 | 57.8 | 68.3 |
| 131,072 | Creative fiction | 2,923.7 | 3,647.2 | 49.4 | 63.0 |
| 258,040 | JSON | 2,972.6 | 3,469.5 | 58.0 | 74.5 |
| 258,040 | Creative fiction | 3,005.5 | 3,479.8 | 50.1 | 62.0 |

Both SSD-backed builds requested **41.5 GiB** expert RAM and `auto:32768` prefill. Stock pinned **39.56–41.50 GiB**, selected **15,360-token** chunks, and held **7.47 GiB** of GPU experts. Strata SSD pinned **41.47 GiB**, selected **32,768-token** chunks with **2,048-token** inner tiles, and held **7.52 GiB** of GPU experts. Both used a **262,144-token** context allocation, **32,768 GPU-resident INT8 KV cells**, and an **832 MiB** VRAM reserve. Tail skipping, Answer Room and the separate reasoning cap were off. The comparison measures the complete patch and its resulting placement.
