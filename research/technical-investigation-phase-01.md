# Technical Investigation — Phase 01
**Date:** 2026-12-21  
**Workspace:** `samzthedesigner-hue/Orion-forge`  
**Scope:** Source-level reconnaissance of the AI-generation forks and OS repositories visible in the linked GitHub account; device constraints; licence/dependency red flags; reproducibility plan.

> **Evidence standard.** This is a source-backed first technical pass, not a claim that every file in every large kernel has been audited or that hardware experiments have already run. Findings below distinguish inspected repository files from claims in project READMEs and from tests still required. No code from upstream projects has been copied into Orion-forge.

## 1. Account inventory and scope corrections

The connected GitHub repository listing returned **65 repositories** for `samzthedesigner-hue` in one page. Relevant visible repositories include:

### AI / generation
- `MobileI2VConsole`
- `MobileI2V`
- `Local-Diffusion`
- `local-dream`
- `neodragon`
- `MobileWan`
- `goblin-ai`

### Operating systems / teaching sources
- `MentOS`
- `linux`
- `freebsd-src`
- `minix`
- `zephyr`
- `redox`
- `serenity`
- `seL4`
- `6.828-2017`
- `pintos`
- `lions-unix-v6-source`
- `lions`

The listing tool did not return GitHub's `fork`, `parent`, or `source` metadata. The names above are confirmed as repositories visible under the account, but the connector response alone cannot prove the upstream parent for every one. That relationship still needs a metadata-level audit.

**Important omissions from the account listing:** no `xv6-riscv`, `xv6-riscv-book`, `jos`, or `Stanford-Pintos` repository appeared under the account. The user specifically wants xv6 and Lions examined; xv6 is therefore an upstream study target, not an account fork confirmed by this inventory. `6.828-2017` is present and its README identifies a Fall 2017 MIT 6.828 lab set, including boot, memory management, user environments, preemptive multitasking, filesystem/spawn/shell, and network-driver labs. `pintos` is listed, but the attempted root `README` and `LICENSE` fetches returned 404; its branch/root layout and actual contents remain unresolved.

The account listing also confirms `Orion-forge` as the documentation workspace. This phase adds research documentation only; it does not add GitHub Actions or alter application code.

## 2. AI repositories — engineering findings

### 2.1 MobileI2VConsole — Android image-to-video integration

**Inspected:** repository README. It describes a .NET MAUI 10 Android application, Android 8+, ONNX Runtime 1.27, MVVM + dependency injection, model download/storage services, an inference orchestrator, cancellation/progress, and Android MediaCodec H.264 output.

The README's pipeline is materially more informative than its headline:
1. image VAE encoder (~50 MB),
2. Qwen2-0.5B text encoder (~900 MB),
3. MobileI2V UNet (~540 MB),
4. Turbo-VAED decoder (~50 MB),
5. conversion of 17 latent frames to video frames,
6. MediaCodec MP4 encoding.

It describes a two-step turbo diffusion schedule and a 17-frame, 720p, 17-FPS output. These are **project-declared settings**, not independently reproduced results on the Realme Note 60x.

**Engineering insight:** the important mobile technique is not merely a small denoiser. The end-to-end cost includes the text encoder, latent encoder, denoiser, video decoder, activation tensors, frame buffers, ONNX runtime arenas, and encoder surfaces. The README's model-file sizes total roughly 1.54 GB before runtime memory. That number must not be mistaken for peak RAM. A pipeline that holds all four sessions or retains intermediate tensors may exceed the phone's usable memory even if the checkpoint files fit in storage.

**Experiments to run next:**
- Inspect every ONNX export's input/output tensor shapes, precision, opset, external-data files, and dynamic axes.
- Verify whether each ONNX session is disposed before the next model is loaded, or whether sessions coexist.
- Measure peak process PSS and native heap, not just Java heap or model file sizes.
- Determine whether the app has CPU-only execution providers, NNAPI, or GPU execution configured and what falls back on T612/Mali.
- Test at 256/384/512/720p, then 5/9/17 frames; record latency, memory, thermal throttling, battery drain, and OOM behavior.
- Verify whether 720p is the actual denoiser resolution or only the final decoder/encoder output.

