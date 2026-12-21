# Mobile Generative AI & OS Engineering Research Dossier

Prepared: 21 December 2026  
Research account: https://github.com/samzthedesigner-hue  
Purpose: source-code and architecture study for independent implementation research, not redistribution.

> Scope: first-pass repository and primary-documentation review. This is not a claim that every source file, training run, or device benchmark has been exhaustively reproduced. Published results are distinguished from unverified target-device hypotheses. Check code, model-weight, dataset, and dependency licences separately before reuse.

## 1. Executive findings

1. A 4 GB Android handset is not a 4 GB inference machine. Android, graphics, app runtime, native buffers, decoder tensors, and memory fragmentation compete for RAM. The relevant number is measured peak process memory under realistic system pressure.
2. Local text-to-image is the most achievable target. Offpix documents Creative Lite as an approximately 650 MB download, 512px output, 64-bit ARM Android requirement, and 4 GB RAM recommendation. Its publisher reports about 749 MB peak memory on a mid-range test phone; this is not a Realme Note 60x benchmark.
3. Local image-to-video is a credible experiment, not verified compatibility. MobileI2V is a 0.27B-parameter distilled model. MobileI2VConsole uses ONNX Runtime, a two-step diffusion schedule, Turbo-VAED decoding, and Android MediaCodec to encode 17 frames at 17 FPS into 720p H.264. No located benchmark establishes operation within the available memory/compute budget of a Unisoc T612.
4. Mobile text-to-video demonstrations use much stronger hardware. Neodragon's published result uses a Qualcomm Hexagon NPU. MobileWan demonstrates an adapted 5B model on Snapdragon 8 Gen 6. Neither establishes compatibility with a Mali-G57 / Unisoc T612 handset.
5. The transferable engineering ideas are distillation, reduced sampling steps, quantisation, memory-aware decoding, chunked/recurrent temporal processing, pruning, operator fusion, and strict peak-memory measurement.
6. Goblin AI is a remote API/client project, not a bundle of 30 local model weights. It is useful for studying provider abstraction, model aliases, request handling, and Python API design, but it does not make Flux or SDXL run locally.

## 2. Target device and acceptance criteria

Target supplied by project owner: Realme Note 60x, Android 16, 4 GB physical RAM, 64 GB storage, Unisoc T612, Mali-G57. Exact SoC revision, GPU driver, ABI, available RAM after boot, thermal envelope, and Android memory-pressure behaviour still require direct device inspection.

### Hard acceptance gates
- Do not treat swap/virtual RAM as equivalent to physical RAM.
- Record available memory before launch, app PSS/RSS, native heap, graphics memory where observable, peak memory, latency, thermal throttling, and process-kill events.
- Test cold/warm start and realistic background load.
- Keep one model resident at a time; unload weights and release native/runtime buffers before loading another.
- Stream/decode output frames incrementally where possible; avoid retaining all intermediate tensors and decoded frames simultaneously.
- Fail gracefully under memory pressure; do not destabilise Android.
- Declare compatibility only after repeatable tests on the actual handset. A 4 GB recommendation is not a guarantee.

## 3. Image generation

### 3.1 Offpix Creative Lite
App: https://play.google.com/store/apps/details?id=app.offpix.android  
Technical details: https://offpix.diffwise.app/local-ai-image-generator

Documented: compact Stable-Diffusion-based local text-to-image; approx. 650 MB one-time download; 512 × 512 output; 64-bit ARM Android 10+; 4 GB RAM or more recommended. Publisher reports around 749 MB peak memory and about 69 seconds for a 512px image on a mid-range test phone.

Assessment: best low-friction reference to test first. The published memory result is not from the target Realme and must not be extrapolated as a guarantee. The app's model weights/source licensing must be checked independently; an app being free does not automatically permit extracting or redistributing its model.

Inspect: checkpoint provenance and licence, runtime backend, weight precision, activation memory, thread count, preprocessing/postprocessing, and native-memory release.

### 3.2 Local Diffusion (rmatif)
Repository: https://github.com/rmatif/Local-Diffusion

Documented: Flutter Android app using stable-diffusion.cpp; supports SD1.x, SD2.x, SDXL, SD3/3.5, Flux variants, Turbo variants, common checkpoint formats, quantisation choices, and memory/performance optimisations such as Flash Attention.

Assessment: valuable for inference-engine integration and model-format study. Broad model support does not mean every model fits a 4 GB phone. SDXL and Flux should be considered unsuitable until measured evidence proves otherwise.

