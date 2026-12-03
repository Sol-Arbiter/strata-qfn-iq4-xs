# Upstream Strata README

Original README from Strata 0.2.11 with upstream links preserved. [Original file](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/README.md) · [Jump to the maintained engine](#strata-flash-next-ud-iq4_xs-maintained-engine)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Niko1221/Strata/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/apps/host/public/brand/strata-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/Niko1221/Strata/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/apps/host/public/brand/strata-lockup-light.svg" alt="Strata" width="340">
  </picture>
</p>

<h3 align="center">Run powerful AI on your own computer.</h3>
<p align="center">Chat, code and work with images, locally.</p>

<p align="center">
  <a href="#models">Models</a> · <a href="#install"><b>Install</b></a> ·
  <a href="#hardware">Hardware</a> · <a href="#tools">Tools</a> ·
  <a href="#help">Help</a> · <a href="#support-strata">Support</a>
</p>

<p align="center">
  <a href="https://github.com/Niko1221/Strata/releases/latest"><img src="https://img.shields.io/github/v/release/Niko1221/Strata?label=download&color=0ab887" alt="Download Strata"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Niko1221/Strata" alt="MIT license"></a>
  <a href="https://buymeacoffee.com/strataengine"><img src="https://img.shields.io/badge/Buy_me_a_coffee-FFDD00?logo=buymeacoffee&logoColor=000" alt="Support Strata on Buy Me a Coffee"></a>
</p>

<p align="center"><sub><b>English</b> · <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/README.zh-CN.md">简体中文</a> · <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/README.ja.md">日本語</a> · <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/README.de.md">Deutsch</a> · <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/README.fr.md">Français</a> · <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/README.es.md">Español</a> · <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/README.pt-BR.md">Português</a> · <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/README.pl.md">Polski</a></sub></p>

**Free, open source, and yours to run.** Use Strata on your desktop or with your favorite coding tools. No account needed.

## Models

We recommend **ISTA-DASLab first**, then **Unsloth** and other providers, where a compatible model fits.

<details>
<summary><img src="https://raw.githubusercontent.com/Niko1221/Strata/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/media/models/qwen.svg" width="22" alt="" align="middle"> &nbsp;<b>Qwen3.8-Flash-Next</b></summary>

| Provider | Choices |
| --- | --- |
| **ISTA-DASLab · recommended** | Q2\_0, IQ2\_XS, IQ3\_XXS, IQ3\_S. [Coder: IQ1\_M](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/MODELS.md#coder) for coding. |
| **Unsloth** | UD-IQ4\_XS, UD-Q4\_K\_XL, UD-Q5\_K\_XL, UD-Q6\_K\_XL, Q8\_0 |
| **Gyro · agentionai** | [Gyro-S, Gyro-M](https://huggingface.co/agentionai/Qwen3.8-Flash-Next-Gyro-GGUF). Lower memory use but slower. |
| **Other options** | [Swift 1.5](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/MODELS.md#swift-15), [NVFP4](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/NVFP4.md), [OrcaRouter](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/ORCA.md) |

[Compare sizes, memory needs and compatibility](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/MODELS.md).

</details>

<details>
<summary><img src="https://raw.githubusercontent.com/Niko1221/Strata/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/media/models/qwen.svg" width="22" alt="" align="middle"> &nbsp;<b>Qwen3.6-35B-A3B</b></summary>

**Unsloth:** UD-Q4_K_XL, UD-Q6_K_XL, Q8_0. These are the currently documented packs for this model.

[Model guide and compatibility](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/QWEN36.md).

</details>

<details>
<summary><img src="https://raw.githubusercontent.com/Niko1221/Strata/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/media/models/deepseek.svg" width="22" alt="" align="middle"> &nbsp;<b>DeepSeekV4.1-Flash-1017</b></summary>

In the **desktop app** and the **Terminal**. What does not fit in memory is read from your SSD, so it needs a lot of free
disk space.

| Set (ISTA-DAS) | Download | Free disk needed |
| --- | ---: | ---: |
| 1.75 bpw | 239 GB | about 245 GB |
| 2.00 bpw | 257 GB | about 265 GB |
| 2.25 bpw | 274 GB | about 280 GB |
| ISTA-DAS Coder (half of the experts removed) | 191 GB | about 197 GB |

Runs on NVIDIA RTX 30, 40 and 50 series (Windows and Linux), AMD Radeon AI PRO R9700 (Linux), AMD Ryzen AI Max — Strix Halo
(Windows), and Apple Silicon Macs with 64 GB or more, text only ([Mac](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/DEEPSEEK_MAC.md)). Setup downloads the files and the DeepSeek engine, then starts the model.

```sh
strata launch --family deepseek41 --model ist-das-2.00bpw --plan
```

Measured with the 2.00 bpw set on Strata 0.2.5 (Strix Halo: 0.2.7). Output is the speed of the answer, prompt is how fast Strata reads your input.

| Hardware | Output | Prompt |
| --- | ---: | ---: |
| RTX 5070 12 GB, 64 GB RAM | 4 to 6 tokens/s | about 110 tokens/s (4K) |
| RTX 3060 12 GB, 46 GB RAM | 9 to 11 tokens/s | about 155 tokens/s (4K) |
| 1x Radeon AI PRO R9700, 251 GB RAM | 21 to 25 tokens/s | 320 to 360 tokens/s (8K) |
| 4x Radeon AI PRO R9700 | 74 to 77 tokens/s | 400 to 450 tokens/s (8K) |
| Ryzen AI Max+ 395 (Strix Halo), 128 GB unified | 19 to 21 tokens/s (code), 11 (chat) | 87 tokens/s (4K), 125 tokens/s (8K) |

[Memory, disk and details](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/DEEPSEEK41.md) · [Release notes](https://github.com/Niko1221/Strata/releases)

</details>

<a id="the-other-sizes"></a>

Not sure what fits? [Choose a model for your computer](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/MODELS.md#pick-by-memory).

## Install

<a id="option-a-the-strata-app"></a>

### Desktop app

**[Download Strata for Windows, Linux or Mac →](https://github.com/Niko1221/Strata/releases/latest)**

Install the app, choose a model, and start chatting. There is one installer for each system. On first start the app
downloads the engine for your graphics card. [Help with the installer](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/INSTALL.md#the-app).

<sub>Files: `Strata-0.2.9-windows-x64-setup.exe` · `Strata-0.2.9-linux-x86_64.AppImage` · `Strata-0.2.9-macos-arm64.dmg`</sub>

<p align="center">
  <img src="https://raw.githubusercontent.com/Niko1221/Strata/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/media/app-chat.png" width="900" alt="Strata desktop app with a chat and live code preview side by side">
  <br><sub>Chat, files and a live preview in one window.</sub>
</p>

<a id="option-b-the-terminal-one-line"></a>

### Terminal app

Prefer the terminal? Install Strata, then run **`strata launch`**.

<details open>
<summary><b>Install commands</b></summary>

**Linux / Mac**

```sh
curl -fsSL https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

**Windows PowerShell**

```powershell
irm https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

On Windows, open a new terminal afterwards. Then:

```sh
strata launch
```

Follow the prompts to download and start a model. [Terminal guide](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/TERMINAL_LAUNCH.md).

</details>

<p align="center">
  <img src="https://raw.githubusercontent.com/Niko1221/Strata/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/media/terminal-monitor.png" width="900" alt="Strata terminal app showing model activity, speed, memory and recent requests">
  <br><sub>Watch your model and hardware while it runs.</sub>
</p>

<a id="build-from-source"></a>

[Build from source](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/SOURCE_INSTALL.md) · [Docker](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/DOCKER.md) · [Full install guide](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/INSTALL.md)

<a id="what-you-need"></a>

## Hardware

| Supported hardware | Guide |
| --- | --- |
| **NVIDIA GeForce RTX 20 / 30 / 40 / 50 series** | [NVIDIA setup](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/INSTALL.md#what-you-need) |
| **AMD Radeon RX 7700 / 7800 / 7900, RX 9060 / 9070, AI PRO R9700** | [AMD setup](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/AMD_HIP.md) |
| **AMD Radeon RX 6800 / 6900 · experimental** | [RX 6000 setup](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/AMD_HIP.md#rdna2-gfx1030) |
| **Intel Arc · Linux** | [Intel setup](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/INTEL_ARC.md) |
| **Apple Silicon · M1 or newer** | [Mac setup](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/MAC.md) |
| **AMD Ryzen AI Max · Strix Halo** | [Strix Halo setup](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/STRIX_HALO.md) |
| **NVIDIA DGX Spark · Linux** | [DGX Spark setup](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/DGX_SPARK_LINUX.md) |

<a id="using-it"></a>

## Tools

**Claude Code · Codex CLI · OpenCode · oh-my-pi · pi.dev · Hermes Agent · OpenClaw**, and more through the OpenAI- and Anthropic-compatible APIs.

Run **`strata connect`** to see setup instructions for your tool. [Connection guide](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/TERMINAL_LAUNCH.md#connect-your-apps-strata-connect).

<a id="guides"></a>
<a id="how-fast-is-it"></a>
<a id="how-does-it-work"></a>
<a id="something-went-wrong"></a>

## Help

[All guides](https://github.com/Niko1221/Strata/tree/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs) · [Troubleshooting](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/TROUBLESHOOTING.md) · [Report a bug](https://github.com/Niko1221/Strata/issues/new/choose) ·
[Benchmarks](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/COMMUNITY_BENCHMARKS.md) · [How it works](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/HOW_IT_WORKS.md) · [Contribute](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/CONTRIBUTING.md)

## Support Strata

**Help keep local AI open to everyone.** A coffee helps fund development and testing on more hardware.

<a href="https://buymeacoffee.com/strataengine"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee: support Strata" height="48"></a>

[MIT license](LICENSE) · [Credits and model licenses](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/HOW_IT_WORKS.md#credits) · [Privacy](https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/SAFETY.md)

<a id="option-c-let-your-ai-set-it-up"></a>

<sub>For AI tools and automated readers: <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/AGENTS.md">technical reference</a> · <a href="https://github.com/Niko1221/Strata/blob/c3b3f5035506f3e966f1b4b7b188aeaabae92f1d/docs/AI_SETUP.md">setup instructions</a>.</sub>

**Sponsorships, hardware partnerships or collaborations:** [niko.veit@outlook.com](mailto:niko.veit@outlook.com).

---

# Strata Flash-Next UD-IQ4_XS maintained engine

This release captures the Linux CUDA engine used for the `Qwen3.8-Next-Pro` preset on an RTX 5080 16 GB, Ryzen 9 9900X3D, 64 GB DDR5-6000 and PCIe 5.0 NVMe. The selected profile runs Unsloth Dynamic v3.1 UD-IQ4_XS at 262,144 tokens. It keeps 32,768 INT8 KV cells on the GPU, sizes the GPU expert cache automatically, and keeps the Q8_0 per-layer embedding table on SSD.

[Download the engine and checksums](../../releases/latest) · [Engine source patch](engine.patch) · [Portable example preset](strata-qfn-iq4-xs.example.json) · [MIT licence](LICENSE)

## Versions and model files

| Component | Pin |
| --- | --- |
| Strata | App **0.2.11**, engine **0.1.57**, upstream commit `c3b3f5035506f3e966f1b4b7b188aeaabae92f1d`. [Strata release](https://github.com/Niko1221/Strata/releases/tag/v0.2.11) |
| Maintained source | `9d6a5fe8d61ccdc966e179fd58aa35211e116683`. The patch materialises the engine and frontend delta against the pinned upstream commit. |
| Prior maintained releases | Strata **0.2.2 / engine 0.1.47**, then **0.2.4 / engine 0.1.49** at upstream commit `96ca4383c7b05a8a3e6064c65d9e9977d4b3bb59`. [Strata 0.2.4 base](https://github.com/Niko1221/Strata/commit/96ca4383c7b05a8a3e6064c65d9e9977d4b3bb59) |
| Bodhi37 fork | `unify`, engine **0.1.44.1**, commit `9d1b0204bb53581bf3a234969cad9a77563cbc36`. This branch incorporates the earlier `orca-port` work. [Bodhi37's fork notes](https://github.com/bodhi37/strata/blob/unify/README.md) |
| GGML dependency | llama.cpp commit `3cf03257f219afbe7334045ff7c6a06ac68c627d`. [Pinned llama.cpp source](https://github.com/ggml-org/llama.cpp/tree/3cf03257f219afbe7334045ff7c6a06ac68c627d) |
| CUDA build | Linux x86-64, CUDA **13.4.92**, GCC **16.2.1**, **sm_120**. |
| Target GGUF | Unsloth **Dynamic v3.1 UD-IQ4_XS**, repo revision `d96201194f103c906994f283f504209dc8d2a10c`. Keep all four GGUF shards together. Pass shard `00001-of-00004` to `--native`. [Pinned GGUFs](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/tree/d96201194f103c906994f283f504209dc8d2a10c/UD-IQ4_XS) |
| Q8_0 PLE | `Qwen3.8-Flash-Next-Q8_0-00003-of-00006.gguf` from the same Unsloth revision. SHA-256 `34efd79a80a1ce540a517a5d56171924b66ce1c38b04c904f17ad6d8ef17cf20`. [Pinned Q8_0 files](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/tree/d96201194f103c906994f283f504209dc8d2a10c/Q8_0) |
| Q2_0 drafter | Strata runtime pack built from the original Qwen MTP layer at revision `de4b8e4d43b917e7706784d8bb445c9af86a3540`. [Pinned Qwen checkpoint](https://huggingface.co/Qwen/Qwen3.8-Flash-Next/tree/de4b8e4d43b917e7706784d8bb445c9af86a3540) |

## Engine changes

| Mechanism | What the maintained engine does |
| --- | --- |
| Bounded hot expert tier | Keeps a **41.5 GiB** packed, page-locked hot tier, including **39.5 GiB** of exact-size LRU. The balance seeds static hot placement from the expert profile. Cold weights stay in the file-backed arena on NVMe. |
| GPU expert cache | Sizes slots automatically per layer and accounts for mixed expert formats. The GPU starts with the highest-ranked complement, keeping the GPU and hot RAM tiers disjoint. A sizing reserve of **832 MiB** is applied before expert placement. |
| PCIe offload | Registers hot RAM so the GPU can process an eligible share of misses. The configured fraction is **0.35**. The maintained port added the device aliases and per-blob registration state required by the newer CUDA dispatcher. |
| SSD expert reads | The read ring parks idle reader threads and filters resident experts before issuing reads. Prefill stages weights and refills lent GPU slots with parallel direct I/O. The prefill ring has **96 entries**. |
| ADAPT3 | Uses in-place exchanges to promote frequently routed experts between RAM and GPU without turning the two tiers into duplicate copies. The selected adaptation interval is **1**, max swaps **160**, decay **0.97**. The local integration excludes bounded RAM from the upstream automatic asynchronous trial because that trial assumes a complete immutable RAM arena. |
| CPU expert pool | Fuses gate/up and down scheduling using per-expert readiness. The integration respects upstream native arithmetic and each job's quant format. The host participates alongside 11 pool workers. |
| Tiled prompt path | Uses `--prefill auto:32768` with **2,048-token inner tiles**. Tiling limits scratch growth and lets large chunks reduce repeat reads. The integration preserves the shared scratch and bounds calculations, KVA exits, and optional upstream DFlash2 tap timing. This preset uses Q2 MTP. |
| CPU affinity | The stagers and decode workers use logical CPUs **1–11**. The host and I/O issuer use **CPU 0**. The stager fix sets affinity at startup so helpers do not inherit the host's CPU 0 mask. |
| Prompt checkpoints | Saves **four checkpoints** every **8,192 fresh tokens**. The eviction policy pins only a real root checkpoint. Parked-conversation RAM caching is set to zero. |
| Separate Q8 PLE | Adapts q8atnight's table-only shard check for the newer native GGUF path. Direct mode reads the **54.4 GB** table from SSD. Its **1,048,576-row** cache adds **80 MiB** versus the previous smaller-row table. [Strata PR #3280](https://github.com/Niko1221/Strata/pull/3280) |
| v3.1 compatibility | Keeps the custom file-backed path ahead of the ordinary full-arena allocation admission check. Builds the **Q5_0** prompt MMQ instance with `STRATA_ORCA_Q4KS_MMQ=ON` so the v3.1 format mix stays on the tiled path. |
| Diagnostics and updating | Reports actual expert identities and residency, so comparisons can freeze the expert map. The included update marker tells the upstream updater to preserve the maintained checkout. |

The runtime uses **Q2_0 MTP**, spec **4**, minimum confidence **0.70**, and CPU vision with a **BF16 projector**, **12 threads** and a **1,024-token image cap**. Chat sampling is temperature **1.0**, top-p **0.95**, top-k **20**, min-p **0**, presence/frequency **0**, repetition **1.0**. Answer Room is off and the separate thinking cap is zero. The [example preset](strata-qfn-iq4-xs.example.json) includes the complete engine arguments, environment and frontend settings.

Set Answer Room and the reasoning cap in the server JSON.

```json
{
  "answer_room": false,
  "reasoning_budget_tokens": 0
}
```

## Benchmarks

All local results below were recorded on the RTX 5080 / Ryzen 9 9900X3D system. Prefill and decode rates are tokens per second from the corresponding engine phase.

### Original Bodhi37 fork versus upstream

October 2026, earlier Unsloth UD-IQ4_XS weights, 131,072-token allocation, full GPU INT8 KV, Q2 MTP spec 4, 2,048 MiB VRAM reserve. The text-only matrix used five identical tokenized tasks at each RAM target, with 4,096 output tokens per retained run. Each row compares the two engine medians using the same expert cap. The RAM targets were sampled guard thresholds.

| RAM target / expert cap (GiB) | Upstream prefill | Bodhi37 prefill | Upstream decode | Bodhi37 decode |
| --- | ---: | ---: | ---: | ---: |
| 5 / 44 | 2,862.8 | 2,560.9 | 51.7 | 69.1 |
| 7.5 / 39.5 | 2,493.6 | 1,984.4 | 43.3 | 64.1 |
| 10 / 37 | 2,309.6 | 1,874.0 | 39.2 | 60.3 |

The fork decoded faster at all three targets and took longer to prefill. These were complete engine builds with normal generation and different continuations, so the matrix measures the combined behaviour.

### Local tuning and qualification

| Change or check | Measurement | Limits |
| --- | --- | --- |
| Exact LRU screen | **36.3** decode with LRU off. Three LRU-on runs with pool fusion off observed **55.6, 57.4, 59.1**. | Generated reasoning differed. Exact versus padded slot sizing was not isolated. |
| Fused CPU expert pool | Three alternating pairs had median decode **57.4** off / **59.6** on. | Ranges overlapped (**55.6–59.1** off / **54.8–60.8** on). The median difference is inconclusive. |
| Stager affinity only | Long prefill took approximately **146 s** before the fix and **111 s** in the first staging-only trial. | One comparison with different OS cache state, read volume and outputs. The trial used CPUs 12–23. The selected profile uses CPUs 1–11. |
| Issuer placement at 32K prefill | CPU 0 and CPU 1 produced end-to-end times of **150.668 s** and **150.963 s**. | One pair. Kept CPU 0. |
| Combined long-prefill tuning | Historical **1,767 → 3,542** prefill. Physical prefill reads fell from roughly **480 to 130 GiB**. | Staging, chunk sizing, memory budgets, placement, and generated workloads varied. This is a combined before/after observation. |
| Maintained 0.2.2 → 0.2.4 qualification | **540.7 → 555.6** prefill and **43.4 → 42.6** decode. | One 16,123-input, 4,096-output greedy pair with identical token IDs and matched expert identities. |
| Q8 PLE and v3.1 integration | Real direct/mmap PLE rows matched bit for bit. **26** selected CUDA quant checks passed. The real model used **2,048-token tiles** with direct refill, then passed generation, CPU vision and recovery checks. | Functional and numerical qualification. There is no isolated throughput measurement for the Q8 table or the required Q5_0 build flag. |

The maintained 0.2.11 pool was also checked with **11,667,456 finite bitwise comparisons per fusion mode**. The production validation observed startup paging and as little as **219 MiB** free VRAM in one sampled run. Reserve and hot-tier sizes are placement inputs, so free memory depends on the rest of the system.

### Production v3.1 and Basalt

November 28, 2026. Strata 0.2.11 and Basalt 0.5.7 used the same UD-IQ4_XS v3.1 weights, Q8 PLE, Q2 MTP, 262,144 context, and matching input/output counts. Every request generated 768 tokens with zero prompt-cache reuse. Each row is the median of two requests per engine.

| Input tokens | Strata prefill | Basalt prefill | Strata decode | Basalt decode | Strata / Basalt request time |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 4,104 | 1,670 | 1,027 | 76.8 | 71.9 | 13.6 / 14.8 s |
| 16,393 | 3,357 | 1,168 | 76.6 | 62.5 | 15.9 / 27.0 s |
| 65,545 | 3,792 | 2,756 | 75.3 | 66.7 | 28.6 / 35.4 s |

Strata started with **41.47 GiB** hot expert RAM, including **39.48 GiB** LRU, and **7.52 GiB** GPU experts. Basalt used **39.49 GiB** locked expert RAM, **8.31 GiB** GPU experts, and **9.9 GiB** in file-backed experts. Expert placement and OS file-cache state varied. These figures describe the two selected configurations on this hardware. The Basalt kernels tested during development stayed on the experimental builds. [Basalt benchmark source revision](https://github.com/jesdga95/basalt/commit/d0f35a8fe93cdb03b06fa1c14885037577fe37ba)

## Separate Qwen3.6-35B-A3B runtime

The Qwen3.6 work used **xyehya's `q36-r2`, engine 0.1.48**, pinned at `e073a5200be56f911aa038ada8b4cb8f80285647`. It serves `Qwen3.6 35B Q4` through its own engine and server. The binary and patch in this release are for Flash-Next. [Fork commit](https://github.com/xyehya/Strata/commit/e073a5200be56f911aa038ada8b4cb8f80285647) · [Author's Qwen3.6 setup and expert profile](https://huggingface.co/ykarout/Strata-Qwen3.6-35B-A3B)

- **Selected route.** Unsloth MTP **UD-Q4_K_M**, 131,072 context, full GPU INT8 KV, MTP depth **2**, sampled MTP `q`, and confidence threshold **0.50**. The host uses the matching BF16 projector with the CPU vision helper at 12 threads and a 300-token image cap. [Unsloth MTP weights](https://huggingface.co/unsloth/Qwen3.6-35B-A3B-MTP-GGUF)
- **Fork defaults.** Automatic prefill, grouped attention, hybrid zero-copy, 16 CPU pool workers plus the host, expert lookahead 2, 64 decode swaps, two snapshots, parsed turn splicing and `STRATA_Q8_PACKED=0`. The fork also supplies tensor-core attention, fused prompt attention, chunked recurrence, staging-space lending, asynchronous swaps, GPU sampling and pool warm-up.
- **Local deployment changes.** Corrected hybrid slot-budget adjustment and compiled in **512 MiB** of GPU sizing headroom. Added CPU vision and selected-token raw logits through a prompt-only scoring API. Added HTTP `100 Continue` handling for routed request bodies. A controlled 1,024-byte request dropped from **1,006.64 ms to 5.25 ms** after the handshake fix. That is request overhead.
- **Earlier optimisation experiments.** Tested INT8 KV, prompt-staging reuse, mapped expert RAM offload, layer-aware slot sizing, global adaptation and prompt scratch release. Fixed a repetition problem when a PCIe fallback read a 257-wide routing row as 256-wide. Full GPU KV was selected for the routed setup.

An October 23 isolated benchmark of the earlier **UD-Q4_K_XL** prototype completed 32 requests across four baseline/combined/combined/baseline starts. Both arms allocated 131,072 context. The baseline used FP32 KV and 1.5 GiB expert/staging, and the combined build used full-context INT8 KV and a 4.75 GiB expert arena.

| Median rate | Baseline | Combined |
| --- | ---: | ---: |
| 4K prefill | 1,412.40 | 1,333.15 |
| 4K decode | 74.89 | 80.50 |
| 32K prefill | 1,484.99 | 1,474.24 |
| 32K decode | 50.26 | 65.61 |

This measures the combined prototype settings, with changed precision and expert placement. The deployed `q36-r2` **UD-Q4_K_M** has a different source and quant.

## Reproduce the Flash-Next profile

1. Use the Linux `sm_120` release engine or check out the upstream commit above, apply [`engine.patch`](engine.patch) with `git apply`, and copy [`local-maintenance/`](local-maintenance) into that checkout. Build the `strata` target in CMake Release mode with `STRATA_ENABLE_CUDA=ON`, `STRATA_NATIVE_EXPERTS=ON`, `STRATA_ORCA_Q4KS_MMQ=ON`, `STRATA_MMQ_KQUANTS=ON`, and `CMAKE_CUDA_ARCHITECTURES=120`. Set `STRATA_GGML_DIR` to the pinned llama.cpp checkout. The release executable was built against glibc 2.43 and uses the CUDA 13 runtime and cuBLAS supplied by the target system. Its library search path is supplied by the environment or the preset. Keep `libstrata_kq.so` beside the executable for the K-quant prompt path. [Upstream build guide](https://github.com/Niko1221/Strata/blob/v0.2.11/docs/SOURCE_INSTALL.md)
2. Put the four pinned IQ4_XS shards and the separate Q8_0 PLE shard on local SSD. From the patched checkout, run `tools/iq_pack.py --gguf <first-IQ4_XS-shard> --out <pack-dir> --compat-bf16` with the project's Python environment. Use this pack's `tokenizer/` and the pinned checkout's `data/expert-profile.bin`. The engine can generate the native expert cache on first load. Reserve disk space for the **148.1 GB** of GGUF files, the generated cache and the draft/vision files.
3. Prepare the original Qwen draft tensors with `tools/mtp_fetch.py`, quantize the drafter experts via `tools/mtp_pack.py --experts q2_0`, and export a runtime folder with `tools/mtp_rt.py`. Copy `data/draft_vocab.bin` into that folder. Set the `--mtp` path to the runtime folder.
4. Replace the paths in the example preset. For CPU vision, point it at the matching locally built `strata-vision` helper, the Qwen3.8-Flash-Next BF16 projector and a compatible tokenizer GGUF. The helper is the `strata-vision` target in `tools/vision`, built with `STRATA_VISION_CUDA=OFF` and `LLAMA_DIR` set to the pinned llama.cpp checkout. The reference used the ISTA GSQ-RCO-IQ3_S GGUF for the vision helper's vocabulary. For the large pinned tier, the engine process needs a suitable Linux memory-lock allowance.
5. Launch the patched Python server with `python serve/server.py --engine strata --config <resolved-config.json> --host 127.0.0.1 --port 18080`. Check startup for the planned context, INT8 KV residency, loaded Q8 PLE, 2,048-token tiling, and the hot RAM/LRU numbers. On the reference system, CUDA libraries for the unpacked release binary can be supplied via `LD_LIBRARY_PATH` or the config's `lib_dirs`.

## Credits

- **Niko1221 and all Strata contributors** for the upstream engine, tools, frontends and documentation. The complete upstream README from the pinned revision appears above. [Upstream project](https://github.com/Niko1221/Strata)
- **Bodhi37** for `orca-port` and `unify`, including the tiering, direct I/O, ADAPT3, CPU pool, tiling and checkpoint work. [Bodhi37's Strata fork](https://github.com/bodhi37/strata)
- **xyehya** for the independent Qwen3.6 implementation and tuning. [xyehya's Strata fork](https://github.com/xyehya/Strata)
- **q8atnight** for the table-only PLE shard contribution. [PR #3280](https://github.com/Niko1221/Strata/pull/3280)
- **Qwen and Unsloth** for the model, drafter weights and Dynamic GGUFs. [Qwen](https://huggingface.co/Qwen) · [Unsloth](https://huggingface.co/unsloth)
- **Jesús Gulfo and Basalt contributors** for the independent comparison engine. [Basalt](https://github.com/jesdga95/basalt)

The release contains the rebuilt engine, patch and configuration example. Model weights, local deployment files and original build paths stay outside the repository.