**Licence/dependency caution:** README badges claim MIT, but fetching `LICENSE` at the repository root returned 404. Treat the licence as **unverified** until the repository's exact root/branch and bundled upstream model licences are checked. A badge is not a substitute for the licence text. Also, the README's advertised .NET 10 / MAUI 10 / ONNX Runtime 1.27 versions must be checked against actual project files and Android ABI support; initial attempts to guess the project-file path did not locate it.

**Preliminary device verdict:** not approved for this 4 GB phone yet. It is the most relevant direct image-to-video candidate, but the text encoder alone is declared at ~900 MB and peak memory is unknown. Continue with static code inspection and a staged runtime benchmark, not a full-resolution install promise.

### 2.2 MobileI2V — model/training repository

**Inspected:** README, `requirements.txt`, and the 300M image-to-video YAML configuration.

The repository describes a 0.27B-parameter image-to-video model and claims similar quality to SVD-XT (1.5B) at 5.55x smaller size. It provides a training pipeline and inference scripts, and documents data preparation around fixed-length clips (17 or 25 frames), resolution/frame metadata, video aesthetic filtering, and optical-flow scoring. The inspected configuration uses:
- 17 frames, 1280x720 image dimensions in the data/model configuration,
- a `Mobiledit_300M_P1_D16` model,
- linear attention and a GLUMBConv feed-forward path,
- video VAE latent dimension 128 and downsample rate 32,
- Qwen2-0.5B text encoder with 896 caption channels,
- fp16 mixed precision with fp32 attention,
- gradient checkpointing and a batch size of one in the training config.

**Engineering insight:** compression is distributed across the whole stack: compact denoiser architecture, linear attention, narrow convolutional feed-forward design, low-step sampling, and a faster video VAE decoder. The model is not a stand-alone 270 MB mobile binary: the text encoder, VAE, tokenizer, scheduler, weights, and runtime all matter. Its training configuration is not a phone inference recipe.

The inspected `requirements.txt` pins a CUDA/PyTorch-oriented research environment, including `torch==2.4.0+cu121`, CUDA 12.1 NVIDIA wheels, Triton, bitsandbytes, MMCV, and many video/data-science dependencies. This is a **research/training environment**, not an Android deployment dependency set. Do not attempt to install this environment on the phone. The README says a distillation branch was released; that branch should be examined separately before drawing conclusions about the final mobile checkpoint.

**Licence:** no root `LICENSE` was found at the attempted path. The legal status of source, checkpoints, and any upstream VAE/text encoder assets remains unresolved. Do not assume the paper's public availability grants unrestricted commercial redistribution.

### 2.3 Local Diffusion — Android Stable Diffusion front end

**Inspected:** README, Apache-2.0 `LICENSE`, Flutter `pubspec.yaml`, Android Gradle file.

The app wraps `stable-diffusion.cpp` through FFI. It advertises SD1.x/2.x, SDXL, SD3/3.5, Flux variants, Turbo variants, quantisation, Flash Attention, TAESD, VAE tiling, ControlNet, LoRA, and several samplers. These are capability claims across the supported application/model ecosystem; they do not mean each model is viable on a 4 GB handset.

The README includes a useful peak-memory table. Under its stated benchmark settings, SD 1.5 at 512x512 uses about 1.87–2.44 GB depending on quantisation/precision; SDXL at 512x512 is about 2.23 GB at Q2_K and 2.81 GB at Q4_0, while the benchmark's SDXL Q8_0 figure is about 4.25 GB. These are the project's reported figures, not a measurement on this device. Android system memory, UI, runtime allocations, model loading, and native buffers still compete for the same physical RAM.

The README explicitly says Vulkan is currently slower than CPU in its benchmark and OpenCL acceleration is limited to Adreno 7xx GPUs. The Realme Note 60x uses Mali-G57, so that documented Adreno path does not apply. Vulkan support is not evidence of a fast or memory-safe Mali implementation.

**Dependencies/build:** Flutter/Dart app; `pubspec.yaml` includes `ffi`, file picker, path provider, permissions, image picker, and UI packages. Android Gradle uses Flutter's compile/NDK SDK values, Java/Kotlin 8 compatibility, and currently shows a debug signing config for release builds. This is a development configuration, not a production signing setup.

