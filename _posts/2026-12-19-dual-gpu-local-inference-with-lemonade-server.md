---
layout: post
title: "Running Dual-GPU Local Inference in Vigil with Lemonade Server and Bifrost"
date: 2026-12-19
author: "John Van Lowe"
category: "Tutorial"
tags: [lemonade-server, bifrost, local-llm, gpu, configuration, self-hosted]
excerpt: "Serve Vigil's triage and investigation models from one Lemonade Server instance with Vigil's new Lemonade (AMD) provider preset: each model pinned to a GPU, with tool calling, verified GGUF weights, and GPU telemetry from two build hosts."
image:
  path: /assets/blog/2026-12-19-dual-gpu-local-inference-with-lemonade-server/vigil-lemonade.jpg
  width: 1344
  height: 756
  alt: "Running dual-GPU local inference in Vigil with Lemonade Server and Bifrost: Vigil SOC and Lemonade Server joined through the Bifrost gateway, with GPU 0 for triage and GPU 1 for investigation"
---

![Running dual-GPU local inference in Vigil with Lemonade Server and Bifrost: Vigil SOC and Lemonade Server joined through the Bifrost gateway, with GPU 0 for triage and GPU 1 for investigation](/assets/blog/2026-12-19-dual-gpu-local-inference-with-lemonade-server/vigil-lemonade.jpg)

