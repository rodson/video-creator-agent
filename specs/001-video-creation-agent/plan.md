# 实现方案：视频创作 Agent

**功能分支**: `001-video-creation-agent` | **日期**: 2026-12-15 | **规格**: [spec.md](./spec.md)

**输入**: 规格说明 `/specs/001-video-creation-agent/spec.md`

## 概要

构建一个本地运行的个人视频创作台：创作者用自然语言描述想法，Agent 逐阶段产出创意方案、脚本、分镜表与素材清单，
创作者按清单提交素材后，系统按分镜表自动剪辑成片，并支持按镜头提出修订意见与版本回退。

技术路线为「**结构化合成规格 + Remotion 统一渲染**」：优先复用开源组件，不重复实现渲染引擎、播放器、
时间轴、转场、混音与字幕：

- **唯一真源**：服务端把已确认分镜、素材入点/出点、旁白对齐与主题合成为一份合成规格（JSON）。
- **预览与成片**：同一棵 Remotion 组件树，`@remotion/player` 的 `<Player>` 在浏览器里交互，
  `@remotion/renderer` 的 `renderMedia` 按帧范围导出成片；`@remotion/three` 画战术动画，
  `@remotion/transitions`、`@remotion/captions`、`@remotion/fonts` 承担转场、字幕与字体。
- **素材工具**：ffmpeg/ffprobe 只做代理生成、长素材预裁、拼接与元数据校验；
  whisper.cpp / whisperX 提供词级时间戳用于旁白对齐。
- **可选路径**：HyperFrames 仅在创作者希望"生成后还能在桌面应用里改文案与素材"时，用于整幅图形镜头。

Agent 侧用 Anthropic SDK 直连、以 Zod 工具 schema 约束输出，不引入 agent 框架；状态机与产出持久化在 SQLite 与项目文件目录中。

## 技术上下文

**语言/版本**：TypeScript 5.x；Node.js 22 LTS 及以上；系统安装 ffmpeg / ffprobe 7.0 及以上

**主要依赖**：Remotion（`remotion`、`@remotion/cli`、`@remotion/renderer`、`@remotion/player`、
`@remotion/three`、`@remotion/transitions`、`@remotion/captions`、`@remotion/fonts`）、Three.js、
React 19 + Vite、Emotion（`@emotion/react`、`@emotion/styled`）、
Fastify 5（`@fastify/multipart`、`@fastify/static`）、better-sqlite3、Zod、`@anthropic-ai/sdk`、
whisper.cpp 或 whisperX（旁白对齐）、Vitest、Playwright Test。
可选：`npx hyperframes`（整幅图形镜头）。具体版本在脚手架生成时于 lockfile 锁定，方案不预设未验证的次版本号。

**存储**：SQLite 单库 `data/app.db` + 项目目录内文件副本（`data/projects/<id>/assets`、`renders`）

**测试**：Vitest（单元与契约）、Fastify `inject`（HTTP 契约）、
`renderStill`/`renderMedia` 黄金样例 + ffprobe 断言 + 抽样 SSIM、
Playwright Test（E2E，模型与渲染用录制夹具，不访问网络）

**目标平台**：本地 macOS / Linux 桌面浏览器 + 本机 Node 服务（单用户，无账号体系）

**项目类型**：Web 应用（前端 SPA + 本地后端服务 + 独立渲染适配包）

**性能目标**：3 分钟 1080p 成片在 10 分钟内可预览，并在其后 10 分钟内完成导出（SC-004）；
单镜头修改 2 分钟内可预览（SC-006）；素材全部就绪后 2 分钟内产出分镜表与清单（SC-002）

**约束**：单用户本地运行；成片 15 秒至 10 分钟；默认 1080p；界面与生成内容为简体中文（章程原则 V）；
不实现自动发布、自动定位片段、可视化时间线编辑器、多用户与合成配音；
优先复用开源组件，不重复实现框架已提供的能力

**规模/范围**：单机单用户；单项目典型 1–3 分钟成片、20–60 个镜头；单个素材文件可达 2 小时整场录像

**待澄清项**：无。技术未知项（Remotion 帧渲染吞吐与帧确定性、HyperFrames 可编辑路径、旁白对齐精度）
见研究 T0 限时实验，不阻塞方案定稿。

## 章程检查

*门禁：阶段 0 研究前必须通过；阶段 1 设计后复核。*