Inspect: Flutter/native bridge, import validation, quantisation path, CPU/GPU operator execution, peak memory by architecture/resolution/precision, cancellation, and native-memory release.

### 3.3 Local Dream (xororz)
Repository: https://github.com/xororz/local-dream

Documented: Android Stable Diffusion; Snapdragon Hexagon NPU acceleration for supported Snapdragon devices; CPU/GPU paths also exist. SD1.5 is the practical focus; SDXL requires substantially more memory and newer flagship Snapdragon hardware for NPU support.

Assessment: useful for Android-native model packaging, CPU/GPU fallback, conversion, and NPU deployment. Snapdragon NPU acceleration is not applicable to the Unisoc T612. CPU/GPU support does not prove every checkpoint is practical.

Inspect: MNN/runtime integration, model package format, conversion pipeline, backend detection, SD1.5 memory use at low resolution, and fallback behaviour.

## 4. Video generation

### 4.1 MobileI2V (HUST)
Repository: https://github.com/hustvl/MobileI2V

Published: 0.27B parameters; authors report 5.55× smaller than SVD-XT (1.5B) with similar generation quality; demos include 1280 × 720 × 17 and 960 × 960 × 17. Model and later distillation code are published.

Significance: image-to-video diffusion deliberately compressed for mobile inference. Parameter count alone does not determine peak RAM; activations, latent dimensions, decoder buffers, and runtime copies matter.

Target status: unverified. The paper's mobile result must be checked for exact hardware/runtime. Do not assume 0.27B means it will run acceptably on T612.

### 4.2 MobileI2VConsole
Repository: https://github.com/himadriHK/MobileI2VConsole

README documents on-device Android image-to-video, ONNX Runtime, MobileI2V plus Turbo-VAED, two-step turbo schedule, 17 frames at 17 FPS, 720p H.264 MP4, Android MediaCodec, MVVM structure, and optional motion prompts.

Assessment: the most directly relevant application-level study. Unknowns: actual ONNX model sizes, tensor shapes, peak PSS/RSS on low-end CPU, execution provider, thread settings, decoder memory, and whether the pipeline fits the device.

Reproduction plan:
1. Inspect ONNX graphs and model artefacts; record file sizes and tensor dimensions.
2. Build the unmodified app first.
3. Measure preprocessing, denoiser, VAE decoder, frame conversion, and MediaCodec separately.
4. Test the published 17-frame configuration, then vary resolution/frame count as controlled ablations.
5. Repeat at least five cold and five warm runs; record crashes, memory peaks, and thermal state.

### 4.3 Neodragon (Qualcomm AI Research)
Code: https://github.com/qualcomm-ai-research/neodragon  
Project: https://qualcomm-ai-research.github.io/neodragon/  
Paper: https://arxiv.org/abs/2511.06055

Published: text-to-video, 49 frames at 24 FPS (about 2 seconds), 640 × 1024; Qualcomm reports about 6.7 seconds on a Hexagon NPU. Contributions include a distilled smaller text encoder, asymmetric decoder distillation, block pruning, and reduced sampling cost.

Assessment: important mobile text-to-video research, but headline performance depends on Qualcomm NPU hardware unavailable on the target Unisoc device. CPU/GPU porting would be a separate and likely impractical task.

Transferable ideas: distil oversized text encoders; distil decoders while preserving latent space; prune low-importance denoiser blocks and recover quality through distillation; reduce sampling steps carefully; isolate accelerator-specific kernels behind a portability layer.

### 4.4 MobileWan
Code: https://github.com/Qualcomm-AI-research/MobileWan  
Project: https://qualcomm-ai-research.github.io/MobileWan/

Published: adaptation of Wan2.2 5B; 5-second 480 × 832 video at 16 FPS; Qualcomm reports about 20-second generation on Snapdragon 8 Gen 6 at W8A16. Methods include recurrence distillation, chunk-wise autoregressive processing, causal linear attention, head pruning, sampling-step distillation, and memory-optimised VAE decoding.

Assessment: not a direct candidate for the 4 GB T612 handset. It is valuable architecture research: mobile generation quality can improve by restructuring inference and memory growth, not only by shrinking parameter count. Flagship Snapdragon performance does not imply low-end Android compatibility.

## 5. Goblin AI: API/client architecture
Repository: https://github.com/Itachi-1824/goblin-ai

Finding: advertises 30+ model aliases including Flux, SDXL, anime, and realistic styles, but acts as a client/interface to remote generation rather than shipping those model weights locally.

