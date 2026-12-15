# 阶段 0 研究：技术决策与取舍

**功能**: 视频创作 Agent | **日期**: 2026-12-15 | **规格**: [spec.md](./spec.md) | **方案**: [plan.md](./plan.md)

规格中没有待澄清项；本文解决的是实现层未知项。每条按「决策 / 理由 / 被否方案」记录，
标有「待验证」的条目须在任务 T0 的限时实验内确认，未确认前不得在其上继续实现。

**本次修订（用户反馈）**：不重复实现已有开源能力。渲染引擎、预览播放器、时间轴、转场、音频混合、
字幕渲染与编码一律改用现成开源组件；自研范围收缩到「本项目特有的领域逻辑」，见「开源组件清单与自研边界」。

## R1 语言与运行时

**决策**：TypeScript 全栈；Node.js 22 LTS 及以上；pnpm workspaces 单仓库。

**理由**：规格涉及 37 条功能需求、12 条实体与三类契约（HTTP、合成规格、Agent 工具），
类型与运行时校验是主要错误来源。Zod 在前端、后端与渲染器共享同一 schema，
是「一处改动、三处同步」成本最低的做法。Node 22 自带 fetch、`node:test` 与较新的 V8，适合本地工具。

**被否方案**：
- Python 后端（FastAPI）：视频与图像生态好，但前端与渲染层仍需 TS，会出现三套类型定义。
- 纯前端（浏览器内用 ffmpeg.wasm 剪辑）：大素材与长成片受内存与多线程限制，10 分钟导出目标难以达成。

## R2 渲染引擎：Remotion 统一预览与成片

**决策**：`packages/compositions` 写成标准 Remotion 组合组件树，而非自研图形层与帧捕获：

- 时间轴与确定性：`<Composition>`、`<Sequence>`、`<TransitionSeries>`、`useCurrentFrame()`、`useVideoConfig()`、`<Freeze>`。
- 3D 战术动画：`@remotion/three`（Three.js 场景由帧号驱动，而非墙钟时间）。
- 素材与音频：`<OffthreadVideo>` 配合 `startFrom`/`endAt` 表达入点/出点，`<Audio>` 的 `volume` 函数做旁白与音乐压低。
- 浏览器预览：`@remotion/player` 的 `<Player>` 与 `PlayerRef.seekTo()`。
- 成片导出：`@remotion/renderer` 的 `bundle` + `renderMedia` / `renderStill`，按帧范围渲染。
- 转场：`@remotion/transitions` 预设（`fade` / `slide` / `wipe`）。
- 字幕：`@remotion/captions` 做断行与时间轴，由 React 组件渲染进画面。
- 字体：`@remotion/fonts` 的 `loadFont`，配合 Remotion 的 `delayRender`/`continueRender` 等待字形就绪。

**理由**：上一版方案的 `packages/compositions`（React + Three.js + `seek(tMs)`）加 `packages/render`
（Playwright 逐帧截屏 → ffmpeg 滤镜图）实质上是在重造 Remotion：逐帧确定性时间轴、并发渲染、
帧范围渲染、媒体抽帧、音频混合、字幕时间轴与编码封装全部要自己写一遍。
改用 Remotion 后，浏览器预览与成片渲染天然共用同一组件树，消除了「预览一种效果、导出另一种效果」的风险，
且 `<Player>` 直接提供拖动、播放头与精确跳转，正是 R10 与 SC-006 需要的能力。
用户是 web 全栈开发，React 写视频与既有技能栈一致。

**许可说明**：Remotion 对个人与小团队免费，公司使用需按其许可评估；HyperFrames 有套餐用量额度。
本项目为创作者本人使用的个人工具（FR-032），符合 Remotion 免费范围；若将来改为商业多用户服务，须重新评估许可。

**被否方案**：
- 自研 Playwright Chromium 逐帧捕获 + ffmpeg 滤镜图（上一版 R2/R4）：重复实现框架已提供的能力，违背章程原则 II。
- 仅用 HTML/CSS 动画 + HyperFrames 导出：见 R3，只覆盖整幅图形镜头。
- 用 canvas 手绘全部图形：排版与中文字形处理成本远高于使用 DOM/React。
- 在浏览器内用 `MediaRecorder` 录制预览：时间不准、丢帧，无法作为成片来源。