**Engineering insight:** model selection and memory policy must be first-class. For this phone, start with SD 1.5 at 256x256 and Q2/Q4 quantisation, one model at a time, VAE tiling enabled if available, and no simultaneous ControlNet/LoRA/upscaler. 512x512 is a measured experiment, not a guaranteed safe default. SDXL, SD3.5, and Flux are not approved for the target device based on the repository's own memory table.

**Licence:** app repository says Apache-2.0. This does not automatically relicense downloaded model weights, LoRAs, ControlNet assets, or the `stable-diffusion.cpp` dependency; each component needs its own licence review.

### 2.4 Local Dream — Android SD1.5/SDXL implementation

**Inspected:** README, root `LICENSE`, top-level Gradle and app Gradle configuration.

The README states Snapdragon NPU support requires Hexagon V68 or newer for SD1.5, and SDXL support requires Snapdragon 8 Gen 3 or newer. CPU/GPU inference exists through MNN, with SD1.5 and imported SDXL MNN packages. The app's native ABI filter is `arm64-v8a`; minSdk is 28; it uses Kotlin/Compose, Java 17, Android Gradle, KSP, ktlint, detekt, and release minification/resource shrinking.

The README credits Qualcomm QNN, Alibaba MNN, stable-diffusion.cpp, xtensor, tokenizers-cpp, cpp-httplib, stb, zstd, nlohmann/json, OkHttp, Coil, Compose, and model/content-filter projects. This is a substantial native dependency and supply-chain surface; every bundled third-party library and model needs a version/licence inventory.

**Licence:** root licence is CC BY-NC 4.0. That is non-commercial. It is not an appropriate codebase to reuse in a commercial product without obtaining separate permission or replacing/reimplementing the relevant parts under compatible terms. The root licence also does not settle the licences of all bundled dependencies and models.

**Device verdict:** its Snapdragon-specific NPU path is not applicable to Unisoc T612. CPU/GPU may be technically possible for SD1.5, but the README itself warns that SDXL requires substantially more memory. Use it as a reference for Android native inference orchestration and memory management, not as an assumed NPU solution.

### 2.5 Neodragon — Qualcomm mobile text-to-video research

**Inspected:** README. It identifies Neodragon as an ICLR 2026 diffusion-transformer text-to-video system and links a pretrained model hosted separately. The repository README's high-level overview says the aim is short, high-fidelity, low-latency video generation.

The relevant engineering direction from the project is mobile-targeted compression and inference acceleration, but the demonstrated hardware path is Qualcomm Hexagon/NPU-oriented. It is not evidence that the same performance transfers to Mali-G57 or generic CPU execution.

**Licence:** no root `LICENSE` was found at the attempted path. Model-weight licence and code licence must be confirmed before reuse. Treat this as research material until that is resolved.

**Device verdict:** no-go for direct deployment on this Realme at present. Extract architectural lessons and compare quantisation, pruning, decoder and sampling strategies; do not infer T612 compatibility from a Qualcomm NPU result.

### 2.6 MobileWan — pruned Wan 2.2 inference research

**Inspected:** README and `pyproject.toml`.

The code is an inference-only sampler based on a structurally modified/pruned Wan2.2-5B. The README describes model surgery, hybrid attention, a packaged self-attention head-pruning plan, and loading weights that must match the altered architecture. Dependencies include Python >=3.10.12, Accelerate, Diffusers >=0.36, Einops, ImageIO/FFmpeg, Safetensors, PyTorch >=2.5.1, and Transformers in a constrained version range. It also expects Git LFS for model assets and documents CUDA/NVIDIA container use.

**Engineering insight:** pruning must be structural and checkpoint-aware. Removing attention heads or changing attention blocks changes parameter shapes and must match the released checkpoint and pruning plan. This is useful for studying architecture surgery and quality/latency trade-offs, but it is a large research inference stack, not a phone package.

**Licence:** `pyproject.toml` declares BSD-3-Clause, but the attempted root `LICENSE` path was not found. Record this as a metadata declaration pending a text-level licence and source-header audit. The model checkpoint and Wan2.2 base components may have separate terms.

