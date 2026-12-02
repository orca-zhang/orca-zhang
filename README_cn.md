<div align="center">

# Orca Zhang

**分布式系统 · 存储 · AI 基础设施**

15 年研发经验 · Tech Leader / Architect

[English](README.md) · [邮箱](mailto:orca.zhang@yahoo.com)

</div>

设计、研发并长期维护分布式存储、企业数据保护、社区服务与 AI 推理基础设施。能够快速进入新领域，从核心实现一路推进到上线及长期运维，专注**性能、高可用与成本优化**。

<p align="center">
  <a href="https://ghfind.com/u/orca-zhang?ref=badge">
    <img src="https://ghfind.com/api/card/mini/orca-zhang?variant=radar" alt="Orca Zhang 的 GHFind 贡献雷达图" width="370" />
  </a>
  <a href="https://gitwork.dev/orca-zhang">
    <img src="https://gitwork.dev/orca-zhang/opengraph-image" alt="Orca Zhang 的 Gitwork 个人卡片" width="320" />
  </a>
</p>

## 工程履历与成果

### 分布式存储与企业数据保护

- **备份与容灾**：优化核心存储引擎，推动商用备份容灾系统**整体性能提升 100%**，达到**世界领先水平**。
- **企业级网盘**：主导核心引擎研发，支撑基于**第四代分布式文件系统**构建的企业级网盘；其厂商**连续 8 年获得 Gartner 上榜认可**，为该类别**亚太地区唯一上榜厂商**。
- **分布式对象存储**：参与研发**日净流入量超过 1.5 PB** 的对象存储系统，优化基于 **Paxos / Gossip / LevelDB** 的存储系统，并主导归档存储服务从零到上线。
- **I/O 链路优化**：在 N100 / SSD / 千兆网络环境，将 4 KB 小文件传输从 **3–4 提升至 13,000+ files/s**；通过自研裸磁盘读取库，使文件系统操作提升 **5–6 倍**、备份审计提升 **1.9–2.2 倍**。

### 社区服务与通信平台

- **经长期运行验证的服务**：交付**私信、站内信、动态等社区服务**，上线后**稳定运行多年**。
- **直播服务架构**：完成服务改造，单接口达到**百万级 QPS**，改造期间 **0 线上事故**。
- **社区中台从零交付**：主导架构设计与研发，**3 个月交付 10+ 微服务**，支撑 **130+ 应用**接入，新业务上线周期从 **3 周缩短到 1 周**。
- **推送基础设施**　作为技术负责人整合 **3 套推送系统**，支撑**日 PV 上亿**。统一异构厂商回执，实现端到端业务漏斗、快速故障定位及全渠道推送撤回与覆盖。
- **送达率与时效**　通过失败重试、APNs 连接池、Redis 与标签缓存、厂商限额配速和在线用户优先，将送达率从 **20% 提升至 50%（+30 个百分点）**，送达时间降至原来的 **1/3**。千万级用户规模下，APNs 推送 **3 秒内送达**。
- **推送成本**　精简存储与下发链路，前五期成本从 **104 万元降至 24 万元**，第六期进一步降至 **5 万元/月**。
- **推送业务效果**：推送调起 **UV / DAU 从 11.8% 提升至最高 15.38%，之后保持不低于 13%**。

### 安全与生产基础架构

- **安全平台**：研发维护**反作弊、合规检测与实时风控系统**，完成账户体系国际化及合规改造。
- **基础架构长期维护**：维护公共服务、核心基础库与存储基础设施，覆盖 **C10K 连接处理**、单体向微服务演进、单元测试与 CI/CD。
- **可用性与连接质量**：优化 P2P / 中继网络连接，通过多源、双栈、DNS / IP 故障切换增强分发链路可用性。

### AI 推理与模型优化

