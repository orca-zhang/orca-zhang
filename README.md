<div align="center">

# Orca Zhang

**Distributed Systems · Storage · AI Infrastructure**

15 years of engineering · Tech Leader / Architect

[简体中文](README_cn.md) · [Email](mailto:orca.zhang@yahoo.com)

</div>

I design, build and operate infrastructure for distributed storage, enterprise data protection, community services and AI inference. I learn new domains quickly and take systems from core implementation through rollout and long-term operations, with a focus on **performance, availability and cost**.

<p align="center">
  <a href="https://ghfind.com/u/orca-zhang?ref=badge">
    <img src="https://ghfind.com/api/card/mini/orca-zhang?variant=radar" alt="Orca Zhang's GHFind contribution radar" width="370" />
  </a>
  <a href="https://gitwork.dev/orca-zhang">
    <img src="https://gitwork.dev/orca-zhang/opengraph-image" alt="Orca Zhang's Gitwork profile card" width="320" />
  </a>
</p>

## Engineering track record

### Distributed storage & enterprise data protection

- **Backup & disaster recovery**: Optimized the core storage engine to deliver **+100% overall system performance**, bringing a commercial backup and disaster-recovery system to a **world-leading performance level**.
- **Enterprise file sharing**: Led core engine development for an enterprise file-sharing platform built on a **fourth-generation distributed filesystem**. Its vendor earned **8 consecutive years of Gartner recognition**, as the **only Asia-Pacific vendor listed in its category**.
- **Distributed object storage**: Contributed to the development of an object storage system with a **daily net data inflow of over 1.5 PB**, optimized **Paxos / Gossip / LevelDB** based storage, and led an archival storage service from zero to launch.
- **I/O optimization**: Raised 4 KB file transfer throughput from **3–4 to 13,000+ files/s** on N100 / SSD / gigabit networking; custom raw-disk reading improved filesystem operations **5–6×** and backup audits **1.9–2.2×**.

### Community services & communications

- **Services built to last**: Delivered **private messaging, inbox services and activity feeds** that have operated reliably in production **for years**.
- **Live-streaming architecture**: Reworked services to reach **million-scale QPS on a single endpoint**, with **zero production incidents during the migration**.
- **Community platform from zero**: Led architecture and delivery of **10+ microservices in 3 months**, supporting **130+ applications** and reducing new-business launch cycles from **3 weeks to 1 week**.
- **Push infrastructure.** Led consolidation of **3 push systems** serving **100M+ daily PV**. Unified vendor receipts for end-to-end funnel tracking and fault isolation, and shipped recall and replacement across push channels.
- **Delivery rate and timing.** Raised delivery from **20% to 50% (+30 percentage points)** and cut delivery time to **one-third**. Optimized retries, APNs connection pooling, Redis and tag caches, vendor pacing and online-user priority. APNs delivery was **within 3 seconds at 10M-user scale**.
- **Push cost.** In the first five phases, streamlined storage and delivery to cut costs from **CNY 1.04M to CNY 240K**. Phase six reached **CNY 50K per month**.
- **Push-driven engagement**: Raised **push-triggered app-launch UV / DAU from 11.8% to a peak of 15.38%**, keeping the ratio **at or above 13%**.

### Security & production infrastructure

- **Security platforms**: Built and maintained **anti-fraud, compliance-detection and real-time risk-control systems**; delivered account-system internationalization and regulatory compliance changes.
- **Core infrastructure ownership**: Maintained shared services, core libraries and storage infrastructure; supported **C10K connection handling**, monolith-to-microservice evolution, unit testing and CI/CD.
- **Availability & connectivity**: Optimized P2P / relay connectivity and hardened software distribution with multiple sources, dual-stack networking and DNS / IP failover.

### AI inference & model optimization