**Device verdict:** no-go on the 4 GB T612 phone. The base model lineage is 5B-scale and dependencies target desktop/server PyTorch; the repository does not establish a mobile CPU/Mali deployment path.

### 2.7 Goblin AI — remote generation client, proprietary terms

**Inspected:** README and exact root `LICENSE`.

The current README describes a Python package/client with a browser UI and HTTP API, managed remote generation sessions, model aliases, remote first-use setup, and optional local upscaling backends. It targets CPython 3.11–3.14 and x86-64 Windows/Linux or macOS wheel targets; the README's CPU/GPU/AMD/Apple extras refer to upscaling runtimes, not proof that the primary image-generation models execute locally on Android.

**Licence is restrictive:** the checked-in licence expressly prohibits copying, modifying, redistribution, derivative works, reverse engineering, and commercial use without prior written permission. It permits personal non-commercial evaluation only. Therefore:
- do not fork modifications into a product,
- do not copy its source into our own implementation,
- do not redistribute it,
- do not treat public GitHub visibility as an open-source grant.

We can study publicly documented behaviour and independently design a compatible client against a permitted service API, subject to that service's terms. This repository is not an open-source foundation for our own generator.

## 3. Realme Note 60x — compatibility baseline

Official realme specifications identify the device family as:
- Unisoc T612, 12 nm, 2x Cortex-A75 + 6x Cortex-A55 up to 1.8 GHz,
- ARM Mali-G57 GPU,
- 4 GB physical RAM / 64 GB storage for the relevant variant,
- HD+ 1600x720 display,
- Android 14 / realme UI on the official regional specification page.

The user reports Android 16 on the handset. That discrepancy must be reconciled by reading the actual device build fingerprint and Android version; official product specifications for this model list Android 14, while the device may have received an update or the reported OS version may be a vendor/build label.

The official product page calls Dynamic RAM Expansion virtual memory and explicitly distinguishes it from physical RAM. It must **not** be counted as GPU/CPU physical RAM capacity. It may be backed by storage and has different latency and endurance characteristics.

### Compatibility implications
- Mali-G57 is not Adreno; Qualcomm Hexagon/QNN/Adreno-specific optimisations are not portable.
- 4 GB is total physical RAM, not a 4 GB AI budget. Android, system services, launcher, app UI, native runtimes, camera/gallery, and video encoder all need memory.
- Do not kill system processes or rely on disabling core OS services. The app should use Android lifecycle-aware resource release and ask the user to close optional apps if necessary.
- Begin image inference with 256x256 SD1.5 Q2/Q4 and hard memory telemetry. Treat 512x512 as conditional.
- Treat video generation as an experimental engineering target. Start with low frame count/resolution and model-by-model load/unload; do not attempt 720p/17-frame generation until the measured lower bound is safe.
- Measure CPU thread scaling: the T612 has 8 cores but heterogeneous A75/A55 clusters. More threads can increase contention, memory bandwidth pressure, heat, and battery drain; benchmark 2/4/6 threads rather than defaulting to all cores.
- Test storage free space and model download footprint separately from runtime RAM. A model fitting in 64 GB storage says nothing about safe peak memory.

### Device test harness required
Capture before/after and per-stage:
- `adb shell getprop ro.build.version.release`
- `adb shell getprop ro.build.version.sdk`
- `adb shell getprop ro.product.cpu.abi`
- `adb shell getprop ro.hardware`
- `adb shell cat /proc/meminfo`
- `adb shell dumpsys meminfo <package>`
- process PSS/native heap and Android low-memory-killer/OOM logs,
- model file sizes and SHA-256 hashes,
- inference latency per stage, output dimensions/FPS, thermal status, battery delta, and crash/ANR/OOM outcomes.

Do not publish a device compatibility claim until the exact handset build and at least three repeat runs have been recorded.

## 4. OS repositories — source-level reconnaissance

This section is deliberately a set of technical hypotheses and inspection priorities, not a claim that a full kernel audit has been completed.

### 4.1 MentOS
The account copy's README identifies MentOS as a 32-bit Linux-like educational OS and says its default branch is `develop`; CI badges cover build/boot/documentation and compatibility. The guessed root `Makefile` and `LICENSE` paths returned 404, so inspect the branch's actual build layout and licence path before compiling or reusing code.