**待验证（T0-1）**：`renderMedia` 帧渲染吞吐、同一帧两次渲染的逐像素一致性、三画幅 `<Composition>`、
`<Player>` 拖动与单镜头帧范围重渲耗时。结论回写本节。

## R3 HyperFrames 的定位

**决策**：HyperFrames 作为**可选的整幅图形镜头后端**，只在创作者希望「生成后还能在桌面应用里改文案、颜色、
换素材」时启用。它渲染出的不透明 mp4 作为合成规格中 `VideoLayer(type = generated)` 的一个片段接入成片；
战术动画、圈注、箭头等叠加元素一律走 R2 的 Remotion 组件。

**事实更正**：HyperFrames 的核心机制就是逐帧定位一条暂停的 HTML 时间轴，保证每次渲染一致，
并自带 Studio 预览与桌面应用编辑。上一版 R3 判断它「缺少 `seek(t)` 能力」是错误的，
因此「输出是否支持 alpha、能否任意时间点起渲」不再是采用它的门槛——整幅图形镜头不需要透明通道。

**理由**：它的强项是可编辑性：定时元素（`.clip` 带 `data-start`/`data-duration`）写在 HTML 里，
文案、颜色与素材可声明为变量（`data-var-text`、`data-var-src`、`var(--id)`），桌面应用直接改这些标签。
但同一套契约也带来两处与本项目结构冲突的限制：定时元素要写在 HTML 而非脚本运行时生成，
且 `<video>` 不允许 `play`/`pause`/`seek`。我们的镜头列表由 Agent 运行时生成，
整场录像的入点/出点又必须能交互标记，因此它不适合承载整条时间轴；长素材预裁交给 ffmpeg（R6）。

**被否方案**：
- 全部图形镜头用 HyperFrames：动态镜头列表与入点/出点交互无法表达。
- 用 HyperFrames 做透明叠加层：它产出的是视频文件而非可实时合成的透明图层，应由 Remotion 组件承担。
- 完全不用 HyperFrames：可以接受；此时图形镜头全部由 Remotion 组件渲染，代价是没有桌面应用的后续可视化编辑。

**待验证（T0-2，可选）**：生成的 `index.html` + `compositions/` 通过 `npx hyperframes check --json`；
渲染出的 mp4 能作为 `generated` 片段接入合成规格；桌面应用编辑变量后能重新渲染且不影响规格。
任一不满足即降级为「不使用」。另需用 `npx hyperframes usage --json` 确认额度。

## R4 剪辑与导出：Remotion 按帧范围渲染 + ffmpeg 只做素材工具

**决策**：

1. 合成规格被适配为 Remotion 组件树的 `inputProps`；`@remotion/renderer` 按镜头帧范围渲染中间产物
   （`renders/<version>/shots/<shotKey>.mp4`），再以 ffmpeg `concat` 拼接成片。
2. 音频混合、原声压低、字幕渲染、转场、定格与编码封装全部由 R2 列出的 Remotion 能力完成，
   不写 ffmpeg 滤镜图、不写 ASS 烧录。
3. `ffmpeg`/`ffprobe` 仅作素材工具：540p 代理、长素材按入点/出点预裁、concat、成片元数据校验。
   参数以数组传参（`spawn`，不经 shell），并解析 `-progress pipe:1` 输出进度。
4. 三种画幅由 `<Composition>` 的 `width`/`height` 直接决定（16:9 = 1920×1080、9:16 = 1080×1920、
   1:1 = 1080×1080），不再需要 `scale`/`pad` 滤镜链。

**理由**：
1. 帧范围渲染让单镜头修改只需重渲该镜头（SC-006），失败可定位到镜头并从 checkpoint 续算（FR-023、SC-009）。
2. 逐镜头中间产物 + concat 在 100 个镜头以上仍可控，且换画幅不必重渲素材。
3. 编码由 Remotion 内置编码器完成，以 ffprobe 断言结果为准，不再需要 `h264_videotoolbox` 回退逻辑。