Useful ideas: provider abstraction, model alias catalogue, prompt/parameter normalisation, Python API, request/error handling, rate-limit handling, and separation of client from inference infrastructure.

Licence caution: repository LICENSE contains restrictive proprietary terms. Do not fork, modify, redistribute, or commercially use without permission. Reading publicly accessible code for understanding is distinct from permission to create derivative works. Independently implement provider routing using documented APIs and permissively licensed components; do not copy proprietary source.

## 6. Cross-project engineering lessons

| Technique | Benefit | Risk/cost | Measure |
|---|---|---|---|
| Quantisation | Smaller weights, often lower bandwidth | Quality loss, unsupported kernels | Peak RAM, latency, quality |
| Distillation | Smaller/faster student | Teacher/data/training cost | Quality gap and training compute |
| Fewer diffusion steps | Less iterative compute | Fidelity/coherence loss | Quality versus step count |
| Decoder distillation | Faster/smaller frame reconstruction | Latent mismatch | Decoder RAM and perceptual quality |
| Block/head pruning | Lower compute and memory | Removes useful capacity | Ablation and recovery results |
| Chunked/recurrent video | Bounds temporal working set | Boundary artefacts/drift | Memory growth and temporal coherence |
| Efficient attention | Less attention memory traffic | Backend-specific support | Actual delegate and peak RAM |
| Sequential model loading | Avoids simultaneous weights | Reload latency | Peak PSS and load time |
| Streaming frame encode | Avoids holding all frames | Pipeline complexity | Frame-buffer count and memory |

## 7. Four-gigabyte Android strategy

Priority:
1. Text-to-image: test a compact model such as Offpix Creative Lite; separately study a permissively licensed SD1.5 checkpoint/runtime.
2. Image-to-video: reproduce MobileI2VConsole on a development machine, then profile on the handset.
3. Text-to-video: use cloud/API for this phone for now; study Neodragon/MobileWan as research, not installation recommendations.
4. Enhancement/upscaling: investigate small single-purpose models; run after generation and unload the generator.

Runtime design:
- One inference model resident at a time.
- Explicit load/unload lifecycle.
- Bounded worker threads and reusable buffers.
- Avoid full-resolution intermediate copies.
- Incremental frame decode/encode.
- Treat lower resolution/frame count as explicit quality parameters.
- Store weights on disk; disk size is not runtime RAM.
- Measure process PSS/native allocations; Java heap alone is insufficient.
- Do not kill Android system processes. Close user apps only through normal user-controlled means.

## 8. OS/kernel repositories: relevance to mobile inference

The account contains OS/teaching-kernel forks and the prior discussion identified additional intended study targets. These are not generative models; they teach memory management, scheduling, virtual memory, device drivers, process isolation, and runtime foundations.

| Repository | Study focus | Relevance |
|---|---|---|
| xv6 RISC-V (mit-pdos/xv6-riscv) | Processes, paging, traps, filesystem | Process/memory lifecycle |
| xv6 book (mit-pdos/xv6-riscv-book) | Kernel concepts/source walkthrough | Learning reference |
| MentOS | Educational Unix-like kernel | Scheduler, memory, VFS, drivers |
| JOS | Teaching OS, address spaces and VM | User/kernel boundary |
| Pintos | Threads, VM, filesystems | Concurrency and virtual memory |
| Linux | Production kernel | Android kernel foundation, reclaim, scheduler, drivers |
| FreeBSD | Production Unix kernel | VM, scheduler, device/filesystem architecture |
| MINIX 3 | Microkernel OS | Service isolation/fault containment |
| seL4 | Formally verified microkernel | Capability security/isolation |
| Zephyr | Embedded RTOS | Small-footprint scheduling/device support |
| Redox | Rust OS | Memory safety and OS architecture |
| SerenityOS | Modern hobby OS | End-to-end OS implementation |
| Lions UNIX V6 source | Historical UNIX kernel | Foundational process/filesystem design |
| Lions commentary | Annotated UNIX V6 | Source-level teaching |
| MIT 6.828 2017 | JOS labs/course material | Kernel exercises and VM concepts |