**Study targets:** boot path and linker layout; GDT/IDT and interrupt entry; physical-page allocator; kernel heap; process/task structures; scheduler/context switch; syscall dispatch; VFS and device interfaces; user/kernel boundary. The best engineering output will be invariants and call graphs, not a feature checklist.

### 4.2 Linux
The account copy's README points developers to Kbuild, process, memory-management, scheduler, networking, filesystem, RCU, locking, and driver documentation. The inspected `COPYING` declares GPL-2.0-only with the Linux syscall exception, and explicitly warns that other licences may apply to parts of the tree.

**Study targets:** scheduler classes and wakeup/preemption path; virtual memory and page reclaim; slab allocators; RCU; VFS; block layer; driver model; workqueues; interrupt handling; cgroups and namespaces. Use Linux as a mature systems engineering reference, but do not transplant GPL-covered code into a differently licensed product without a proper compatibility analysis.

### 4.3 FreeBSD
The README maps the source tree into kernel (`sys`), boot (`stand`), userland, libraries, drivers, crypto, tests, and release tooling. The top-level COPYRIGHT includes a BSD-style permissive licence for the FreeBSD compilation, while also documenting third-party and legacy BSD components with their own notices.

**Study targets:** kernel object model; scheduler and sleep queues; VM/pmap; VFS and vnode operations; network stack; jails/capsicum; GEOM/storage; boot loader; test framework. A critical lesson is subsystem boundaries and the ability to evolve a complete OS without treating every component as one monolithic code unit.

### 4.4 MINIX
The account repository's README says it exists only to redirect readers to the official Stichting-MINIX-Research-Foundation organisation and official MINIX 3 repository. It is **not the MINIX source tree**. This fork currently contributes no source-level implementation to inspect.

**Action:** obtain/inspect the actual official MINIX 3 repository separately. The core architectural lesson to investigate is fault isolation via user-space drivers and servers, message passing, and recovery boundaries, while measuring the cost of IPC and system decomposition.

### 4.5 Zephyr
The README describes a small-footprint RTOS for constrained devices, multiple architectures (including ARM Cortex-A/R/M and RISC-V), and a broad supported-board matrix. The root licence is Apache-2.0; individual source files and imported components may have different SPDX identifiers.

**Study targets:** thread scheduler and priorities; interrupt/zero-latency paths; kernel object model; device tree and driver model; memory slabs/heaps; work queues; networking; power management; build configuration (Kconfig + devicetree); Twister test system. Especially relevant to low-memory, deterministic subsystems and hardware abstraction.

### 4.6 Redox
The account README says this repository is the Redox **build system**, not a monolithic kernel tree. Redox is written in Rust and uses a microkernel architecture; the kernel, base, filesystem, libc and other components are separate repositories. Root LICENSE is MIT.

**Study targets:** build orchestration and component boundaries; kernel IPC and capability model; user-space drivers/services; RedoxFS; relibc/POSIX boundary; syscall ABI. Do not mistake a build-system fork for the full operating-system source. Audit the separate component repositories and their licences before relying on them.

### 4.7 SerenityOS
The README describes a 64-bit x86/Arm/RISC-V Unix-like OS with preemptive multithreading, POSIX-like interfaces, ext2, a network stack, system services, IPC, capabilities, W^X, `pledge`/`unveil`, and development tools. Root licence is BSD-2-Clause.

**Study targets:** kernel scheduler and thread model; syscall ABI; VM; IPC and service lifecycle; capability restrictions; VFS/ext2; network stack; userland libraries; GUI and audio service boundaries. The strongest lesson is how a coherent userland and developer experience can be built around a custom kernel, not merely how to boot a kernel.

### 4.8 seL4
The README identifies this repository as the seL4 microkernel source and states it is normally built as part of a larger project. It emphasises formal correctness proof and provides tutorials, benchmarks, tests, and build-system documentation. The README header declares GPL-2.0-only; a missing root `LICENSE` fetch means inspect SPDX headers and exact licence files before any reuse.

**Study targets:** capability derivation/revocation; endpoint IPC; scheduling contexts; untyped memory/retype; kernel object lifecycle; proof boundary and refinement; architecture-specific code; seL4Test. The important engineering lesson is that security properties become enforceable only when the object model, authority transfer, and formal invariants are explicit.