**被否方案**：
- 单条巨型 `filter_complex` 一次成片：无法单镜头重算，滤镜链随镜头数增长不可控。
- 自研逐帧捕获与编码封装：见 R2。
- `ffmpeg.wasm` 在浏览器内完成：内存与性能不足以处理长素材与 10 分钟成片。

## R5 合成规格（Composition Spec）

**决策**：保留与渲染后端无关的 JSON 合成规格（见 [contracts/composition-spec.md](./contracts/composition-spec.md)）。
镜头的时长与位置统一用**帧**表示，时间点一律用毫秒表示，避免浮点累积误差。
`packages/render` 收缩为薄适配层：把规格转成 Remotion 的 `inputProps` 并调用 `renderMedia`；
`packages/compositions` 是消费这些 props 的组件树。

**理由**：规格是「预览」与「成片」的唯一真源，也是要被 Agent 产出、持久化、diff 与回退的**数据**；
组件树是它的渲染结果。保留这层数据契约，将来更换渲染后端时不必改动规格、Agent 工具与版本快照。
采用 Remotion 并不要求放弃规格——上一版 R4 以「会失去规格与渲染后端无关的性质」为由否掉 Remotion 是判断失误。

**被否方案**：直接以 ffmpeg 命令或 Remotion 组件树作为持久化中间表示 —— 前者浏览器无法消费、
后者无法被 Agent 产出与版本化。

## R6 素材入库、探针与代理

**决策**：提交时复制文件进项目目录并计算 sha256；用 ffprobe 一次性读取流信息（编解码器、宽高、帧率、时长、音轨），
结果缓存进数据库。同时后台用 ffmpeg 生成 540p 代理（H.264 crf 28）供 `<Player>` 预览与标记入点；
导出前按入点/出点把长素材预裁成短片段交给 `<OffthreadVideo>`。
原始长素材不被切成片段，入点/出点只存毫秒值。

**理由**：FR-037 要求原文件移动或删除不影响项目；FR-017 的校验全部可由 ffprobe 结果判定；
2 小时录像若在浏览器直接播放原文件，标记入点会卡顿，代理是必要手段。
ffprobe/ffmpeg 是成熟开源工具，直接调用即可，无需自研媒体解析器；
如需在浏览器侧读元数据，可改用 `@remotion/media-parser`，但首版不引入第二条路径。

**被否方案**：
- 只存路径：违背 FR-037。
- 入库即切片：切片策略无法预知后续分镜调整，会产生大量无用产物。
- 自研容器/编解码器解析：重复实现 ffprobe。

**校验矩阵**：格式（容器 + 编解码器白名单）、画幅方向（按显示宽高比）、分辨率（按短边判定）、
时长（按入点/出点计算）、是否含音轨（`ffprobe -select_streams a`）。不合格项写入 `validation_issues`，
「知悉风险后仍使用」记入状态而非删除问题记录。

## R7 旁白对齐

**决策**：整段旁白音频上传后，按三级降级依次尝试，任一成功即止，并在界面显示采用的级别：
1. **词级时间戳对齐**：用开源离线识别/强制对齐工具取词级时间戳（whisper.cpp 或 whisperX），
   再与录音稿做序列对齐求镜头边界。
2. **静音切分对齐**：按录音稿段落数与 ffmpeg `silencedetect` 检出的长静音切分音频，映射到镜头边界。
3. **按比例分摊**：按各镜头旁白文本字数比例分摊总时长。
对齐结果写入 `alignment_json`，创作者可整体平移或按镜头微调偏移（FR-034 的超长镜头提示据此判定）。

**理由**：创作者「一次录完整段」的习惯要求自动对齐；识别与静音检测交给开源工具，
我们只写「词级时间戳 ↔ 录音稿 ↔ 镜头边界」这几十行项目特有的序列对齐逻辑；
三级降级保证任何环境下都有可用结果，且每一级都可解释、可手动修正，符合「不臆造能力」（章程 G4）。

**被否方案**：
- 自研语音活动检测或强制对齐算法：重复实现已有开源工具。
- 要求创作者逐镜头分段录音：违背 FR-013 与已确认的澄清结论。
- 只做联网语义级强制对齐：超出本地个人工具的定位。