- **671B model deployment**: Optimized ktransformers to run the complete **DeepSeek R1 671B** model at **28 tok/s in single-request decode**. The Q2_K_XL build ran on dual AMD EPYC 9275F CPUs, 1 TB RAM and one RTX 4090 with 48 GB VRAM. DeepSeek lists a **128K-token model context window**. [Model card](https://huggingface.co/deepseek-ai/DeepSeek-R1).
- **RTX 4060 inference.** A 14.28 GB mixed-quantization **Qwen3.5-35B-A3B** build ran on Windows with an **RTX 4060 8 GB**. Three-run medians were **306.27 tok/s** for the nominal **512-token prefill** case and **56.71 tok/s** in a separate decode case with a nominal **128-token prompt and 256 generated tokens**.
- **125B MoE inference.** The November 8 Orca L0 benchmark reached **37.76–38.01 tok/s net decode** across fixed code and prose workloads with **2,048 input and 128 output tokens** and an **8,192-token runtime context**. The test ran on an **Arc A770 16 GB, Xeon E5-2696 v4, 256 GiB DDR3 and Windows 10 22H2**. [Benchmark and conditions](https://github.com/orca-zhang/Strata-A770#performance).
- **Deployment & embedding efficiency**: Trimmed the Intel SYCL inference distribution from **10.6 GB to 59 MB**. Distilled BGE-M3 into a **4-layer INT8 model, 2.27 GB → 150 MB**, with measured local embedding latency **200 → 20 ms/text**.

## Selected work

### 📂 [filens](https://github.com/orca-zhang/filens)

A local file CLI for Agents and a pure frontend preview engine, sharing a Rust / WASM conversion core. Files stay on your device. [Try it online](https://filens.cc/?lang=en).

<div align="center">
  <a href="https://github.com/orca-zhang/filens/blob/37646d97c4bfeafed122ed0199575af869691b12/docs/project-overview.md#what-makes-filens-different">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/orca-zhang/filens/37646d97c4bfeafed122ed0199575af869691b12/docs/assets/readme/highlights-mobile.en.png" />
      <img src="https://raw.githubusercontent.com/orca-zhang/filens/37646d97c4bfeafed122ed0199575af869691b12/docs/assets/readme/highlights.en.png" alt="Four filens highlights cover natural-language tasks for Agents, truly open-source native PPTX previews, the only open-source iWork preview library with pure frontend native rendering, and camera calibration for real-time panorama video." width="640" />
    </picture>
  </a>
  <p><sub>To our knowledge, as of November 24, 2026 · <a href="https://github.com/orca-zhang/filens/blob/37646d97c4bfeafed122ed0199575af869691b12/docs/project-overview.md#what-makes-filens-different">Capabilities and measurements</a></sub></p>
</div>

- **Evidence for Agents**: The CLI covers **349 file extensions**, with local reading, OCR, conversion and nested-archive search. Outputs include original passages, document structure, available page coordinates and JSON / Markdown.
- **Complex formats, local previews**: The browser covers **450 file extensions**, including Office, modern iWork, PDF, CAD / STEP, 3D, RAW and panoramic photos / video, through direct preview or local WASM conversion. [Coverage and limits](https://github.com/orca-zhang/filens/blob/main/docs/support-matrix.md).
- **Integration and offline use** are supported through Vue / JavaScript APIs and a DeepSeek Harness plugin. The CLI can export self-contained HTML with the original file and preview engine included.
- **CLI 0.5.8** offline downloads are **7.09–7.72 MiB for Lite** and **24.87–27.48 MiB for Full**, depending on the platform. [Release downloads](https://github.com/orca-zhang/filens/releases/tag/v0.6.8)
- **Web preview 0.3.8** offers on-demand split modules and an all-in-one JS build. In the November 30, 2026 source build, the main JS includes Vue, styles, workers and WASM at **3.81 MB Brotli**, or **4.24 MB** with the on-demand RAR / 7z and XLSX regex assets. [Build measurements](https://github.com/orca-zhang/filens/blob/37646d97c4bfeafed122ed0199575af869691b12/docs/preview-build-sizes.json)
- **Mobile SDKs 0.1.9** include the full offline preview runtime. The iOS Swift Package source ZIP is **2.969 MiB** and the Android Library source ZIP is **2.973 MiB**. [SDK size measurements](https://github.com/orca-zhang/filens/blob/37646d97c4bfeafed122ed0199575af869691b12/docs/mobile-sdk-sizes.json)

### 🧠 [Strata-A770](https://github.com/orca-zhang/Strata-A770)

Local inference for a **125B MoE model** on Intel Arc A770.

- **GPU and system memory**: **16 GB VRAM + system RAM** runs Qwen3.8-Flash-Next, keeping hot experts in VRAM and using XMX compute and MTP speculative decoding.
- **Orca L0** is the preferred backend and provides a standalone, MIT-licensed **Level Zero runtime and kernel compiler adapter**. Host execution does not link SYCL, Unified Runtime or oneMKL. [Runtime source](https://github.com/orca-zhang/Strata-A770/tree/main/orca-l0).
- **Orca Direct** is experimental. It encodes GPU commands and submits them through Windows D3DKMT, without SYCL, UR, Level Zero or Intel's GPU user-mode driver at execution time. [Paths and status](https://github.com/orca-zhang/Strata-A770#runtime-call-paths).

**Orca L0 throughput gains over the original SYCL backend:**

| Scenario | Decode throughput gain | Prefill throughput gain |
| --- | ---: | ---: |
| Code2K | **+40.78%–41.01%** | **+54.35%–54.55%** |
| Prose2K | **+49.12%–49.31%** | **+52.72%–54.42%** |

The table compares the **corrected November 4, 2026 SYCL build** with the **November 8 Orca L0 configuration** on a **Xeon E5-2696 v4** system with **256 GiB DDR3 and Arc A770 16 GB**, running **Windows 10 22H2** with Intel driver `32.0.101.9034`. Each request used **2,048 input / 128 output tokens**, measured after warmup with prompt reuse disabled. The November 8 L0 configuration used an **8,192-token runtime context window**. Measurements come from separate cohorts and include differences in versions, cache capacity and MTP policy. [Conditions and raw data](https://github.com/orca-zhang/Strata-A770#current-default-versus-sycl).

**Experimental Orca Direct prefill results**: A separate November 4–5 cross-cohort comparison on the same machine used the same **2,048-input / 128-output** workloads. Prefill gains over SYCL were **71.26%–72.85% / 70.08%–71.53%** for Code2K / Prose2K on the frozen builds from that stage. [Direct measurements](https://github.com/orca-zhang/Strata-A770#historical-prefill-direct-and-l0-versus-sycl-november-45).

### 🐋 [OrcaS](https://github.com/orcastor/orcas)

Lightweight Go content-addressable storage for NAS and edge systems with an **S3 API and VFS mounts**, client-side data processing and default batching. [Current release v0.2.2](https://github.com/orcastor/orcas/releases/tag/v0.2.2).

- **End-to-end encryption**: User-controlled keys; the SDK encrypts each chunk before upload and decrypts it on read.
- **Compression that earns its cost**: Skip recognized compressed formats; test the first chunk and disable compression if it does not shrink. Compress before encrypting.
- **Staged content deduplication**: File size and header XXH3 filter candidates before full XXH3 / SHA-256 checks; content references enable instant uploads and reuse across versions.
- **Batching through the storage path**: Batch reference checks and metadata updates, deduplicate within an upload batch, pack small files and chunk large ones to reduce round trips and per-file I/O.
- **S3 persistence and VFS metadata.** S3 acknowledges packed small-object writes after their data and metadata are persisted. VFS bounds directory and data caches, indexes overlapping journal writes, and coalesces concurrent `statfs` calls. [Storage changes](https://github.com/orcastor/orcas/releases/tag/v0.2.0).
- **VFS write performance.** In the November 2025 macOS / Apple M4 Pro report, 200 buffered **4 KiB writes** reached **115,646 writes/s**. The **100 MiB** write reached **4.30 GiB/s** in plain mode and **2.99 GiB/s** with Snappy and AES-256. The benchmark timed the local VFS write and close path. [VFS report](https://github.com/orcastor/orcas/blob/master/vfs/PERFORMANCE_OPTIMIZATION_FINAL.zh.md).
- **v0.2.2 SDK read, write and delete.** With **200 × 4 KiB plain files**, five-run medians were **769 files/s write**, **1,442 files/s read** and **10.52 ms for the delete batch**. With **2 × 64 MiB** and Snappy plus AES-256, the SDK recorded **141.48 MiB/s write** and **473.68 MiB/s read**. The full matrix covers four codec modes on Windows 10 / Xeon E5-2696 v4 / NVMe, and records the combined-mode readback failure for 4 KiB objects. [Measurements and benchmark](./docs/orcas-io-benchmark.md).

## ZimaOS

### 🤖 [ZimaOS-Blue](https://github.com/IceWhaleTech/ZimaOS-Blue)

A local-first Go Agent runtime with **19 MB** idle memory. The design centers on **observable execution, controlled budgets and evidence before promotion**.

- The **LLM gateway** translates among **OpenAI Chat Completions, Responses, Anthropic Messages and Gemini**, supporting **4 client protocols × 4 upstream formats**. It normalizes relay-specific tool schemas, argument payloads (including empty arguments), call / result IDs and SSE events. Compatibility handling sits alongside provider verification, failover and circuit breakers. [Schema normalization](https://github.com/IceWhaleTech/ZimaOS-Blue/blob/HEAD/server/internal/toolschema/openai_compat.go).
- **Evaluate the whole execution path**: One candidate and a fixed baseline connect selector, execution, budget and cutover-readiness gates, keeping routing decisions and execution results comparable.
- **Native capabilities before model calls**: Route voice, OCR, PDF, document conversion and media work through local tools; use model reasoning where the workflow needs it.
- **Treat web access as stateful execution**: `HTTP → proxy extraction → browser` fallback, challenge detection, cookie / session reuse and multiple browser engines handle real-site failures.
- **Controlled skill evolution**: Failures and repeated grounded lessons produce candidate revisions; follow-up evaluation, human promotion and lineage-checked rollback govern adoption. [Harness and evolution](https://github.com/IceWhaleTech/ZimaOS-Blue/blob/HEAD/docs/guides/harness-evolution.mdx).

### ⚙️ ZimaOS-AI

An experimental Go control plane for local inference, developed alongside Blue.

- **Reusable engine integration**: Go SDK and service entry points, native backend bindings and hardware discovery provide a shared foundation for local model execution.
- **Evaluation tools already built**: Task-level Harness cases and runners for tool calling and grounded QA, alongside performance / quality comparisons for model and runtime candidates.
- **Roadmap**: Network-attached GPUs; Harness-guided dynamic quantization tuned to local hardware, memory and task-quality budgets; an AI BMC suite; transparent device sleep / wake orchestration.

### 🔗 Zima Share

Link sharing for ZimaOS Files and Photos, with file browsing, media previews and batch downloads from a NAS to the browser.

- With **relay-first connection setup**, the browser can receive data over an encrypted relay while probing for a direct WebRTC path in the background. Transfers can resume over another path, retaining verified ranges and enforcing authorization, source-version and integrity checks.
- **Production receiver startup** reached a median first contentful paint (FCP) of **312 ms** in fresh desktop Chrome 158 sessions. On simulated mobile under a slow-network profile, median FCP was **1.044 s** and 12 real file rows became visible at a median of **1.407 s**, with five runs per scenario.
- **Share management queries** for 50 shares fell from **1.544–1.564 s to 8.6–9.4 ms** on one device's authenticated gateway API. The full 116-share response fell from **1.552 s to 12.0–12.3 ms** and matched the previous response.
- **Progressive photo loading.** Batch 160 px thumbnails before requesting sharper previews. In fresh mobile-viewport sessions against the same 114-photo NAS share over production signaling and relay, the first decoded photo appeared in **1.88–2.47 s, down from 5.33–5.53 s**. The first eight appeared in **2.08–2.73 s, down from 10.01–10.25 s**. Two runs per build.
- **Warm-cache gallery reopen.** In a separate Chrome 158 production-receiver recording of a LAN NAS share with **24,978 photos**, the first eight decoded photos appeared in **1.964 s** on desktop (1440 × 900) and the first four in **1.203 s** on an emulated phone (390 × 844). One warm-cache recording per viewport.
- **On-demand super-resolution** supports **2× and 4× upscaling**. In data-saving mode, the 2× path loads a WASM Worker after scrolling stops for 200 ms and enhances visible thumbnails within device, pixel and latency budgets. The first 2× activation loads about **14.2 kB gzipped**. In local Chromium tests on an Apple M4 Pro, 2× super-resolution improved PSNR by **0.22–0.62 dB** across three sample photos compared with direct browser scaling.

### 📸 ZimaOS Photos

A local AI media platform for NAS and private storage, covering media discovery, indexing, intelligent search, previews and album sharing.

- **Media indexing and rescans** batch file discovery and database writes, run metadata extraction and AI processing in separate stages, and resume interrupted work from persistent checkpoints with idempotent commits. Registered **2,000 photos in 0.78 s** and rescanned the unchanged collection in **0.16 s**. When all 2,000 assets needed updates, bulk writes cut median rescan time by **65.2%, from 14.68 s to 5.11 s**.
  Results are five-run medians on an isolated Intel N100 running Linux 6.18.9 (x86-64), with 4 KiB JPEGs on warm tmpfs and Manticore persisting records to a Btrfs SSD with `binlog_flush=1`. Timing was limited to scanning and database operations.
- **Local hybrid search** extracts text, objects and scene descriptions on-device with NCNN OCR, YOLO and a vision-language model. It combines Manticore full-text search, structured filters and an **8-bit HNSW index of 384-dimensional BGE embeddings**, using normalized reciprocal rank fusion for natural-language queries, text-in-image search and jumps to matching video keyframes.
- **Browsing a 100,000-item gallery** uses Worker-based layout, viewport virtualization and scroll-direction-aware thumbnail prefetching. In a scripted scroll test with a synthetic gallery and **4× CPU slowdown**, total main-thread task time fell **30%–62%** across four desktop and mobile layout scenarios.
- **Adaptive thumbnail encoding** uses scene-specific settings. For 128 × 128 thumbnails, mean SSIM was **0.9927** for Photos auto and **0.9233** for TinyPNG. Photos produced **49.1% smaller** thumbnails in the photo group at the same **0.9954 SSIM**.
- **Media detection and clean-room EXIF parsing** run in Go. The Magika-inspired detector checks signatures and containers using up to **8 KiB** and provides fallbacks for **124 extensions**. In-memory 4 KiB JPEG detection time fell from **8,885 to 176.8 ns/op**, with allocations down from **17,680 to 16 B/op**. Extended metadata parsing on synthetic XMP-rich HEIC took **5.73 ms**, compared with **1.192 s** for ExifTool 13.50 launched per file.
- **Local thumbnail generation.** On an Intel N100 with 16 GB DDR4 and an NVMe SSD, native decode and scaling cut cold thumbnail generation for a 24 MP HEIC from **1.98 s to 0.74 s**. Extracting an embedded TIFF preview allocated **under 2 MiB, down from 64 MiB**.
- **Peak memory during media processing** is bounded through native HEIF decode and scaling, concurrency limits and process isolation. In isolated N100 tests, median peak RSS across four concurrent HEIF sources fell from **761.96 MiB to 142.28 MiB**.

## Systems libraries & design decisions

### 🦂 [Manticore Search](https://github.com/manticoresoftware/manticoresearch)

Two upstream PRs for query performance remain open.

- **DocID point and batch lookups** build a memory-bounded DocID → RowID cache on repeated sparse queries. In a 200,000-row single-ID benchmark on Intel N100, enabling a 4 MiB cache in the same build raised **QPS by 30.29%** and cut **server CPU time per query by 26.87%**. [PR #5042](https://github.com/manticoresoftware/manticoresearch/pull/5042)
- **Adaptive docstore block caching** admits decoded blocks on repeat access and reclaims mapped memory from cold blocks as the working set shrinks. After access narrowed to 20,000 hot rows in a 5-million-row benchmark, process RSS was **167.9 MiB** with adaptive caching and **772.9 MiB** with the fixed policy, both with a 512 MiB cache ceiling. [Benchmark report](https://github.com/orca-zhang/manticoresearch/blob/ef20e8f8ec7bafa740eb2d5f8b1201e1e3dbad59/review/docid-tls/adaptive-docstore-2026-11-14/REPORT.md)
- **Thread-local docstore reader caching** reuses reader lookups for the same session and index, avoiding repeated registry locking during stored-field reads. In a 20,000-row Apple M4 Pro test with eight clients and 256 rows returned per query, **QPS rose 13.09%** with the block cache disabled and was nearly flat with the default block cache. [PR #5045](https://github.com/manticoresoftware/manticoresearch/pull/5045)

### 💉 [yapi](https://github.com/ez8-co/yapi)

- **Bridge process and bitness boundaries**: A common calling interface across x86 / x64 / WOW64, including cross-bitness remote calls.
- **Local-style API, explicit ABI work**: Marshal multiple arguments and 64-bit results behind ordinary call syntax; header-only, with no helper DLL or external LIB.

### 🐞 [emock](https://github.com/ez8-co/emock)

- **Mock six function families with one macro**: Virtual, non-virtual, static, global, variadic and template functions, without adding mock interfaces to production classes.
- **Resolve overloads and patch safely**: Windows PDB symbol matching plus near-jump trampolines address overloaded methods and avoid long-jump overwrites of short x64 functions.

### 🔓 [unlocker](https://github.com/ez8-co/unlocker)

- **A handle and a mapped view are different owners**: Inspect both open handles and memory-mapped views to handle locks that survive closing a file handle, entirely in user mode.
- **Handle Windows edge cases**: Reserved / malformed names, trailing dots or spaces, UNC paths and cross-bitness operations; avoid scan stalls on blocking special handles.

### 📦 [unpack](https://github.com/orca-zhang/unpack)

A **Rust** toolkit for static executable analysis and unpacking, available as a CLI, a Rust library and a Go SDK that embeds the core via cgo.

- **Format support** spans **22 built-in formats**, with **five native decoders** and unpacking through the official UPX backend. [Format list](https://github.com/orca-zhang/unpack#formats)
- **Layered unpacking** processes nested packing layers and records the detection evidence for each layer.

### 💜 [influxdb-cpp](https://github.com/orca-zhang/influxdb-cpp)

- **Small client, complete transport path**: Header-only C++ query / write client with HTTP, UDP and batch writes, under **300 LOC**, using standard and system libraries.
- **One HTTP body parser**: A **Duff's-device-style state machine** shares body handling between Content-Length and chunked responses. [Implementation](https://github.com/orca-zhang/influxdb-cpp/blob/HEAD/influxdb.hpp).

### 🦄 [ecache](https://github.com/orca-zhang/ecache) / [ecache2](https://github.com/orca-zhang/ecache2)

- **Optimize the application's full path**: Store object pointers directly to avoid serialization; preallocated nodes, compact index-based links and slot reuse reduce allocation and GC pressure.
- **Cheap sharding**: Power-of-two buckets reduce lock contention and use bitmask selection. ecache2 adds generic keys: integers select shards directly; paired integer keys use XOR.
- **Keep expiry work predictable**: A shared **100 ms clock, calibrated every second**, avoids per-access clock calls; lazy expiry and slot reuse avoid periodic full-cache cleanup.
- **Protect the hot set**: `LRU-2` promotes reused entries to a separate queue so scans do not displace hot data. Optional Redis invalidation narrows stale-data windows. [Comparative benchmarks](https://benchplus.github.io/gocache/dev/bench/) cover throughput, allocations, GC pauses and hit rate.

### 🏎️ [borm](https://github.com/orca-zhang/borm) / [zorm](https://github.com/IceWhaleTech/zorm)

- **Performance comes from the data path**: `reflect2` data binding, SQL / metadata reuse and shape-aware call-site caches reduce repeated reflection, query construction and allocations.
- **zorm v1.0.0** had the lowest median time in **7 of 8 operations** against five other Go libraries on single-connection, in-memory SQLite. A representative struct query took **34% less time** with **39% fewer allocations** than the pre-release baseline. That comparison includes a SQLite driver upgrade. [Benchmarks](https://github.com/IceWhaleTech/zorm/releases/tag/v1.0.0)

### ✂️ [cad2x](https://github.com/orcastor/cad2x-converter)

- **Extract the CAD engine, trim the desktop stack**: Derived from LibreCAD; deeply trimmed QtCore / QtGui and removed QtWidgets, QtPrintSupport, GUI platform, OpenGL and Boost dependencies.
- **CAD conversion in ~2.9 MB**: DWG / DXF → DXF / PDF / PNG / SVG in a Linux ARM64 executable after `strip` + UPX, with font assets separate. Lazy TTF / TTC loading reuses system fonts.

### 🔬 [ezpp](https://github.com/ez8-co/ezpp)

- **Measure functions, blocks and object lifetimes**: Header-only C++ instrumentation with RAII scopes and atomic statistics, supporting recursion and multiple threads, with runtime print / save / clear controls.
- **Agent-assisted profiling** exports JSON call trees, and `ezpp_hotspots.py` generates a local hotspot summary with source locations, call counts, nanosecond timings and parent call paths. The `ezpp-profile` skill helps agents pinpoint bottlenecks, compare profiles and suggest the next measurement.
- **An optimization workhorse**: Built for internal bottleneck diagnosis; now used in Strata-A770 to isolate verifier, MTP, expert execution and cache costs, guiding fusion and scheduling experiments. Gains are checked with profiling disabled. [Applied profiling](https://github.com/orca-zhang/Strata-A770/blob/main/bench/results/a770/ezpp-decode2k-2026-10-26.md).

## Hardware design & hands-on work

### Hands-on GPU systems

NVIDIA Tesla and AMD Instinct MI50 cooling, power adaptation and hardware modifications, followed through driver, runtime and inference-framework bring-up. These projects deepen my practical understanding of **power delivery, thermals, embedded control and high-speed interconnects**.

### 🧰 Workshop & AI hardware

Lately I've been using **AI to help design circuit boards** and have equipped my own hardware workshop:

- **Electronics assembly and repair**: SMT pick-and-place machine, reflow oven, rework station, high-frequency hot-air gun and more.
- **Mechanical prototyping and machining**: 3D printer, CNC machine, table saw and more.

I want to go deeper into **AI hardware**, bringing code, circuits, machining and assembly together to make something different.

### ❄️ Compute-card cooling shop

I also run a Xianyu shop specializing in **cooling modifications for low- and mid-range compute cards**. In this niche, I'd place my shop among **China's top five**. Different ideas have led to more rigorous test data, better value and better performance.

I've collaborated with several universities and research institutes on compute-card cooling modifications. Collaborators include Tsinghua University, Shanghai Jiao Tong University, Zhejiang University, Beihang University, Shanghai Maritime University, the University of Science and Technology Beijing, Southern University of Science and Technology, and an aviation research institute in Wuxi (listed in no particular order).

International customers are welcome to get in touch to place an order. I can arrange reliable international forwarding and already serve **Southeast Asia, Australia, Canada** and beyond.

## More open source

| Project | Highlights |
| --- | --- |
| [idgen](https://github.com/orca-zhang/idgen) | Snowflake IDs; Redis / local fallback, NTP synchronization, rollback protection and JS-safe 53-bit IDs. |
| LRUCache · [Go](https://github.com/orca-zhang/lrucache) / [C++](https://github.com/ez8-co/linked_hash) / [JS](https://github.com/orca-zhang/cache.js) | Three implementations; the C++ version avoids copying through key overloading. |
| [xpjson](https://github.com/ez8-co/xpjson) | C++11 JSON library; about **1,500 LOC**, no external dependencies, TMP, SSO and COW. |

## Tech stack

`C++` · `Go` · `Python` · `Rust / WASM` · `TypeScript / JavaScript` · `Vue` · `Linux / Windows`

## Beyond code

<p align="center">
  <a href="./BeefWellington.jpeg">
    <img src="./BeefWellington.jpeg" alt="A Beef Wellington I learned to make in 2022" width="240" />
  </a>
</p>

A Beef Wellington I learned to make in 2022. Someday I'd like to open a small Wuxi snack shop, serving bubble wontons, steamed buns, magnolia cakes, hot and sour soup, and Suzhou-style noodles.

## Contact

If my repositories interest you beyond their star counts, I'd love the chance to talk “face to face” about the **know-how** behind them: the design tradeoffs, lessons learned and ideas behind the code.

I know many of you enjoy cool code and cool things as much as I do, and are using, studying and appreciating these projects. Come say hello, or let's build something different together.

For technical discussions, open-source collaboration or hardware modification inquiries, email [orca.zhang@yahoo.com](mailto:orca.zhang@yahoo.com).

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=orca-zhang&amp;hide=html&amp;layout=compact" alt="Most used languages" height="150" />
  <img src="https://github-readme-stats.vercel.app/api?username=orca-zhang&amp;count_private=true&amp;line_height=20" alt="GitHub statistics" height="150" />
</p>