| 门禁 | 检查内容 | 结果 |
|------|---------|------|
| G1 中文文档（不可协商） | 本目录全部产物使用简体中文；代码标识符、命令、API 名保留原文 | 通过 |
| G2 简洁优先 | 不重复实现开源组件：渲染引擎、播放器、时间轴、转场、混音、字幕、媒体解析、强制对齐均使用现成方案；未引入 agent 框架、状态机框架、ORM、Redis、PostgreSQL、微服务 | 通过（清单见「开源组件清单与自研边界」） |
| G3 目标驱动执行 | 每个阶段任务含「步骤 → 验证命令」；[quickstart.md](./quickstart.md) 覆盖 SC-001 至 SC-012 | 通过 |
| G4 不臆造外部能力 | 未经本机验证的能力先做限时实验再定方案：Remotion 吞吐与帧确定性、HyperFrames 可编辑路径、旁白对齐精度 | 通过（见 R2 与 T0） |
| G5 范围克制 | 不实现规格外功能：自动发布、自动定位片段、时间线编辑器、多用户、合成配音 | 通过 |
| G6 变更可追溯 | 本次修订只改本功能的设计文档，不改模板或无关文件 | 通过 |

设计后复核新增两项：

| 门禁 | 检查内容 | 结果 |
|------|---------|------|
| G7 需求可追溯 | [data-model.md](./data-model.md) 的每条校验规则标注来源需求编号；无无来源字段 | 通过 |
| G8 测试可离线执行 | 全部测试用录制夹具，不访问模型网络与外部服务 | 通过 |

**结论**：无违规项需要论证；复杂性追踪仅登记被主动选择的结构与外部工具。
用户反馈「尽量不要自己重复实现」已落实为 R2 的渲染引擎替换与「开源组件清单与自研边界」一节。

## 项目结构

### 文档（本功能）

```text
specs/001-video-creation-agent/
├── plan.md              # 本文件
├── research.md          # 阶段 0：技术决策与取舍
├── data-model.md        # 阶段 1：实体、约束、状态迁移
├── quickstart.md        # 阶段 1：可运行验证指南
├── contracts/
│   ├── http-api.md      # 前后端接口契约
│   ├── composition-spec.md  # 合成规格契约（渲染器输入）
│   └── agent-tools.md   # Agent 工具输出契约（各阶段结构化产出）
├── checklists/
│   └── requirements.md  # 规格质量清单
└── tasks.md             # 阶段 2 产物（由 /speckit-tasks 生成）
```

### 源代码（仓库根目录）

```text
apps/
├── web/                     # 创作台 SPA（React + Vite + Emotion）
│   ├── src/
│   │   ├── app/             # 路由、布局、全局错误边界
│   │   ├── features/        # 按阶段划分：idea / script / storyboard / materials / render / revisions
│   │   ├── preview/         # <Player> 封装：播放头、镜头跳转、入点/出点标记
│   │   ├── api/             # 类型化客户端 + SSE 订阅
│   │   └── theme/           # Emotion 主题与设计变量
│   └── tests/               # E2E（Playwright Test）
├── server/                  # 本地后端（Fastify）
│   ├── src/
│   │   ├── api/             # 路由与请求/响应校验
│   │   ├── agent/           # 阶段编排、提示词、工具 schema、修复重试
│   │   ├── domain/          # 阶段门禁、待更新传播、版本与回退
│   │   ├── storage/         # SQLite 仓储、文件副本与代理存储
│   │   ├── jobs/            # DB 驱动的任务执行器
│   │   └── media/           # ffprobe 探针、代理生成、预裁、素材校验
│   └── tests/
├── packages/
│   ├── contracts/           # Zod schema：实体、API、合成规格、Agent 工具（单一真源）
│   ├── compositions/        # Remotion 组件树：<Sequence>/<TransitionSeries>/@remotion/three/字幕组件
│   └── render/              # 薄适配层：规格 → inputProps、bundle/renderMedia、SRT 导出、ffmpeg concat
│       └── tests/           # 黄金样例渲染测试
└── data/                    # 运行时数据（git 忽略）
```

**结构调整说明**：采用 pnpm workspaces 的单一仓库、五个单元。`contracts` 同时被 Agent、接口、数据库与渲染器引用，
避免三处 schema 各自漂移；`compositions` 必须能同时运行在 `<Player>` 与 `renderMedia` 中，因此独立成包；
`render` 需脱离 Web 单独做黄金样例测试，因此独立成包，但职责已收缩为薄适配层。

## 复杂性追踪