### 4.9 6.828-2017 / JOS study material
The account copy's README describes a Fall 2017 MIT 6.828 sequence: boot, memory management, user environments, preemptive multitasking, filesystem/spawn/shell, and network driver. This is useful as a staged implementation curriculum and test progression. It is not the same thing as the modern xv6 RISC-V source.

**Study targets:** bootloader-to-kernel handoff; page tables and user address spaces; trap frames; environment/process abstraction; IPC; copy-on-write; filesystem and network labs. The course's exact starter code, patches, and licence need separate verification.

### 4.10 Pintos
A `pintos` repository appears in the account listing, but root README and LICENSE fetches returned 404. This is insufficient evidence to conclude it is empty; it may use a different default branch or a nonstandard root. Do not infer its contents or licence. Resolve the branch and tree first, then examine thread scheduling, synchronization, virtual memory, filesystem, and user-program labs.

### 4.11 Lions UNIX V6 source
The `lions-unix-v6-source` README identifies the repository as raw source from Lions' Commentary on UNIX Sixth Edition and points to key files:
- `m40.s`: boot entry,
- `sysent.c`: system-call dispatch table,
- `conf.c`: character/block device configuration,
- `low.s`: trap/interrupt entry points,
- `sched`: scheduler entry point / process swapper.

This is a particularly valuable compact study because the path from trap entry to syscall dispatch, process scheduling, swapping, and device I/O can be traced with a small codebase. It is old PDP-11 assembly/C and must not be mistaken for a modern hardware template.

The companion `lions` repository is a commentary/book source. Its README records J. Lions copyright 1977 and says the text was migrated from Subversion; it includes LaTeX chapter sources. No clear permissive licence was verified. Treat the book text and source distribution as copyrighted study material; do not redistribute excerpts or include it in a product without rights review.

### 4.12 xv6-RISC-V — upstream study target, not an account fork
The official MIT repository describes xv6 as a reimplementation of Unix V6 for a modern multi-core RISC-V system in ANSI C. The official course page links the kernel and companion book and describes the relationship to Lions' Commentary.

**Why it matters:** xv6 is a manageable bridge between Lions' PDP-11 V6 and modern kernel engineering. It lets us compare:
- process table/state and context switch,
- traps/syscalls and privilege transitions,
- page-table management and allocator,
- spinlocks/sleep locks and multicore synchronization,
- scheduler and sleep/wakeup,
- inode/logging/filesystem,
- device interrupts and console,
- RISC-V boot and SBI/QEMU platform assumptions.

The xv6 book repository has an explicit permissive MIT-style licence text. The kernel's exact current `LICENSE` must be read from the source repository before reuse. No xv6 fork was found in the 65-repository account listing, so this is an upstream source study until the user chooses to fork it.

## 5. Cross-project engineering lessons

1. **Separate model weights from runtime footprint.** File size is not peak RSS. Activations, scratch buffers, tokenizers, image/video tensors, runtime arenas and output surfaces are first-class costs.
2. **Load, execute, release.** A sequential inference graph only saves memory if prior model sessions and tensors are actually released; reference counting or a pipeline diagram alone is not proof.
3. **Compression is multi-layered.** Quantisation, distillation, structured pruning, low-step sampling, efficient attention, latent downsampling, decoder acceleration and frame chunking attack different costs. Combining them requires quality and stability tests.
4. **Hardware acceleration is not portable by brand name.** Hexagon/QNN, Adreno OpenCL, Mali Vulkan and CPU NEON are different execution paths. A result on one does not transfer to another.
5. **OS modularity has concrete costs and benefits.** MINIX/seL4/Redox-style separation improves fault/security boundaries but adds IPC, capability and service lifecycle complexity. Linux/FreeBSD/Serenity provide different lessons in integrated kernel subsystems.
6. **Build systems are part of the architecture.** Zephyr Kconfig/devicetree, Redox build orchestration, seL4 external build system, and Linux Kbuild encode platform variation and dependency constraints.
7. **Licence boundaries follow components, not repository names.** Root licences do not automatically cover model weights, vendored dependencies, firmware, documentation, generated assets or separately hosted components.