## R8 字幕与字体

**决策**：字幕由 Remotion 组件渲染进画面（天然硬字幕），`@remotion/captions` 负责断行与时间轴，
样式取项目视觉主题；同一份内容另导出 SRT 供备查（FR-020）。
字体用 `@remotion/fonts` 的 `loadFont` 加载内置或创作者上传的字体，通过 `delayRender`/`continueRender`
等待 `document.fonts.ready`；字形缺字或字体损坏时回退到系统中文黑体并提示（FR-035）。

**理由**：字幕与图形层在同一棵组件树中，预览与成片必然一致，无需维护第二套 ASS 时间轴与 `fontsdir`；
SRT 是跨平台最通用的备查格式。中文字体缺字问题在上传字体场景中高频出现，必须显式处理。

**被否方案**：
- ASS + ffmpeg `subtitles` 滤镜烧录（上一版）：与预览分叉，且要自管字体路径、换行与时间轴。
- 直接用 `drawtext` 逐句绘制：时间轴与换行全部需自管。

## R9 Agent 编排与产出校验

**决策**：`@anthropic-ai/sdk` 直连，使用工具调用（tool use）把每个阶段的产出约束为 Zod 定义的 JSON schema；
一次失败最多修复重试两次（把校验错误回传给模型），仍失败则保留上一版本并展示错误原因。
阶段门禁与「待更新」传播由 `domain` 层的少量判断实现，模型不负责状态。

**理由**：规格把流程门禁写得很硬（FR-031），必须由代码而非提示词保证；结构化输出让「未指定段落必须保持不变」
这类约束可以用字段级 diff 断言（用户故事 1 场景 5）。

**被否方案**：
- 引入通用 agent 框架：单用户、固定五阶段、状态自管，框架带来额外的抽象层与调试难度。
- 引入 XState 等状态机框架：五个线性阶段加确认门禁只需几十行判断，属于过度抽象（章程原则 II）。
- 自研 schema 校验：Zod 已是现成开源方案。

选用具体模型与参数在实现时按可用性确定，不在方案层锁定。

## R10 实时预览的播放策略

**决策**：创作台直接嵌入 `@remotion/player` 的 `<Player>`，加载与成片相同的组件树；
`PlayerRef.seekTo()` 用于镜头跳转、入点/出点标记与旁白对齐微调，`useCurrentFrame()` 驱动全部图形元素。
预览时 `inputProps` 指向 540p 代理与预裁片段，导出时指向原片——同一组件、同一规格，只有输入素材不同。

**理由**：播放头、拖动、暂停态精确重绘、音量控制都由 `<Player>` 提供，
不再需要上一版「多 `<video>` 预载 + 图形 canvas + 音频混音图 + 自研播放头」。

**被否方案**：
- 多 `<video>` 预载 + 自研播放头（上一版 R10）：重复实现 `<Player>`。
- MSE/WebCodecs 自建播放器：收益在超长单文件连续拖动，代价是兼容性与复杂度显著上升。

## R11 数据与版本

**决策**：SQLite（better-sqlite3）单库；实体见 [data-model.md](./data-model.md)。
脚本、分镜、成片版本按序号快照存 JSON，回退即「将旧快照写为新版本」，不原地修改历史。
「待更新」由版本指针推导：分镜记录其依据的脚本版本，素材校验记录其依据的文件指纹，任一对不上即标记。

**理由**：个人本地工具无并发写入压力，SQLite 免运维、备份即复制单文件，能完整支撑 FR-008、FR-029、FR-031。
快照式版本让「版本对比」与「回退」是同一个读操作，避免迁移逻辑。

**被否方案**：事件溯源 —— 表达力更强，但首版无审计需求；JSON 深合并（JSON Patch）—— 对比与回退的正确性难保证。
引入 ORM：现有查询均为简单的按项目/版本读取，SQL 直写更透明。

## R12 测试策略