Prior-discussion source links:
- xv6 RISC-V: https://github.com/mit-pdos/xv6-riscv
- xv6 book: https://github.com/mit-pdos/xv6-riscv-book
- MentOS: https://github.com/mentos-team/MentOS
- JOS: https://github.com/mit-pdos/jos
- Pintos: https://github.com/Stanford-PL/Stanford-Pintos
- Linux: https://github.com/torvalds/linux
- FreeBSD: https://github.com/freebsd/freebsd-src
- MINIX 3: https://github.com/Stichting-MINIX-Research-Foundation/minix
- seL4: https://github.com/seL4/seL4
- Zephyr: https://github.com/zephyrproject-rtos/zephyr
- Redox: https://github.com/redox-os/redox
- SerenityOS: https://github.com/SerenityOS/serenity
- Lions source: https://github.com/jacklin9/lions-unix-v6-source
- Lions commentary: https://github.com/marcilr/lions

Account inventory caveat: the connected GitHub listing confirms corresponding account repositories for MentOS, Linux, FreeBSD, MINIX, Zephyr, Redox, Serenity, seL4, Pintos, Lions, MobileWan, Neodragon, Local-Diffusion, Local Dream, MobileI2VConsole, and MobileI2V. The listing did not expose a reliable parent/fork flag for every repository. Some items above were planned but not all were confirmed as existing forks. JOS and Pintos were later excluded from the new planned-fork batch; Pintos is nevertheless present in the account inventory.

For OS source study, prioritise virtual memory (page tables, mappings, COW, reclaim, swap), memory pressure/OOM, scheduling, IPC/shared memory, DMA/GPU memory mapping, model storage/mmap/page cache, and isolation. Linux is most directly relevant to Android; teaching kernels are explanatory references, not Android replacements.

## 9. Proposed experiments

### A — low-memory image inference
Choose one checkpoint with a verified licence. Fix 256px, then 384px, then 512px. Compare supported precisions/quantisation. Record peak PSS, latency, thermal state, and output quality. Repeat after reboot and under background load.

### B — MobileI2V Android reproduction
Build unmodified first. Verify ONNX Runtime ABI/operator support. Profile denoiser and decoder separately. Vary frame count/resolution explicitly. If memory exceeds the safe budget, investigate streaming decoder and lower working resolution before architectural changes.

### C — video architecture
Reproduce a tiny synthetic temporal model before full diffusion. Compare full-sequence attention with chunked/recurrent processing. Measure activation memory as sequence length grows and inspect chunk-boundary coherence. Only then test distillation/pruning.

### D — mobile inference benchmark harness
Record device/SoC/ABI/Android build; runtime/provider; model hash, size and precision; input/output dimensions; cold/warm latency; peak PSS/RSS and native allocations; CPU/GPU utilisation where accessible; thermal throttling/process death; output checksum and human quality rating.

## 10. Conclusions and unresolved questions

Strong conclusions:
- Remote catalogues such as Goblin provide model variety without local weight residency, but depend on network/provider quotas.
- Compact local image generation is the most achievable target.
- MobileI2VConsole is the first concrete Android video pipeline worth reproducing.
- Neodragon and MobileWan demonstrate useful mobile-specific distillation and inference optimisation, but their published hardware does not match this handset.
- RAM claims must be measured on the target device, not inferred from parameter count or download size.

Unresolved:
- Does MobileI2VConsole run end-to-end on Unisoc T612?
- What is peak PSS including ONNX Runtime and Turbo-VAED?
- Which ONNX operators are efficient on the device CPU/GPU?
- Can video decoding be streamed without excessive frame buffers?
- Which permissively licensed SD1.5 checkpoint/runtime gives the best quality under a strict memory ceiling?
- What RAM is actually available to an app after boot and during realistic use?
- What training data, compute, and teacher model would be needed for a new 2–4 GB-class image/video generator?

## 11. Primary source register
- MobileI2V: https://github.com/hustvl/MobileI2V
- MobileI2VConsole: https://github.com/himadriHK/MobileI2VConsole
- Local Diffusion: https://github.com/rmatif/Local-Diffusion
- Local Dream: https://github.com/xororz/local-dream
- Neodragon: https://github.com/qualcomm-ai-research/neodragon
- Neodragon paper: https://arxiv.org/abs/2511.06055
- MobileWan: https://github.com/Qualcomm-AI-research/MobileWan
- MobileWan project: https://qualcomm-ai-research.github.io/MobileWan/
- Goblin AI: https://github.com/Itachi-1824/goblin-ai
- Offpix: https://play.google.com/store/apps/details?id=app.offpix.android
- Offpix technical details: https://offpix.diffwise.app/local-ai-image-generator

---
Status: initial research dossier committed. Device validation, exhaustive source tracing, exact per-repository licence audit, and deeper OS source studies remain open work.