## 6. Reproduction plan and pass/fail gates

### AI experiments
- [ ] Build each app from a clean checkout with exact dependency lock state.
- [ ] Record model/checkpoint provenance, licence, size, SHA-256, format, precision and architecture.
- [ ] On Android, record baseline free RAM, process PSS, native heap, temperature and free storage.
- [ ] Run a CPU-only baseline before any accelerator path.
- [ ] Benchmark MobileI2V at the smallest supported input/frame count; log each ONNX stage separately.
- [ ] Benchmark Local Diffusion SD1.5 Q2/Q4 at 256x256 and 512x512; run three trials each.
- [ ] Verify no retained session/tensor causes memory to climb between repeated runs.
- [ ] Set a hard stop before Android low-memory pressure, sustained thermal throttling, or user-visible system instability.

### OS experiments
- [ ] Resolve exact branch and source tree for MentOS and Pintos.
- [ ] Verify the official MINIX repository and build its documented VM target.
- [ ] Build xv6-RISC-V with its documented RISC-V toolchain and QEMU; run user tests.
- [ ] Trace xv6 syscall, trap, scheduler, allocator, locking and filesystem paths with source references.
- [ ] Build/run the 6.828-2017 JOS labs in a reproducible host environment.
- [ ] Inspect Lions V6 source and commentary side-by-side; map each concept to xv6 equivalents.
- [ ] For Linux/FreeBSD/Zephyr/Redox/Serenity/seL4, choose small, bounded subsystem exercises rather than attempting a full OS build on the phone.

### Acceptance criteria
A claim is marked **validated** only when the command, toolchain, host/device, commit SHA, inputs, outputs, and failure logs are captured. A README claim remains **upstream-reported**. A source-derived design inference remains **analysis** until tested.

## 7. Unresolved blockers

- Fork parent/source metadata was omitted by the repository-list connector; parent relationships need verification.
- `xv6-riscv` and `xv6-riscv-book` are absent from the account inventory; no fork was created.
- `pintos` root file fetch failed; branch/tree must be resolved.
- `MentOS` README says default branch `develop`; guessed root Makefile/LICENSE paths failed.
- MINIX account repo is a redirect-only repository, not source.
- MobileI2VConsole and MobileI2V root licence files were not found at the attempted paths.
- Neodragon root licence was not found at the attempted path.
- MobileWan pyproject declares BSD-3-Clause, but the actual licence file was not retrieved.
- Local Dream is CC BY-NC 4.0; Goblin AI is proprietary and restrictive.
- No actual Realme Note 60x benchmark has run yet. The phone's reported Android 16 version needs confirmation against device build properties.
- No reproducible application build or model inference run has yet been executed in this phase.

## 8. Source references inspected

- Realme official specs: https://www.realme.com/ph/realme-note-60x/specs
- MIT xv6 course/source page: https://pdos.csail.mit.edu/6.1810/2024/xv6.html
- xv6-RISC-V source: https://github.com/mit-pdos/xv6-riscv
- xv6 book: https://github.com/mit-pdos/xv6-riscv-book
- MobileI2V: https://github.com/hustvl/MobileI2V
- MobileI2VConsole: https://github.com/himadriHK/MobileI2VConsole
- Local Diffusion: https://github.com/rmatif/Local-Diffusion
- Local Dream: https://github.com/xororz/local-dream
- Neodragon: https://github.com/qualcomm-ai-research/neodragon
- MobileWan: https://github.com/Qualcomm-AI-research/MobileWan
- Goblin AI: https://github.com/Itachi-1824/goblin-ai
- MentOS: https://github.com/mentos-team/MentOS
- Linux: https://github.com/torvalds/linux
- FreeBSD: https://github.com/freebsd/freebsd-src
- MINIX official location: https://github.com/Stichting-MINIX-Research-Foundation/minix
- Zephyr: https://github.com/zephyrproject-rtos/zephyr
- Redox build system: https://github.com/redox-os/redox
- SerenityOS: https://github.com/SerenityOS/serenity
- seL4: https://github.com/seL4/seL4
- Lions V6 source: https://github.com/jacklin9/lions-unix-v6-source
- Lions Commentary source: https://github.com/marcilr/lions