**决策**：Vitest 覆盖 Zod schema、规格 → Remotion `inputProps` 适配、状态迁移与对齐逻辑；
Fastify `inject` 做接口契约；`packages/render` 用 2 个镜头、每个 1.5 秒的合成素材做黄金样例，
以 `renderStill`/`renderMedia` 出帧，断言 ffprobe 元数据、流数、字幕组件出现，并抽样比对 SSIM ≥ 0.98；
Playwright E2E 用录制的模型响应夹具与预置素材跑通五阶段。

**理由**：视频类项目的最大风险是「看起来对了但时间轴错」。元数据与像素抽样是唯一可靠的自动化证据（章程 G3）。
离线夹具保证测试稳定、可重复（G8）。

**被否方案**：只做 E2E —— 单次运行数分钟，失败定位困难；只做单元测试 —— 无法覆盖渲染与浏览器集成的真实行为。

## 开源组件清单与自研边界

| 需要的能力 | 采用的开源组件 | 我们仍要写的部分 |
|-----------|---------------|-----------------|
| 逐帧确定性时间轴、编码、并发渲染 | `remotion`、`@remotion/renderer`、`@remotion/cli` | 调用参数与帧范围计算 |
| 浏览器预览播放器 | `@remotion/player` | 把 `seekTo` 接到入点/出点标记界面 |
| 3D 战术动画 | `@remotion/three`、Three.js | 战术 `props` 到球场坐标/事件序列的组件 |
| 素材入点/出点、原声、混音 | `<OffthreadVideo>`、`<Audio>`（`volume` 函数） | 音量曲线取旁白对齐区间 |
| 转场与定格 | `@remotion/transitions`、`<Freeze>` | 规格枚举到预设的映射 |
| 字幕渲染与断行 | `@remotion/captions` | 主题样式与 SRT 导出 |
| 字体加载 | `@remotion/fonts` | 缺字回退策略 |
| 媒体探针、代理、预裁、拼接 | ffprobe、ffmpeg | 校验矩阵与子进程封装 |
| 词级时间戳、静音检测 | whisper.cpp / whisperX、ffmpeg `silencedetect` | 时间戳与录音稿的序列对齐 |
| UI 样式与主题 | Emotion | 主题变量与页面 |
| HTTP、校验、存储、测试 | Fastify、Zod、better-sqlite3、Vitest、Playwright Test | 路由、schema、SQL、测试用例 |
| Agent 结构化产出 | `@anthropic-ai/sdk` + Zod 工具 schema | 提示词与工具定义 |

**自研边界**（仅限项目特有领域逻辑）：合成规格与 Zod schema、五阶段门禁与 `stale` 传播、
Agent 提示词与工具定义、素材校验矩阵与版本快照 diff、规格 → Remotion `inputProps` 适配层、
词级时间戳与录音稿的序列对齐、HTTP 接口与界面页面。

**明确不自己实现**：逐帧捕获、播放器、时间轴、转场、音频混合、字幕烧录、编码封装、
媒体解析、语音识别/强制对齐、状态机框架、ORM、agent 框架。

## T0 待验证实验（限时，先于 T1）

| 编号 | 实验 | 通过标准 | 不通过的降级 |
|------|------|---------|-------------|
| T0-1 | Remotion 主链路：`<Player>` 拖动、`renderMedia` 帧范围渲染、`@remotion/three` 帧确定性、三画幅 `<Composition>` | 3 分钟 1080p 约 5400 帧在 10 分钟内；同一帧两次渲染逐像素一致；三画幅无变形；单镜头重渲 ≤ 2 分钟 | 调整 `concurrency`、预览降分辨率；仍不达标时评估 `@remotion/lambda`（本地优先） |
| T0-2 | HyperFrames 可选路径：`check` 通过、mp4 接入 `generated` 片段、桌面应用编辑后重渲 | 三项均通过且额度可用 | 不使用 HyperFrames，图形镜头全部走 R2 |
| T0-3 | 素材与旁白工具链：whisper.cpp / whisperX 词级时间戳、`silencedetect`、ffprobe 探针矩阵 | 60 秒中文旁白对齐误差 ≤ 0.3 秒（SC-007）；矩阵覆盖五种文件 | 降级到静音切分或按比例分摊 |

实验结果直接回写本文对应小节，并在 `plan.md` 的风险表中更新结论。