Vigil now has a native **Lemonade (AMD)** provider preset in the UI and a `lemonade/*` route profile in the Bifrost gateway. Both are on `main` today ([#6496](https://github.com/Vigil-SOC/vigil/pull/6496)), so they are in the daily beta, and they ship in the next release. They are not in v1.4.1.

With the preset, you no longer juggle several Ollama daemons on different ports to keep two models resident. One [Lemonade Server](https://lemonade-server.ai) instance manages every card in the box, exposes one OpenAI-compatible endpoint, and keeps each model pinned to the GPU you choose.

This guide walks through the setup we use for [Vigil](https://vigilsoc.org), end to end. Along the way it covers a few practical systems topics: **fetching and verifying GGUF weights by content hash**, **pinning models to specific GPUs (and picking the right llama.cpp backend for older cards)**, **configuring Vigil's UI**, and **validating GPU throughput** with the right telemetry tools, for both NVIDIA and AMD hardware.

---

## Architecture overview

Vigil and its [Bifrost](/docs/bifrost/) LLM gateway run on the SOC host. Local inference runs on a separate GPU node. Vigil splits work across two local models. We used small models so we could test on a wide range of cards:

* **`qwen2.5-7b`** (Q4_K_M) → Vigil **Triage** and **Summarization**: short, structured, forced tool calls.
* **`hermes3-8b`** (Q4_0) → Vigil **Investigation** and **Chat**: longer, multi-step answers with optional tool calls.

To show both deployment shapes, we built the inference node twice:

| Build host | Hardware | Lemonade layout |
| :--- | :--- | :--- |
| **Single-GPU build host** | 1× NVIDIA A100 80GB (SXM4), driver 595.91, CUDA 13.2, Ubuntu 24.04 container | Lemonade `v2026.51.5`, `llamacpp:cuda` (`b12973`). **Both models pinned on `CUDA0`**: single-GPU consolidation |
| **Dual-GPU build host** | 2× NVIDIA Tesla P4 (Pascal, 7.5 GiB each), driver 580.159, container | Lemonade `v2026.50.7`, `llamacpp:vulkan` (`b12973`). **One model per card**: `qwen2.5-7b` → `Vulkan0`, `hermes3-8b` → `Vulkan1` |

Each model runs with a **65,536-token (64k) context**, the minimum the Lemonade preset in Vigil asks for, with Flash Attention and a Q8_0-quantized KV cache. Lemonade binds `127.0.0.1:13305` and requires an API key. Reporting stays on a cloud model (for example Vertex AI `gemini-3.7-flash`) through Bifrost.

```text
Vigil
  ├── triage / summarization  ──▶ Bifrost ──▶ http://<inference-host>:13305/v1 (lemonade, API key)
  │                                  route_profile: forced_tool=only_tool
  │                                  ├── lemonade/qwen2.5-7b ──▶ llama-server :8001 ──▶ GPU 0
  └── investigation / chat    ──▶    └── lemonade/hermes3-8b ──▶ llama-server :8002 ──▶ GPU 1
                                         (single-GPU host: both llama-server processes share CUDA0)
```

---

## Step 1: Prepare the inference host and fetch verified model weights

If the box ran Ollama before, stop and disable it first, so Lemonade Server has the GPUs to itself:

```bash
systemctl disable --now ollama.service
nvidia-smi   # Confirm no compute processes remain on any GPU
```

### Install Lemonade Server

Both build hosts are GPU containers without systemd, so we used Lemonade's self-contained "embeddable" Linux tarball, pinned to a version and checked against its published SHA-256 before extracting:

```bash
LEMONADE_VERSION=2026.51.5
ASSET=lemonade-embeddable-${LEMONADE_VERSION}-ubuntu-x64.tar.gz
curl -fsSLO https://github.com/lemonade-sdk/lemonade/releases/download/v${LEMONADE_VERSION}/${ASSET}
echo "<sha256-from-release-page>  ${ASSET}" | sha256sum -c
install -d /opt/lemonade && tar -xzf "${ASSET}" -C /opt/lemonade
ln -sfn /opt/lemonade/lemonade-embeddable-${LEMONADE_VERSION}-ubuntu-x64 /opt/lemonade/current
ln -sf /opt/lemonade/current/lemonade /opt/lemonade/current/lemond /usr/local/bin/
```

On a regular host, the packaged `lemond.service` does the same job. In a container, a small `setsid` supervisor loop that restarts `lemond` and re-runs `lemonade load … --pinned` plays the role of systemd.

### Same weights, verified by content hash

The two GGUF files are about 4.7 GB each. We wanted *exactly* the bytes Ollama serves for `qwen2.5:7b` and `hermes3:8b`, so we pulled the blobs straight from the Ollama registry by their SHA-256 digest and verified each one before use:

```bash
install -d -m 0755 /var/lib/lemonade/models
cd /var/lib/lemonade/models

QWEN=2bada8a7450677000f678be90653b85d364de7db25eb5ea54136ada5f3933730
HERMES=c8985d236593f7a17da2a3da49588aa951a9b1e57ce97753364fbf59e63af84a

curl -fsSL -C - -o qwen2.5-7b-q4_k_m.gguf https://registry.ollama.ai/v2/library/qwen2.5/blobs/sha256:${QWEN}
curl -fsSL -C - -o hermes3-8b-q4_0.gguf  https://registry.ollama.ai/v2/library/hermes3/blobs/sha256:${HERMES}

echo "${QWEN}  qwen2.5-7b-q4_k_m.gguf" | sha256sum -c
echo "${HERMES}  hermes3-8b-q4_0.gguf"  | sha256sum -c
```

Because an Ollama blob's *name* is its SHA-256, the check proves you are serving the same weights Vigil was tuned against, with no re-quantization drift between environments.

> **Already have Ollama models on the same machine?** Skip the download and **hard-link** the blobs instead: `ln /usr/share/ollama/.ollama/models/blobs/sha256-<digest> /var/lib/lemonade/models/<name>.gguf`. A hard link is a second directory entry for the same inode. It costs no extra bytes, takes milliseconds, and the file survives a later `rm -rf` of Ollama's store, because blocks are only freed when the last link goes. Both paths must be on the same filesystem.

---

## Step 2: Configure GPU pinning and tool calling in Lemonade Server

### Pick the right backend for your GPUs

Lemonade ships several llama.cpp builds. On the A100 the choice is easy: `llamacpp:cuda`. The Tesla P4s are a good lesson. They are **Pascal (compute capability 6.1)**, and Lemonade's CUDA 13.2 llama.cpp build only targets `sm_75` and newer, so the CUDA backend can't drive them. The **Vulkan** build (`llamacpp:vulkan`, the same `b12973` llama.cpp revision) runs fine on the NVIDIA Vulkan driver. Devices are then addressed as `Vulkan0`/`Vulkan1` instead of `CUDA0`/`CUDA1`. It is also the backend you'd use on many AMD Radeon cards, alongside `llamacpp:rocm`.

```bash
# Single-GPU build host (A100)
lemonade backends install llamacpp:cuda
# Dual-GPU build host (Tesla P4, Pascal)
lemonade backends install llamacpp:vulkan

# Keep Lemonade on loopback and allow two LLMs resident at once
lemonade config set host=127.0.0.1 max_loaded_models=2
```

> **Security note:** Both build hosts are on public networks, so `lemond` listens on **`127.0.0.1` only** and is started with `LEMONADE_API_KEY` set. The key lives in a `0600` root-owned file and is never echoed. Unauthenticated requests get a `401`. Vigil's Bifrost reaches the server over an SSH tunnel:
>
> ```bash
> ssh -N -L 13305:127.0.0.1:13305 -p <ssh-port> root@<build-host>
> ```
>
> On a private LAN you can bind `0.0.0.0` instead, but keep the API key.

> **Note on Hermes 3 tool calling:** The chat template embedded in Ollama's `hermes3:8b` GGUF doesn't declare OpenAI tool calling cleanly for `llama-server`, so raw `<tool_call>` XML can leak into message content. Put a clean Hermes 3 Jinja template at `/var/lib/lemonade/models/hermes3-tool.jinja` (it renders `tools` into a `<tools>` block and wraps calls in `<tool_call>` tags) and pass `--chat-template-file`, and you get structured `tool_calls` back.

Register both local GGUF files through Lemonade's API, so they show up with clean model IDs (`qwen2.5-7b` and `hermes3-8b`) on `/v1/models`:

```bash
export LEMONADE_API_KEY="$(cat /etc/lemonade/api_key)"
AUTH="Authorization: Bearer ${LEMONADE_API_KEY}"

curl -sS -X POST http://127.0.0.1:13305/api/v1/models/register \
  -H "$AUTH" -H "Content-Type: application/json" \
  -d '{
    "model_name": "user.qwen2.5-7b",
    "recipe": "llamacpp",
    "source": "local_path",
    "checkpoint": "/var/lib/lemonade/models/qwen2.5-7b-q4_k_m.gguf",
    "labels": ["chat", "tool-calling"]
  }'

curl -sS -X POST http://127.0.0.1:13305/api/v1/models/register \
  -H "$AUTH" -H "Content-Type: application/json" \
  -d '{
    "model_name": "user.hermes3-8b",
    "recipe": "llamacpp",
    "source": "local_path",
    "checkpoint": "/var/lib/lemonade/models/hermes3-8b-q4_0.gguf",
    "labels": ["chat", "tool-calling"]
  }'
```

### Load, pin, and save per-GPU options

`--llamacpp-device` decides which GPU each model lands on, `--pinned` keeps it from being evicted, and `--save-options` stores the settings, so a plain `lemonade load <model> --pinned` restores them after a restart. **Flash Attention** and a **Q8_0 KV cache** keep the 64k context affordable:

```bash
COMMON="--flash-attn on --cache-type-k q8_0 --cache-type-v q8_0 --split-mode none"

# One model per card (dual-GPU build host, Vulkan backend)
lemonade load qwen2.5-7b --llamacpp vulkan --llamacpp-device Vulkan0 --ctx-size 65536 \
  --llamacpp-args "$COMMON" --save-options --pinned

lemonade load hermes3-8b --llamacpp vulkan --llamacpp-device Vulkan1 --ctx-size 65536 \
  --llamacpp-args "$COMMON --chat-template-file /var/lib/lemonade/models/hermes3-tool.jinja" \
  --save-options --pinned

# Single-GPU consolidation (A100): the same commands with --llamacpp cuda and
# --llamacpp-device CUDA0 for BOTH models.
```

`--split-mode none` stops llama.cpp from spreading one model's layers across several GPUs. That is what you want when each card owns one model.

> **Mind the VRAM on 8 GB cards.** Doubling the context doubles the KV cache. By our estimate from the model shapes, `hermes3-8b`'s Q8_0 KV cache grows from about 2.1 GiB at 32k to about 4.3 GiB at 64k, which takes the process from the ~6.5 GB we measured to roughly 8.6 GB. That does not fit a 7.5 GiB Tesla P4. `qwen2.5-7b` (about 1.9 GiB of KV cache at 64k) still fits. On 8 GB-class cards, give `hermes3-8b` a card with more memory, or try `--cache-type-k q4_0 --cache-type-v q4_0` and check with `gpustat` that it fits. The A100 has room to spare.

To make both models reload and pin after a reboot, add a small `ExecStartPost` drop-in to `lemond.service` (or a step in your container supervisor) that waits for `/api/v1/health` and runs `lemonade load <model> --pinned` for each model.

The health endpoint shows what was actually applied. This capture is from the single-GPU build host at 2026-12-19 16:16 UTC, trimmed, and was taken before we moved the context from 32k to 64k:

```json
{
  "status": "ok",
  "version": "2026.51.5",
  "all_models_loaded": [
    { "model_name": "qwen2.5-7b", "pinned": true, "backend_url": "http://127.0.0.1:8001/v1",
      "recipe_options": { "ctx_size": 32768, "llamacpp_backend": "cuda", "llamacpp_device": "CUDA0",
        "llamacpp_args": "--flash-attn on --cache-type-k q8_0 --cache-type-v q8_0 --split-mode none --parallel 1" } },
    { "model_name": "hermes3-8b", "pinned": true, "backend_url": "http://127.0.0.1:8002/v1",
      "recipe_options": { "ctx_size": 32768, "llamacpp_backend": "cuda", "llamacpp_device": "CUDA0",
        "llamacpp_args": "--flash-attn on --cache-type-k q8_0 --cache-type-v q8_0 --split-mode none --chat-template-file /var/lib/lemonade/models/hermes3-tool.jinja --parallel 1" } }
  ]
}
```

With `--ctx-size 65536`, `ctx_size` reads `65536`.

---

## Step 3: Add Lemonade Server in the Vigil UI

The **Lemonade (AMD)** preset fills in the provider name and a default address, and the shipped `lemonade/*` route profile sets `forced_tool: only_tool`. Lemonade's llama.cpp-backed models treat a named-function `tool_choice` as `auto`, so Vigil offers only the required tool. When you set a LAN or loopback address, Vigil also sets `allow_private_network: true` in Bifrost.

1. In Vigil, go to **Settings → AI models → Providers & Keys → Add provider**.
2. Select the **Lemonade (AMD)** preset:
   * The provider name is fixed to **`lemonade`**, so the shipped `lemonade/*` route profile applies.
   * The Base URL starts as `http://host.docker.internal:13305/v1`, which is Lemonade on the Docker host. Replace it with **`http://<inference-host>:13305/v1`**. Bifrost resolves this address, not your browser. If Bifrost reaches Lemonade through the SSH tunnel, use the tunnel's address as Bifrost sees it, and make the tunnel listen where Bifrost can reach it.
   * Our server has `LEMONADE_API_KEY` set, so turn **No API key** **off**. Leave it on only for a keyless server on a trusted LAN.
   * Click **Add**, then add the server's `LEMONADE_API_KEY` as the `lemonade` provider's key.
3. On the new **Lemonade (AMD)** card, state that it is **Self-hosted**, so Vigil's residency record and cost accounting reflect your own hardware.
4. Remove your old Ollama provider keys, then go to **Settings → AI models → Component assignments**:
   * **Triage**: `lemonade` → `qwen2.5-7b` (GPU 0)
   * **Summarization**: `lemonade` → `qwen2.5-7b` (GPU 0)
   * **Investigation**: `lemonade` → `hermes3-8b` (GPU 1)
   * **Chat default**: `lemonade` → `hermes3-8b` (GPU 1)
   * **Reporting**: keep your cloud model (for example `vertex` → `gemini-3.7-flash`)

---

## Step 4: Validate performance and monitor the GPUs

Once Vigil starts dispatching alert triage and investigations, check that the GPUs are actually busy under parallel load, and not queueing behind a single card or spilling layers into system RAM.

### Install the telemetry stack

On Ubuntu or Debian inference hosts:

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends lm-sensors nvtop btop pipx
sudo PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install nvitop
sudo PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install gpustat
sudo sensors-detect --auto
```

> **GPU-container pitfall: keep apt away from the NVIDIA userspace.** In rented GPU containers, the host injects the NVIDIA driver libraries (`libcuda`, `libnvidia-ml`), and they must match the host's kernel driver exactly. Ubuntu's `gpustat` package pulls in `python3-pynvml`, which pulls in a distro `libnvidia-compute-*` package. That package can shadow the injected libraries and break `nvidia-smi` and every CUDA app with a driver/library version mismatch. Install `gpustat` and `nvitop` with **pipx** (they bundle `nvidia-ml-py` and use the injected NVML), and add an apt pin so nothing brings the conflict back:
>
> ```bash
> printf 'Package: libnvidia-* nvidia-* python3-pynvml\nPin: release *\nPin-Priority: -1\n' \
> | sudo tee /etc/apt/preferences.d/no-nvidia-userspace
> ```

* **`lemonade status`**: works on any hardware; shows loaded and pinned models, the active backend, context size, and `ready`/`in_use` state.
* **`gpustat`**: one compact line per GPU with utilization, temperature, VRAM, and processes.
* **`nvitop`**: a terminal dashboard with SM utilization, power draw, VRAM, CPU, and memory per PID.
* **`nvtop`**: an interactive real-time TUI that supports **both NVIDIA and AMD GPUs**.
* **`nvidia-smi dmon`**: one line per second of power, temperature, SM and memory-bandwidth utilization. Good for logging a benchmark run.
* **`lm-sensors`**: CPU, NIC and NVMe temperatures under sustained load. What it shows depends on what the host exposes to the container.

### NVIDIA and AMD monitoring equivalents

Lemonade Server runs on NVIDIA CUDA, AMD ROCm and Vulkan, and AMD Ryzen AI NPUs. Here is how the monitoring tools map across vendors:

| Telemetry need | NVIDIA tool | AMD GPU / APU / NPU equivalent |
| :--- | :--- | :--- |
| **Canonical CLI** | `nvidia-smi` | **`amd-smi`** (ROCm 6+) / **`rocm-smi`** |
| **Interactive TUI** | `nvtop` | **`nvtop`** (native `amdgpu` support) |
| **Compact / per-PID stats** | `nvitop` / `gpustat` | **`amdgpu_top`** (GitHub `.deb` or `cargo install amdgpu_top`) |
| **Lightweight utilization** | `nvidia-smi dmon` | **`radeontop`** (`apt install radeontop`) |
| **Full system dashboard** | `btop` | **`btop`** (ROCm/sysfs GPU support) |
| **Ryzen AI NPU telemetry** | *N/A* | **`xrt-smi`** (AMD XDNA / XDNA 2 driver) |
| **Inference server state** | `lemonade status` | **`lemonade status`** and `GET /api/v1/health` |

We installed the AMD tools on the build hosts too, so one toolbox works on any fleet. On an NVIDIA-only box they install fine but have nothing to report. This is what they print (single-GPU build host, 2026-12-19 16:16 UTC):

```text
$ rocm-smi
cat: /sys/module/amdgpu/initstate: No such file or directory
ERROR:root:Driver not initialized (amdgpu not found in modules)

$ amd-smi version
ERROR:root:Unable to get devices, driver not initialized (amdgpu not found in modules)
AMDSMI Tool: 26.2.2+97f5574fe2 | AMDSMI Library version: 26.2.2 | ROCm version: 7.2.4

$ amdgpu_top -d
The AMDGPU driver is not loaded.

$ radeontop -d - -l 1
Failed to find DRM devices: error 2 (No such file or directory)
Can't find Radeon cards
```

That is expected. These tools read the `amdgpu` kernel driver, `/dev/kfd` and `/dev/dri`, and none of those exist without AMD hardware. On an AMD host, the same commands give you the `nvidia-smi`-style views from the table.

---

## Telemetry under load on the build hosts

To reproduce Vigil's traffic without a full SOC attached, we drove each Lemonade endpoint directly. Triage-style requests went to `qwen2.5-7b` (a Sysmon alert plus a forced `submit_triage` tool call). Investigation-style requests went to `hermes3-8b` (a case-planning prompt with `query_logs`/`lookup_ioc` tools, plus a long-form incident report). Both streams ran at the same time.

All captures below were taken on 2026-12-19 with a **32k context**, before we moved to 64k. A larger context mainly changes the VRAM each model reserves for its KV cache. It doesn't change the speed of the short requests below, which use only a small part of the window.

### 1. Lemonade Server status

*Single-GPU build host (A100 80GB), captured 2026-12-19 16:15 UTC during the mixed load.*

<div class="terminal" aria-label="lemonade status on the single-GPU build host">
<div class="terminal-bar"><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-title">single-GPU build host · A100</span></div>
<pre><code><span class="t-prompt">$</span> <span class="t-cmd">lemonade status</span>
<span class="t-same">Server is running on port 13305</span>
<span class="t-head">Property            Value</span>
<span class="t-dim">--------------------------------------------------</span>
Version             <span class="t-diff">2026.51.5</span>
WebSocket Port      <span class="t-diff">9000</span>
Max Models/Type     <span class="t-diff">2</span>

<span class="t-head">Model                         Type      Device    Recipe        Ctx      Status    Checkpoint</span>
<span class="t-dim">-----------------------------------------------------------------------------------------------------------------------</span>
<span class="t-ask">qwen2.5-7b</span> <span class="t-dim">(pinned)</span>           llm       gpu       llamacpp      32768    <span class="t-same">in_use</span>    /var/lib/lemonade/models/qwen2.5-7b-q4_k_m.gguf
<span class="t-ask">hermes3-8b</span> <span class="t-dim">(pinned)</span>           llm       gpu       llamacpp      32768    <span class="t-same">in_use</span>    /var/lib/lemonade/models/hermes3-8b-q4_0.gguf
</code></pre>
</div>

*Dual-GPU build host (2× Tesla P4), captured 2026-12-19 16:24 UTC during the mixed load. Same models and context, a different Lemonade release and backend.*

<div class="terminal" aria-label="lemonade status on the dual-GPU build host">
<div class="terminal-bar"><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-title">dual-GPU build host · 2× Tesla P4</span></div>
<pre><code><span class="t-prompt">$</span> <span class="t-cmd">lemonade status</span>
<span class="t-same">Server is running on port 13305</span>

<span class="t-head">Property            Value</span>
<span class="t-dim">--------------------------------------------------</span>
Version             <span class="t-diff">2026.50.7</span>
WebSocket Port      <span class="t-diff">9000</span>
Max Models/Type     <span class="t-diff">2</span>

<span class="t-head">Model                         Type      Device    Recipe        Ctx      Status    Checkpoint</span>
<span class="t-dim">-----------------------------------------------------------------------------------------------------------------------</span>
<span class="t-ask">qwen2.5-7b</span> <span class="t-dim">(pinned)</span>           llm       gpu       llamacpp      32768    <span class="t-same">in_use</span>    /var/lib/lemonade/models/qwen2.5-7b-q4_k_m.gguf
<span class="t-ask">hermes3-8b</span> <span class="t-dim">(pinned)</span>           llm       gpu       llamacpp      32768    <span class="t-same">in_use</span>    /var/lib/lemonade/models/hermes3-8b-q4_0.gguf
</code></pre>
</div>

`lemonade status` doesn't print the device, so check placement in `/api/v1/health` (same host and time): `qwen2.5-7b` → `vulkan` / `Vulkan0`, `hermes3-8b` → `vulkan` / `Vulkan1`, both `pinned: true`.

### 2. GPU saturation (`gpustat`, `nvitop`, `nvidia-smi dmon`)

**Single-GPU consolidation.** Both `llama-server` processes share the A100: about 5.8 GB for `qwen2.5-7b` and about 7.0 GB for `hermes3-8b`, 12.8 GB of 80 GB in total. SM utilization stays mostly between 83% and 97% (with one dip to 72%) while both streams run.

*Single-GPU build host (A100 80GB), captured 2026-12-19 16:15 UTC. Pod hostname redacted.*

<div class="terminal" aria-label="gpustat and nvitop on the single-GPU build host">
<div class="terminal-bar"><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-title">single-GPU build host · A100</span></div>
<pre><code><span class="t-prompt">$</span> <span class="t-cmd">gpustat -p -u -c</span>
<span class="t-head">&lt;build-host&gt;</span>  Sat Dec 19 16:15:53 2026  <span class="t-dim">595.91.07</span>
<span class="t-ask">[0]</span> NVIDIA A100-SXM4-80GB | <span class="t-diff">47°C</span>,  <span class="t-same">92 %</span> | <span class="t-diff">12824</span> / <span class="t-dim">81920 MB</span> | root:llama-server/7630(<span class="t-diff">5786M</span>) root:llama-server/7964(<span class="t-diff">7024M</span>)

<span class="t-prompt">$</span> <span class="t-cmd">nvitop --once --ascii</span>
<span class="t-dim">Sat Dec 19 16:15:53 2026</span>
+=============================================================================+
| <span class="t-head">NVITOP 1.7.2</span>       Driver Version: 595.91.07      CUDA Driver Version: 13.2 |
|-------------------------------+----------------------+----------------------|
| <span class="t-ask">GPU  Name        Persistence-M</span>| <span class="t-ask">Bus-Id        Disp.A</span> | <span class="t-ask">MIG M.   Uncorr. ECC</span> |
| <span class="t-ask">Fan  Temp  Perf  Pwr:Usage/Cap</span>|         <span class="t-ask">Memory-Usage</span> | <span class="t-ask">GPU-Util  Compute M.</span> |
|===============================+======================+======================|
|   <span class="t-head">0</span>  A100-SXM4-80GB        On | 00000000:CD:00.0 Off | Disabled           0 |
| N/A   <span class="t-diff">47C</span>   P0    <span class="t-diff">279W</span> / 500W |  <span class="t-diff">12824MiB</span> / 80.00GiB |     <span class="t-same">82%</span>      Default |
+===============================+======================+======================+
[ CPU: <span class="t-same">||</span> 6.8%         UPTIME: 37.0 days ]  ( Load Average: 12.79  9.43  8.22 )
[ MEM: <span class="t-ask">||||||</span> 19.1%       USED: 192.0GiB ]  [ SWP: <span class="t-dim">|</span> 0.0%                     ]

+=============================================================================+
| Processes:                                                <span class="t-dim">root@&lt;build-host&gt;</span> |
| GPU     PID      USER  GPU-MEM %SM %GMBW  %CPU  %MEM   TIME  COMMAND        |
|=============================================================================|
|   0    7630 C    root  <span class="t-diff">5786MiB</span>  37    15  1074   0.1  12:28  /var/lib/lem.. |
|   0    7964 C    root  <span class="t-diff">7024MiB</span>  54    21 273.6   0.1  12:26  /var/lib/lem.. |
+=============================================================================+
</code></pre>
</div>

The per-process `%SM` column is the interesting part: `qwen2.5-7b` (PID 7630) and `hermes3-8b` (PID 7964) split one GPU's streaming multiprocessors between them. Host RAM and load average reflect the shared physical machine, not Lemonade.

*Single-GPU build host (A100 80GB), `nvidia-smi dmon -s pucm`, 2026-12-19 16:15 UTC, the first 8 of 20 one-second samples (load starts at sample 2).*

```text
# gpu    pwr  gtemp  mtemp     sm    mem    enc    dec    jpg    ofa   mclk   pclk     fb   bar1   ccpm
# Idx      W      C      C      %      %      %      %      %      %    MHz    MHz     MB     MB     MB
    0     84     38     49      0      0      0      0      0      0   1593   1140  12825  12825      0
    0    282     45     53     92     39      0      0      0      0   1593   1410  12825  12825      0
    0    281     46     55     89     38      0      0      0      0   1593   1410  12825  12825      0
    0    285     47     55     95     40      0      0      0      0   1593   1410  12825  12825      0
    0    258     47     54     83     35      0      0      0      0   1593   1410  12825  12825      0
    0    265     47     54     89     38      0      0      0      0   1593   1410  12825  12825      0
    0    290     47     55     89     38      0      0      0      0   1593   1410  12825  12825      0
    0    274     48     55     97     40      0      0      0      0   1593   1410  12825  12825      0
```

**One model per card.** On the dual-GPU build host, each Tesla P4 carries exactly one model: about 5.3 GB for `qwen2.5-7b` on GPU 0 and about 6.5 GB for `hermes3-8b` on GPU 1, out of 7.5 GB each. Both cards sit at 92–100% SM while both streams run, each against its own 75 W power cap.

*Dual-GPU build host (2× Tesla P4), captured 2026-12-19 16:24 UTC. Pod hostname redacted.*

<div class="terminal" aria-label="gpustat and nvitop on the dual-GPU build host">
<div class="terminal-bar"><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-title">dual-GPU build host · 2× Tesla P4</span></div>
<pre><code><span class="t-prompt">$</span> <span class="t-cmd">gpustat -p -u -c</span>
<span class="t-head">&lt;build-host&gt;</span>  Sat Dec 19 16:24:40 2026  <span class="t-dim">580.159.03</span>
<span class="t-ask">[0]</span> Tesla P4 | <span class="t-diff">44°C</span>,  <span class="t-same">95 %</span> | <span class="t-diff"> 5322</span> / <span class="t-dim"> 7680 MB</span> |
<span class="t-ask">[1]</span> Tesla P4 | <span class="t-diff">42°C</span>,  <span class="t-same">92 %</span> | <span class="t-bad"> 6501</span> / <span class="t-dim"> 7680 MB</span> |

<span class="t-prompt">$</span> <span class="t-cmd">nvitop --once --ascii</span>
<span class="t-dim">Sat Dec 19 16:24:40 2026</span>
+=============================================================================+
| <span class="t-head">NVITOP 1.7.2</span>      Driver Version: 580.159.03      CUDA Driver Version: 13.0 |
|-------------------------------+----------------------+----------------------|
| <span class="t-ask">GPU  Name        Persistence-M</span>| <span class="t-ask">Bus-Id        Disp.A</span> | <span class="t-ask">Volatile Uncorr. ECC</span> |
| <span class="t-ask">Fan  Temp  Perf  Pwr:Usage/Cap</span>|         <span class="t-ask">Memory-Usage</span> | <span class="t-ask">GPU-Util  Compute M.</span> |
|===============================+======================+======================|
|   <span class="t-head">0</span>  Tesla P4             Off | 00000000:84:00.0 Off |                    0 |
| N/A   <span class="t-diff">44C</span>   P0      <span class="t-diff">60W</span> / 75W |    <span class="t-diff">5323MiB</span> / 7680MiB |     <span class="t-same">96%</span>      Default |
|-------------------------------+----------------------+----------------------|
|   <span class="t-head">1</span>  Tesla P4             Off | 00000000:88:00.0 Off |                    0 |
| N/A   <span class="t-diff">42C</span>   P0      <span class="t-diff">62W</span> / 75W |    <span class="t-bad">6501MiB</span> / 7680MiB |     <span class="t-same">95%</span>      Default |
+===============================+======================+======================+
[ CPU: <span class="t-same">|</span> 3.3%          UPTIME: 10.1 days ]  ( Load Average:  0.43  0.39  0.42 )
[ MEM: <span class="t-ask">|</span> 1.9%              USED: 9.44GiB ]  [ SWP: <span class="t-dim">|</span> 0.0%                     ]
+=============================================================================+
| Processes:                                                <span class="t-dim">root@&lt;build-host&gt;</span> |
| GPU     PID      USER  GPU-MEM %SM %GMBW  %CPU  %MEM  TIME  COMMAND         |
|=============================================================================|
|   0 4116627 G     N/A  <span class="t-diff">5312MiB</span>  92    90   N/A   N/A   N/A  No Such Process |
|   0 4116758 G     N/A  6.64MiB   0     0   N/A   N/A   N/A  No Such Process |
|-----------------------------------------------------------------------------|
|   1 4116758 G     N/A  <span class="t-bad">6498MiB</span>  94    91   N/A   N/A   N/A  No Such Process |
+=============================================================================+
</code></pre>
</div>

Three things to know when you read Vulkan telemetry on NVIDIA:

* The processes show up as type **`G`** (graphics) rather than `C` (compute), because Vulkan creates graphics-API contexts.
* `gpustat` lists no processes and `nvitop` says **"No Such Process"** because NVML reports **host** PIDs, which don't exist inside the container's PID namespace. Use `--llamacpp-device` and `/api/v1/health`, not the PID column, to confirm placement.
* `hermes3-8b`'s process (4116758) also holds a **6.64 MiB** stub on GPU 0. Vulkan initializes every visible device at startup, but the weights and KV cache stay on its own card.

*Dual-GPU build host (2× Tesla P4), `nvidia-smi dmon -s pucm`, 2026-12-19 16:24 UTC, samples 2–6 (idle, then both cards loaded).*

```text
# gpu    pwr  gtemp  mtemp     sm    mem    enc    dec    jpg    ofa   mclk   pclk     fb   bar1   ccpm
# Idx      W      C      C      %      %      %      %      %      %    MHz    MHz     MB     MB     MB
    0      6     34      -      0      0      0      0      -      -    405    455   5317      3      0
    1      7     32      -      0      0      0      0      -      -    405    455   6498      2      0
    0     38     35      -    100     10      0      0      -      -   2999   1113   5323      3      0
    1     44     33      -    100     16      0      0      -      -   2999   1113   6501      2      0
    0     34     36      -    100      9      0      0      -      -   2999   1113   5323      3      0
    1     61     34      -     95     93      0      0      -      -   2999   1113   6501      2      0
    0     62     37      -     72     71      0      0      -      -   2999   1113   5323      3      0
    1     61     35      -     92     90      0      0      -      -   2999   1113   6501      2      0
    0     57     38      -     95     93      0      0      -      -   2999   1113   5323      3      0
    1     61     36      -     95     93      0      0      -      -   2999   1113   6501      2      0
```

The `mem` column (memory-bandwidth utilization) sits at 90% and above on both cards, which shows what limits token generation here: the P4's roughly 192 GB/s of GDDR5 bandwidth.

### 3. Endpoint throughput and latency

These numbers come from a client-side benchmark against Lemonade's OpenAI-compatible endpoint, not from Bifrost or a live Vigil deployment, so they measure the inference layer itself. Each line is one request: wall-clock latency, completion tokens, generation speed (llama.cpp's `timings.predicted_per_second`), and what the model returned.

A trimmed version of the triage request we used:

```bash
jq -n '{model:"qwen2.5-7b", temperature:0.2, max_tokens:512, tool_choice:"required",
  tools:[{type:"function",function:{name:"submit_triage",parameters:{type:"object",
    properties:{verdict:{type:"string",enum:["true_positive","false_positive","benign","needs_investigation"]},
                severity:{type:"string",enum:["low","medium","high","critical"]},
                confidence:{type:"number"}, rationale:{type:"string"}},
    required:["verdict","severity","confidence","rationale"]}}}],
  messages:[{role:"system",content:"You are a SOC triage analyst. Always respond by calling submit_triage."},
            {role:"user",content:"Alert: Sysmon EventID 1 on WS-FIN-01. powershell.exe -nop -w hidden -enc ... spawned by winword.exe ..."}]}' |
curl -sS http://127.0.0.1:13305/api/v1/chat/completions \
  -H "Authorization: Bearer ${LEMONADE_API_KEY}" -H 'Content-Type: application/json' --data-binary @- |
jq '{usage, tps: .timings.predicted_per_second, call: .choices[0].message.tool_calls[0].function}'
```

`qwen2.5-7b` answered every triage request with a structured `submit_triage` call (`finish_reason: "tool_calls"`), for example `{"verdict": "true_positive", "severity": "high", "confidence": 0.95, "rationale": "… The spawning from winword.exe, an office application, is unusual …"}`. With the Hermes template in place, `hermes3-8b` returned proper `tool_calls` (`query_logs`) when it wanted evidence, instead of leaking `<tool_call>` XML into the text.

*Single-GPU build host (A100 80GB), triage and investigation streams running concurrently, 2026-12-19 16:15–16:16 UTC.*

<div class="terminal" aria-label="Request log on the single-GPU build host">
<div class="terminal-bar"><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-title">single-GPU build host · A100 · both models on CUDA0</span></div>
<pre><code><span class="t-dim"># Alert triage -> qwen2.5-7b (forced submit_triage tool call), sharing CUDA0 with hermes3-8b</span>
<span class="t-dim">2026-12-19T16:15:46Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>  1937.3ms  out: 111  <span class="t-diff">59.5 tok/s</span>
<span class="t-dim">2026-12-19T16:15:48Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>  2105.5ms  out: 138  <span class="t-diff">66.9 tok/s</span>
<span class="t-dim">2026-12-19T16:15:50Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>  1443.0ms  out:  94  <span class="t-diff">67.3 tok/s</span>
<span class="t-dim">2026-12-19T16:15:51Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>  1316.9ms  out:  89  <span class="t-diff">70.0 tok/s</span>
<span class="t-dim">2026-12-19T16:15:52Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>  1280.0ms  out:  89  <span class="t-diff">71.4 tok/s</span>
<span class="t-dim">2026-12-19T16:15:54Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>  1757.2ms  out: 112  <span class="t-diff">64.9 tok/s</span>

<span class="t-dim"># Investigations -> hermes3-8b (tools offered, plus a long-form report)</span>
<span class="t-dim">2026-12-19T16:15:52Z</span> <span class="t-ask">hermes3-8b</span> <span class="t-same">stop      </span>  7384.5ms  out: 521  <span class="t-diff"> 73.4 tok/s</span>  <span class="t-dim">(while triage ran)</span>
<span class="t-dim">2026-12-19T16:15:56Z</span> <span class="t-ask">hermes3-8b</span> <span class="t-same">stop      </span>  4695.2ms  out: 531  <span class="t-diff">114.9 tok/s</span>  <span class="t-dim">(overlap ending)</span>
<span class="t-dim">2026-12-19T16:16:00Z</span> <span class="t-ask">hermes3-8b</span> <span class="t-same">stop      </span>  3894.7ms  out: 612  <span class="t-diff">159.8 tok/s</span>  <span class="t-dim">(alone)</span>
<span class="t-dim">2026-12-19T16:16:03Z</span> <span class="t-ask">hermes3-8b</span> <span class="t-same">stop      </span>  3123.4ms  out: 503  <span class="t-diff">164.0 tok/s</span>  <span class="t-dim">(alone)</span>
</code></pre>
</div>

For comparison, the same triage request with nothing else running took **0.80–0.89 s at 133–142 tok/s**, and a lone `hermes3-8b` report ran at **164 tok/s** (single-GPU build host, 16:16 UTC).

That's the core trade-off of single-GPU consolidation in one picture. Both models stay resident and every request succeeds, but when triage and investigation overlap they **share one GPU's compute**, and each slows to roughly half its solo speed. Putting each model on its own card removes that contention, which is the point of the one-model-per-card layout:

*Dual-GPU build host (2× Tesla P4), triage and investigation streams running concurrently, 2026-12-19 16:24–16:26 UTC.*

<div class="terminal" aria-label="Request log on the dual-GPU build host">
<div class="terminal-bar"><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-dot"></span><span class="terminal-title">dual-GPU build host · 2× Tesla P4 · one model per card</span></div>
<pre><code><span class="t-dim"># Alert triage -> qwen2.5-7b on Vulkan0 (forced submit_triage tool call)</span>
<span class="t-dim">2026-12-19T16:24:32Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>   7320.0ms  out:   97  <span class="t-diff">24.0 tok/s</span>
<span class="t-dim">2026-12-19T16:24:38Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>   5846.4ms  out:  122  <span class="t-diff">24.1 tok/s</span>
<span class="t-dim">2026-12-19T16:24:43Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>   5191.0ms  out:  106  <span class="t-diff">24.1 tok/s</span>
<span class="t-dim">2026-12-19T16:24:48Z</span> <span class="t-ask">qwen2.5-7b</span> <span class="t-same">tool_calls</span>   4868.3ms  out:   97  <span class="t-diff">24.0 tok/s</span>

<span class="t-dim"># Investigations -> hermes3-8b on Vulkan1 (running at the same time)</span>
<span class="t-dim">2026-12-19T16:25:35Z</span> <span class="t-ask">hermes3-8b</span> <span class="t-warn">length    </span>  70819.8ms  out: 1536  <span class="t-diff">22.5 tok/s</span>  <span class="t-dim">(plan + query_logs tool calls, hit max_tokens)</span>
<span class="t-dim">2026-12-19T16:26:01Z</span> <span class="t-ask">hermes3-8b</span> <span class="t-same">stop      </span>  25340.9ms  out:  587  <span class="t-diff">23.7 tok/s</span>  <span class="t-dim">(long-form report)</span>
</code></pre>
</div>

Solo baselines on the same host (16:26 UTC): triage took **5.1–6.2 s at 24.1–24.2 tok/s**, and a lone `hermes3-8b` report ran at **23.7 tok/s**. In other words, **running both workloads at once cost the triage model nothing**: each model's speed is the same whether or not the other card is busy.

| Layout | Build host | `qwen2.5-7b` triage, alone → concurrent | `hermes3-8b`, alone → concurrent |
| :--- | :--- | :--- | :--- |
| **Single-GPU consolidation** (both on `CUDA0`) | A100 80GB | 133–142 → 59–71 tok/s | 160–164 → 73–115 tok/s |
| **One model per card** (`Vulkan0` / `Vulkan1`) | 2× Tesla P4 | 24.1–24.2 → 24.0–24.1 tok/s | 23.7 → 22.5–23.7 tok/s |

The A100 is far faster in absolute terms: it's a much newer, much bigger GPU on a different backend. So don't read the table as a hardware shoot-out. Read it as **behavior under contention**. On one GPU, triage latency depends on how busy investigations are. With one model per card, the triage queue stays flat however much the investigation side is doing. For a SOC, that means alert triage keeps its latency during a burst of investigations, which is why we give each model its own card when the box has two.

---

## Try it and get involved

**Vigil** and **Lemonade Server** are both open source and built in public. If you run local models for security operations, on a single workstation GPU, a dual-card homelab box, a rented datacenter GPU or an AMD Ryzen AI host, we'd like to hear how it performs in your environment.

* **Vigil**: read the docs at [vigilsoc.org](https://vigilsoc.org/docs/) and the source on [GitHub (`Vigil-SOC/vigil`)](https://github.com/Vigil-SOC/vigil).
* **Lemonade Server**: learn more at [lemonade-server.ai](https://lemonade-server.ai) and explore the code on [GitHub (`lemonade-sdk/lemonade`)](https://github.com/lemonade-sdk/lemonade).

If this guide helped you get local inference running, consider **starring both repositories** on GitHub, which helps other builders find the projects. Open an issue, share your hardware benchmarks, or send a PR.