| 新增复杂度 | 为何需要 | 被否的更简方案及原因 |
|-----------|---------|-------------------|
| pnpm 单仓库 5 个单元 | 合成规格与实体 schema 需在 Agent、接口、渲染器之间共享 | 单应用全并：三处 schema 漂移且渲染无法脱离浏览器环境测试 |
| Remotion 渲染引擎 | 逐帧确定性时间轴、并发渲染、帧范围重渲、媒体抽帧、混音、编码均由框架提供 | 自研 Playwright 逐帧捕获 + ffmpeg 滤镜图：重复实现开源框架，违背章程原则 II |
| 逐镜头帧范围中间产物 | 单镜头修改只重渲该镜头，失败可定位到镜头并从中断处续算 | 单条巨型 filter_complex：滤镜链随镜头数增长不可控，且无法单镜头重算 |
| ffmpeg/ffprobe 素材工具 | 540p 代理、长素材预裁、concat、成片元数据校验 | 自研媒体解析器：重复实现 ffprobe |
| whisper.cpp / whisperX | 整段旁白的词级时间戳用于按镜头对齐 | 自研语音活动检测或强制对齐：重复实现开源工具 |
| DB 驱动、可恢复的任务执行器 | SC-009 要求中断后零丢失，需重启续算 | 纯内存队列：重启即丢，违背 SC-009 |
| SSE 进度与对话流 | 对话需逐字流式输出，任务进度复用同一通道 | 轮询：对话仍需流式，等于新增两种机制 |
| HyperFrames 可选路径 | 让创作者在桌面应用里继续编辑整幅图形镜头的文案与素材 | 自研可视化编辑器：超出首版范围且重复造轮子 |

## 阶段划分与验证

| 阶段 | 范围 | 验证方式 |
|------|------|---------|
| T0 可行性实验 | Remotion 主链路吞吐与帧确定性、HyperFrames 可编辑路径、旁白对齐精度、ffprobe 探针矩阵 | 三个限时实验产出一页结论写入 research.md，并给出取舍 |
| T1 骨架与契约 | 单仓库、Zod 契约、SQLite 迁移、健康检查、错误包装 | `pnpm test` 通过；`GET /api/health` 返回 200；契约快照测试 |
| T2 Agent 四阶段产出 | 想法完善、脚本、分镜、素材清单，含工具校验与修复重试 | 夹具回放生成合法 JSON；缺字段/超限用例被拒绝并重试 |
| T3 素材入库与校验 | 副本、探针、代理、预裁、校验矩阵、复用、删除保护、磁盘空间 | 不合格文件矩阵逐项断言；复用与删除保护用例 |
| T4 渲染管线 | 规格 → `inputProps` 适配、帧范围渲染、concat、字幕组件、三画幅导出 | 2 镜头合成素材的 `renderStill` 断言 + ffprobe（时长、分辨率、流数）+ 抽样 SSIM ≥ 0.98 |
| T5 实时预览与修订 | `<Player>` 接入、旁白对齐与降级、自然语言修订、版本回退 | Playwright E2E；修订只改动目标镜头；回退后逐字段比对一致 |
| T6 打磨 | 进度、失败重试、字体降级、故障注入 | 中断后续算用例；损坏字体与磁盘不足用例 |

## 风险与未决假设

| 风险 | 影响 | 应对 |
|------|------|------|
| Remotion 帧渲染吞吐可能不足（3 分钟成片约 5400 帧） | 首次预览可能超过 10 分钟 | T0-1 实测；调整 `concurrency`、预览用 540p 代理、按镜头帧范围并行；仍不达标才评估分布式渲染 |
| Remotion 许可与 HyperFrames 套餐额度 | 个人使用免费范围若变化，会影响后续商业化 | 本项目为个人工具（FR-032）；如改为多用户服务，须重新评估许可与额度 |
| HyperFrames 可编辑路径尚未验证 | 若 `check` 或片段接入失败，该路径不可用 | T0-2 限时实验；不通过则图形镜头全部走 Remotion 组件，规格不受影响 |
| 中文字体缺字或上传字体损坏 | 字幕与图形层可能乱码 | `@remotion/fonts` 加载 + `delayRender` 等待字形；缺字回退系统中文黑体并提示（FR-035） |
| 模型输出不合法 | 阶段产出不可用 | Zod 校验 + 最多两次修复重试；失败时保留上一版本并要求重试 |
| 100 个以上镜头的拼接 | 中间产物与转场衔接变复杂 | 逐镜头帧范围渲染 + concat；转场交由 `@remotion/transitions` 的 `<TransitionSeries>` |
| 2 小时长素材的探针与代理耗时 | 提交阶段卡顿 | 后台任务 + 进度；探针完成即允许标记入点，代理与预裁异步生成 |