- **671B 完整模型部署**：优化 ktransformers，**DeepSeek R1 671B 完整模型单请求解码达 28 tok/s**。量化为 Q2_K_XL，运行在双路 AMD EPYC 9275F、1 TB 内存和单张 RTX 4090 48 GB 上。DeepSeek 官方标注的**模型上下文窗口为 128K tokens**。[模型卡](https://huggingface.co/deepseek-ai/DeepSeek-R1)。
- **RTX 4060 推理**　14.28 GB 混合量化的 **Qwen3.5-35B-A3B** 运行在 Windows / **RTX 4060 8 GB** 上。三轮中位数为名义 **512 输入 token** 的 prefill **306.27 tok/s**，另一个名义 **128 输入、256 输出 token** 场景的 decode **56.71 tok/s**。
- **125B MoE 推理**　11 月 8 日 Orca L0 在固定代码与正文请求中实测净解码 **37.76–38.01 tok/s**，每次 **2,048 输入 / 128 输出 token**，运行时窗口设为 **8,192 token**。机器为 **Arc A770 16 GB、Xeon E5-2696 v4、256 GiB DDR3、Windows 10 22H2**。[基准与条件](https://github.com/orca-zhang/Strata-A770#performance)。
- **交付体积与 Embedding 效率**：将 Intel SYCL 推理分发包从 **10.6 GB 精简至 59 MB**；将 BGE-M3 蒸馏为 **4 层 INT8，体积 2.27 GB → 150 MB**，本地 Embedding 实测延迟 **200 → 20 ms/text**。

## 精选作品

### 📂 [filens](https://github.com/orca-zhang/filens)

面向 Agent 的本地文件 CLI 与纯前端预览引擎，复用 Rust / WASM 转换核心，文件留在本地。[在线体验](https://filens.cc/?lang=zh)。

<div align="center">
  <a href="https://github.com/orca-zhang/filens/blob/37646d97c4bfeafed122ed0199575af869691b12/docs/project-overview.zh-CN.md#filens-的独特能力">
    <picture>
      <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/orca-zhang/filens/37646d97c4bfeafed122ed0199575af869691b12/docs/assets/readme/highlights-mobile.zh-CN.png" />
      <img src="https://raw.githubusercontent.com/orca-zhang/filens/37646d97c4bfeafed122ed0199575af869691b12/docs/assets/readme/highlights.zh-CN.png" alt="filens 四大亮点包括自然语言调用文件能力、唯一真正开源的 PPTX 原生预览、唯一开源且支持纯前端原生渲染的 iWork 预览库，以及厂商标定与实时全景视频。" width="640" />
    </picture>
  </a>
  <p><sub>据我们所知，截至 2026-11-24 · <a href="https://github.com/orca-zhang/filens/blob/37646d97c4bfeafed122ed0199575af869691b12/docs/project-overview.zh-CN.md#filens-的独特能力">能力与实测</a></sub></p>
</div>

- **给 Agent 提供证据**：CLI 覆盖 **349 种文件扩展名**，支持本地读取、OCR、转换与嵌套压缩包搜索，输出原文片段、文档结构、可用的页面坐标及 JSON / Markdown。
- **复杂格式也能本地预览**：浏览器覆盖 **450 种文件扩展名**，包括 Office、现代 iWork、PDF、CAD / STEP、3D、RAW 与全景照片 / 视频；支持直接预览或本地 WASM 转换，具体能力见[格式支持与限制](https://github.com/orca-zhang/filens/blob/main/docs/support-matrix.md)。
- **集成与离线使用**　提供 Vue / JavaScript 接口与 DeepSeek Harness 插件。CLI 可导出包含原文件和预览引擎的自包含 HTML。
- **CLI 0.5.8** 的官方离线包下载体积为 **Lite 7.09–7.72 MiB**、**Full 24.87–27.48 MiB**，随平台而异。[发布包](https://github.com/orca-zhang/filens/releases/tag/v0.6.8)
- **Web 预览 0.3.8** 提供分包按需加载与单 JS 两种构建。2026-11-30 源码构建的单 JS 主体含 Vue、样式、Worker 与 WASM，Brotli 后为 **3.81 MB**，计入按需加载的 RAR / 7z 和 XLSX 正则资源后合计 **4.24 MB**。[构建体积记录](https://github.com/orca-zhang/filens/blob/37646d97c4bfeafed122ed0199575af869691b12/docs/preview-build-sizes.json)
- **移动端 SDK 0.1.9** 提供完整离线预览。iOS Swift Package 的源码 ZIP 为 **2.969 MiB**，Android Library 的源码 ZIP 为 **2.973 MiB**。[SDK 体积记录](https://github.com/orca-zhang/filens/blob/37646d97c4bfeafed122ed0199575af869691b12/docs/mobile-sdk-sizes.json)

### 🧠 [Strata-A770](https://github.com/orca-zhang/Strata-A770)

在 Intel Arc A770 上运行 **125B MoE 模型**的本地推理引擎。

- **显存与内存协作**：**16 GB 显存 + 系统内存**运行 Qwen3.8-Flash-Next，热点专家驻留显存，结合 XMX 计算与 MTP 推测解码。
- **Orca L0**：首选后端，提供可独立构建、MIT 授权的 **Level Zero 运行时与内核编译适配器**。宿主执行不链接 SYCL、Unified Runtime 或 oneMKL。[运行时代码](https://github.com/orca-zhang/Strata-A770/tree/main/orca-l0)。
- **Orca Direct**：实验后端，在 Windows 下编码 GPU 命令、经 D3DKMT 提交，执行时不依赖 SYCL、UR、Level Zero 或 Intel GPU 用户态驱动。[运行路径与状态](https://github.com/orca-zhang/Strata-A770#runtime-call-paths)。

**Orca L0 相对原 SYCL 后端的吞吐提升：**

| 测试场景 | decode 吞吐增幅 | prefill 吞吐增幅 |
| --- | ---: | ---: |
| Code2K | **+40.78%–41.01%** | **+54.35%–54.55%** |
| Prose2K | **+49.12%–49.31%** | **+52.72%–54.42%** |

上表比较 **2026-11-04 校正后的 SYCL** 与 **2026-11-08 Orca L0 配置**。实测机器为 **Xeon E5-2696 v4、256 GiB DDR3、Arc A770 16 GB、Windows 10 22H2**，Intel 驱动 `32.0.101.9034`。每个请求固定 **2,048 输入 / 128 输出 token**，预热后测量且关闭提示词复用。11 月 8 日的 L0 运行时上下文窗口设为 **8,192 tokens**。数据来自不同测试轮次，包含版本、缓存容量和 MTP 策略差异。[测试条件与原始数据](https://github.com/orca-zhang/Strata-A770#current-default-versus-sycl)。

**实验性 Orca Direct 的 prefill 记录**：11 月 4–5 日在同一台机器上另行对比当时的冻结构建，请求仍为 **2,048 输入 / 128 输出 token**。Code2K / Prose2K 的 prefill 吞吐相对 SYCL 分别提升 **71.26%–72.85% / 70.08%–71.53%**。[Direct 测试记录](https://github.com/orca-zhang/Strata-A770#historical-prefill-direct-and-l0-versus-sycl-november-45)。

### 🐋 [OrcaS](https://github.com/orcastor/orcas)

面向 NAS 和边缘设备的轻量 Go 内容寻址对象存储，支持 **S3 接口和 VFS 挂载**，采用客户端数据处理与默认批量操作。[当前版本 v0.2.2](https://github.com/orcastor/orcas/releases/tag/v0.2.2)。

- **端到端加密**：用户掌控密钥，SDK 在上传前逐块加密，读取时在客户端解密。
- **压缩要有实际收益**：跳过已识别的压缩格式，首块试压无收益便关闭压缩；先压缩，再加密。
- **分阶段内容去重**：先按文件大小与头部 XXH3 筛选，再以全量 XXH3 / SHA-256 校验；通过内容引用实现秒传与多版本复用。
- **批量贯穿存储链路**：批量查重与元数据更新，识别同一上传批次内的重复内容，小文件打包、大文件分块，减少往返与逐文件 I/O 开销。
- **S3 持久化与 VFS 元数据**　S3 小对象打包写入在数据和元数据持久化后返回成功。VFS 对目录和数据缓存设上限，为重叠日志写入建索引，并合并并发 `statfs` 查询。[存储改进](https://github.com/orcastor/orcas/releases/tag/v0.2.0)。
- **VFS 写入性能**　2025 年 11 月的 macOS / Apple M4 Pro 报告记录了 200 次 **4 KiB 缓冲写入**，达到 **115,646 次写入/秒**。**100 MiB** 写入在明文模式下为 **4.30 GiB/s**，Snappy 与 AES-256 同时开启时为 **2.99 GiB/s**。计时覆盖本地 VFS 写入和关闭。[VFS 报告](https://github.com/orcastor/orcas/blob/master/vfs/PERFORMANCE_OPTIMIZATION_FINAL.zh.md)。
- **v0.2.2 SDK 读写删**　**200 × 4 KiB 明文文件**的五轮中位数为**写入 769 文件/秒、读回 1,442 文件/秒、批删 10.52 ms**。**2 × 64 MiB** 开启 Snappy 与 AES-256 时为**写入 141.48 MiB/s、读回 473.68 MiB/s**。完整矩阵记录了 Windows 10 / Xeon E5-2696 v4 / NVMe 上的四种组态，并标出了 4 KiB 压缩加密读回失败的场景。[数据与复现](./docs/orcas-io-benchmark.md)。

## ZimaOS

### 🤖 [ZimaOS-Blue](https://github.com/IceWhaleTech/ZimaOS-Blue)

本地优先的 Go Agent 运行时，闲时内存 **19 MB**。核心思路是**执行可观测、预算可控制、变更有证据**。

- **LLM 协议互通**：支持 **4 种入口 × 4 种上游协议转换**，覆盖 **OpenAI Chat Completions、Responses、Anthropic Messages 与 Gemini**，处理不同中转站的工具 schema、参数载荷（包括空参数）、调用 / 结果 ID 和 SSE 事件差异，并与供应商验证、故障切换及熔断协同。[Schema 归一化实现](https://github.com/IceWhaleTech/ZimaOS-Blue/blob/HEAD/server/internal/toolschema/openai_compat.go)。
- **评估覆盖完整执行链路**：同一候选与固定基线贯穿 selector、execution、budget、cutover-readiness 门禁，让路由决策和执行结果可以比较。
- **原生能力优先于模型调用**：语音、OCR、PDF、文档转换与媒体任务优先走本地工具，在工作流真正需要时使用模型推理。
- **把网页访问当作有状态执行**：以 `HTTP → 代理提取 → 浏览器` 回退，结合挑战识别、Cookie / 会话复用和多浏览器引擎，处理真实站点的失败场景。
- **受控的技能演进**：失败与反复验证的经验生成候选修订，经后续评估、人工采纳及带谱系校验的回滚机制控制变更。[Harness 与演进设计](https://github.com/IceWhaleTech/ZimaOS-Blue/blob/HEAD/docs/guides/harness-evolution.mdx)。

### ⚙️ ZimaOS-AI

与 Blue 协同探索的本地推理 Go 控制面，处于实验分支阶段。

- **可复用的引擎接入**：Go SDK 与服务入口、原生后端绑定及硬件发现，为本地模型执行提供统一基础。
- **已落地的评测工具**：工具调用与基于上下文的知识问答 Harness 用例、执行器，以及模型 / 运行时候选的性能与质量对照。
- **后续规划**：网络 GPU；基于 Harness、结合本地硬件、内存与任务质量预算的动态量化；AI BMC 套件；设备无感休眠与唤醒编排。

### 🔗 Zima Share

面向 ZimaOS Files 和 Photos 的链接分享系统，从 NAS 向浏览器提供文件浏览、媒体预览和批量下载。

- **建连与断线恢复**　加密中继可先提供数据，后台继续探测 WebRTC 直连。断线后换路续传，保留已验证的文件范围，并继续检查授权、源文件版本与内容完整性。
- **正式接收页首屏**　Chrome 158 每组 5 次测试，桌面新会话首次内容绘制（FCP）中位数 **312 ms**。模拟手机弱网下，FCP 和 12 条真实文件行可见的耗时中位数分别为 **1.044 s** 和 **1.407 s**。
- **分享管理列表**　同一设备的认证网关 API 上，读取 50 条分享由 **1.544–1.564 s 降至 8.6–9.4 ms**。116 条完整列表由 **1.552 s 降至 12.0–12.3 ms**，响应与旧版一致。
- **照片渐进加载**　先批量显示 160 px 缩略图，再按需请求高清预览。同一 NAS 的 114 张照片分享，经正式信令与中继，在移动视口新会话中，首张解码可见由 **5.33–5.53 s 缩短至 1.88–2.47 s**，前 8 张由 **10.01–10.25 s 缩短至 2.08–2.73 s**，每版各测 2 次。
- **热缓存重开图库**　另用 Chrome 158 在正式接收页录制含 **24,978 张照片**的局域网 NAS 分享。桌面（1440 × 900）前 8 张解码可见耗时 **1.964 s**，模拟手机（390 × 844）前 4 张耗时 **1.203 s**。每个视口各录制一次热缓存重开。
- **按需端侧超分**　支持 **2× 和 4× 超分**。省流模式下，2× 超分在滚动停稳 200 ms 后按需加载 WASM Worker，只增强符合设备、输入像素和耗时预算的可见缩略图。2× 首次触发加载约 **14.2 kB（gzip）**。在 Apple M4 Pro 的本机 Chromium 测试中，相比浏览器直接放大小图，2× 超分后的三张样片 PSNR 提升 **0.22–0.62 dB**。

### 📸 ZimaOS Photos

面向 NAS 和私有存储的本地 AI 多媒体平台，覆盖媒体发现、索引、智能搜索、预览和相册分享。

- **媒体入库与复扫**　批量发现文件和写入数据库，分阶段执行元数据提取与 AI 处理，通过持久化检查点和幂等提交恢复中断任务。**2,000 张照片首次入库耗时 0.78 s，无变更复扫耗时 0.16 s**。2,000 项全部需要更新时，批量写入将复扫耗时中位数从 **14.68 s 降至 5.11 s，缩短 65.2%**。
  在隔离的 Intel N100（Linux 6.18.9，x86-64）上每组测 5 次取中位数。使用已预热的 tmpfs 上的 4 KiB JPEG，Manticore 启用 `binlog_flush=1` 并将记录持久化到 Btrfs SSD。计时仅覆盖扫描与数据库操作。
- **本地混合检索**　NCNN OCR、YOLO 和视觉语言模型在设备侧提取文字、物体与场景信息。基于 Manticore 的全文检索、结构化筛选和 **384 维 BGE 向量的 8-bit HNSW** 索引，结合归一化 RRF 融合结果，支持自然语言搜图、图中文字检索和跳转到命中的视频关键帧。
- **十万项图库浏览**　通过 Worker 布局、视口虚拟化与按滚动方向预取缩略图降低主线程负担。在 **10 万项合成图库、4 倍 CPU 减速**的固定滚动测试中，桌面和移动端四种布局的主线程任务累计耗时下降 **30%–62%**。
- **自适应缩略图编码**　按场景选择编码策略。128 × 128 缩略图平均 SSIM 为 **0.9927**，TinyPNG 为 **0.9233**。照片组 SSIM 同为 **0.9954**，Photos 输出体积小 **49.1%**。
- **媒体识别与 EXIF 净室解析**　参考 Magika 实现 Go 文件判型，按签名与容器结构识别，头尾最多读取 **8 KiB**，覆盖 **124 个扩展名**回退入口。4 KiB JPEG 内存判型耗时由 **8,885 降至 176.8 ns/op**，分配量由 **17,680 降至 16 B/op**。富 XMP 合成 HEIC 的完整元数据解析耗时 **5.73 ms**，逐文件启动的 ExifTool 13.50 为 **1.192 s**。
- **本地缩略图生成**　在 Intel N100 / 16 GB DDR4 / NVMe SSD 上，优化原生解码和缩放后，24 MP HEIC 冷缩略图耗时由 **1.98 s 降至 0.74 s**。TIFF 内嵌预览提取的分配量由 **64 MiB 降至不足 2 MiB**。
- **媒体处理峰值内存**　HEIF 原生解码缩放、有界并发和进程隔离控制内存峰值。N100 的隔离进程对照中，四路来源并发处理的峰值 RSS 中位数由 **761.96 MiB 降至 142.28 MiB**。

## 底层工具与关键设计

### 🦂 [Manticore Search](https://github.com/manticoresoftware/manticoresearch)

两份针对查询性能的上游 PR 仍开放。

- **DocID 点查与批量查询**　稀疏查询重复访问时按需构建有内存上限的 DocID → RowID 缓存。在 Intel N100 的 20 万行单 ID 查询中，同一构建开启 4 MiB 缓存后，**QPS 提升 30.29%，每次查询的服务端 CPU 耗时下降 26.87%**。[PR #5042](https://github.com/manticoresoftware/manticoresearch/pull/5042)
- **自适应文档块缓存**　复访时才缓存解码块，热点范围收窄时回收冷块占用的映射内存。在 500 万行测试中，访问范围收窄到 2 万热点行后，同为 512 MiB 缓存上限，自适应策略的进程 RSS 为 **167.9 MiB**，固定策略对照为 **772.9 MiB**。[测试报告](https://github.com/orca-zhang/manticoresearch/blob/ef20e8f8ec7bafa740eb2d5f8b1201e1e3dbad59/review/docid-tls/adaptive-docstore-2026-11-14/REPORT.md)
- **线程局部 reader 缓存**　复用同一会话和索引的 reader 查找，减少读取存储字段时对注册表的重复加锁。在 Apple M4 Pro 的 2 万行测试中，8 个客户端每次取回 256 行，关闭块缓存时 **QPS 提升 13.09%**，使用默认块缓存时基本持平。[PR #5045](https://github.com/manticoresoftware/manticoresearch/pull/5045)

### 💉 [yapi](https://github.com/ez8-co/yapi)

- **跨越进程与位宽边界**：用统一调用接口处理 x86 / x64 / WOW64，包括跨位宽的远程调用。
- **接口像本地调用，底层处理 ABI**：封装多参数传递与 64 位返回值，保持普通函数调用语法；单头文件，无需辅助 DLL 或外部 LIB。

### 🐞 [emock](https://github.com/ez8-co/emock)

- **一个宏覆盖六类函数**：虚函数、普通成员、静态、全局、变参及模板函数，无需为生产类添加 Mock 接口。
- **重载匹配与跳转安全**：结合 Windows PDB 符号匹配和近跳转 / 跳板，处理重载成员函数，避免 x64 长跳转覆盖短函数。

### 🔓 [unlocker](https://github.com/ez8-co/unlocker)

- **文件句柄与映射视图是两种占用**：分别检查打开的句柄与内存映射视图，处理关闭文件句柄后仍然存在的锁定，全程工作在用户态。
- **覆盖 Windows 边界情况**：保留名 / 畸形文件名、尾部点或空格、UNC 路径及跨位宽操作；避免特殊阻塞句柄拖住扫描。

### 📦 [unpack](https://github.com/orca-zhang/unpack)

基于 **Rust** 的可执行文件静态分析与解包工具，提供 CLI、Rust 库和通过 cgo 嵌入核心的 Go SDK。

- **格式支持**　内置 **22 种格式**，其中 **5 种支持原生解码**，UPX 通过官方后端解包。[格式列表](https://github.com/orca-zhang/unpack/blob/master/README_zh.md#formats)
- **多层解包**　递归处理多层加壳，记录各层的识别依据。

### 💜 [influxdb-cpp](https://github.com/orca-zhang/influxdb-cpp)

- **小体积，完整传输链路**：单头文件 C++ 查询 / 写入客户端，支持 HTTP、UDP 和批量写入，**不到 300 行**，仅使用标准库与系统库。
- **一套 HTTP 响应解析路径**：通过 **Duff's device 风格的状态机**复用 Content-Length 与 chunked 响应的正文处理逻辑。[实现源码](https://github.com/orca-zhang/influxdb-cpp/blob/HEAD/influxdb.hpp)。

### 🦄 [ecache](https://github.com/orca-zhang/ecache) / [ecache2](https://github.com/orca-zhang/ecache2)

- **优化应用的完整路径**：直接存对象指针，省掉序列化；预分配节点、紧凑索引链表与槽位复用，降低分配及 GC 压力。
- **低开销分片**：2 的幂次分桶分散锁竞争，以位掩码选桶；ecache2 支持泛型 key，整数直接选桶，双整数 key 通过异或选桶。
- **让过期处理开销可控**：共享 **100 ms 精度、每秒校准的时钟**，避免每次访问读取系统时间；惰性过期与槽位复用，省去定时全量清理。
- **保护热点命中率**：`LRU-2` 将重复访问的条目晋升至独立队列，避免遍历请求冲掉热数据；可选 Redis 失效同步缩小不一致窗口。[对比基准](https://benchplus.github.io/gocache/dev/bench/)覆盖吞吐、分配、GC 停顿与命中率。

### 🏎️ [borm](https://github.com/orca-zhang/borm) / [zorm](https://github.com/IceWhaleTech/zorm)

- **性能来自数据路径**：通过 `reflect2` 数据绑定、SQL / 元数据复用、按调用点和数据形状缓存，减少重复反射、SQL 构建与分配。
- **zorm v1.0.0** 在单连接 SQLite 内存库的六库对比中，**8 项操作有 7 项耗时中位数最低**。代表性的结构体查询较发版前基线**耗时下降 34%、分配次数减少 39%**，含 SQLite 驱动升级的影响。[基准报告](https://github.com/IceWhaleTech/zorm/releases/tag/v1.0.0)

### ✂️ [cad2x](https://github.com/orcastor/cad2x-converter)

- **提取 CAD 引擎，裁掉桌面框架**：衍生自 LibreCAD，深度裁剪 QtCore / QtGui，移除 QtWidgets、QtPrintSupport、GUI 平台、OpenGL 与 Boost 依赖。
- **约 2.9 MB 完成 CAD 转换**：DWG / DXF → DXF / PDF / PNG / SVG；Linux ARM64 可执行文件经 `strip` + UPX 后约 2.9 MB，字体资源另计。按需加载 TTF / TTC，复用系统字体。

### 🔬 [ezpp](https://github.com/ez8-co/ezpp)

- **量到函数、代码块与对象生命周期**：单头文件 C++ 剖析器，通过 RAII 作用域埋点与原子统计支持递归和多线程，可在运行时打印、保存和清空统计。
- **Agent 辅助剖析**　导出带调用树的 JSON，可用 `ezpp_hotspots.py` 在本机生成保留源码位置、调用次数、纳秒耗时和父调用链的热点摘要。`ezpp-profile` 技能让 Agent 据此定位瓶颈、对比剖析结果并提出下一步测量。
- **持续用于实战的优化工具**：为内部瓶颈定位而开发，现用于 Strata-A770 的 verifier、MTP、专家执行与缓存耗时分析，指导融合与调度实验；性能收益通过关闭剖析后的复测确认。[实际剖析记录](https://github.com/orca-zhang/Strata-A770/blob/main/bench/results/a770/ezpp-decode2k-2026-10-26.md)。

## 硬件设计与实践

### 算力硬件实机实践

围绕 NVIDIA Tesla、AMD Instinct MI50 等算力卡开展风冷 / 水冷、供电适配及硬件改装，贯通驱动、运行库与推理框架部署排障；持续积累**供电、热设计、嵌入式控制与高速互连**经验。

### 🧰 工作台与 AI 硬件

最近，我在用 **AI 辅助设计电路板**，也准备了一套自己的硬件工作台：

- **电路装配与返修**：SMT 贴片机、回流焊机、返修台、高频热风枪等。
- **结构加工与打样**：3D 打印机、CNC 机床、台锯等。

我想在 **AI 硬件**领域继续深耕，把代码、电路和加工装配连起来，做一些不一样的东西。

### ❄️ 计算卡散热改装小店

我也在闲鱼经营一家**中低端计算卡散热改装**小店。在这个细分领域，我觉得如今已经可以说做到了**国内前五**。靠着不一样的思路，持续打磨更专业的测试数据、更高的性价比和更好的性能。

在计算卡散热改装方面，我与部分高校和研究机构有合作，包括但不限于清华大学、上海交通大学、浙江大学、北京航空航天大学、上海海事大学、北京科技大学、南方科技大学、无锡某航空研究所（排名不分先后）。

欢迎海外朋友联系下单，可安排专业、靠谱的海外转运，目前业务已覆盖**东南亚、澳大利亚、加拿大**等地。

## 更多开源项目

| 项目 | 核心能力 |
| --- | --- |
| [idgen](https://github.com/orca-zhang/idgen) | 雪花算法发号器；Redis / 本地内存降级、NTP 同步、回跳保护与 JS 53 位精度安全。 |
| LRUCache · [Go](https://github.com/orca-zhang/lrucache) / [C++](https://github.com/ez8-co/linked_hash) / [JS](https://github.com/orca-zhang/cache.js) | 三种语言实现，C++ 通过 key 重载避免拷贝。 |
| [xpjson](https://github.com/ez8-co/xpjson) | C++ JSON 库，约 **1,500 行**、无外部依赖，基于 C++11 / TMP，支持 SSO / COW。 |

## 技术栈

`C++` · `Go` · `Python` · `Rust / WASM` · `TypeScript / JavaScript` · `Vue` · `Linux / Windows`

## 代码之外

<p align="center">
  <a href="./BeefWellington.jpeg">
    <img src="./BeefWellington.jpeg" alt="2022 年学做的惠灵顿牛排" width="240" />
  </a>
</p>

这是 2022 年学做的惠灵顿牛排。小愿望是开一家无锡小吃店，卖泡泡小馄饨、小笼馒头、玉兰饼、酸辣汤、苏式面。

## 联系

如果你对我的仓库感兴趣，关注的不只是 Star 数量，我很希望有机会和你“面对面”聊聊其中的 **know-how**：设计上的取舍、踩过的坑，以及那些藏在代码背后的想法。

我知道，有很多人和我一样，喜欢很 cool 的代码和很 cool 的事情，也正在使用、研究和欣赏这些好玩的东西。欢迎来交流，也欢迎一起动手做点不一样的东西。

技术交流、开源合作或硬件改装咨询，都可以联系：[orca.zhang@yahoo.com](mailto:orca.zhang@yahoo.com)。

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=orca-zhang&amp;hide=html&amp;layout=compact" alt="常用编程语言" height="150" />
  <img src="https://github-readme-stats.vercel.app/api?username=orca-zhang&amp;count_private=true&amp;line_height=20" alt="GitHub 统计" height="150" />
</p>
