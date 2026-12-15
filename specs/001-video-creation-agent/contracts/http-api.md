# 契约：HTTP 接口

**功能**: 视频创作 Agent | **日期**: 2026-12-15 | **数据模型**: [../data-model.md](../data-model.md)

本地服务默认监听 `127.0.0.1:5174`，仅绑定回环地址（单用户，无鉴权，FR-032）。
所有请求与响应体为 JSON（文件上传除外），由 `packages/contracts` 中的 Zod schema 校验。

## 通用约定

- 字段命名 `snake_case`；时间 ISO 8601；时长与时间点为毫秒整数，镜头长度为帧整数。
- 成功：`200`（读取/更新）、`201`（创建）、`202`（已受理的后台任务，返回 `job_id`）。
- 错误统一结构，`message` 为简体中文（FR-033）：

```json
{ "error": { "code": "STAGE_NOT_CONFIRMED", "message": "请先确认脚本，再生成分镜表", "details": {} } }
```

| 错误码 | HTTP | 含义 | 来源 |
|--------|------|------|------|
| `VALIDATION_FAILED` | 400 | 请求体不符合 schema | — |
| `STAGE_NOT_CONFIRMED` | 409 | 上游阶段未确认 | FR-031 |
| `STALE_BASE_VERSION` | 409 | 基于的版本不是当前版本 | FR-031 |
| `ASSET_IN_USE` | 409 | 素材仍被镜头引用，需确认令牌 | FR-036 |
| `MISSING_REQUIRED_MATERIALS` | 409 | 存在未就绪的必需素材，拒绝导出最终成片 | FR-021 |
| `INSUFFICIENT_DISK_SPACE` | 507 | 磁盘空间不足，未写入任何文件 | 边界情况 |
| `UNSUPPORTED_MEDIA` | 415 | 文件损坏或格式不受支持 | 用户故事 3 场景 4 |
| `DATA_NOT_PROVIDED` | 422 | 数据卡片引用了创作者未提供的数据 | FR-025 |
| `AGENT_OUTPUT_INVALID` | 502 | 模型输出两次修复后仍不合法 | research R9 |

## 项目

| 方法 | 路径 | 说明 | 来源 |
|------|------|------|------|
| GET | `/api/health` | 返回 `{ ok, ffmpeg_version, db_ok }` | — |
| POST | `/api/projects` | 创建项目：`title`、`idea_text`、`reference_notes?` | FR-001 |
| GET | `/api/projects` | 项目列表 | FR-030 |
| GET | `/api/projects/:id` | 项目详情，含 `current_stage` 与各阶段状态 | FR-030、FR-031 |
| PATCH | `/api/projects/:id` | 修改平台、画幅、目标时长、帧率 | FR-022 |
| GET / PUT | `/api/projects/:id/theme` | 读取/修改主题；返回新的 `revision` | FR-027 |
| GET | `/api/theme-presets` | 内置预设与内置字体列表 | FR-027 |

## 阶段一：想法完善

| 方法 | 路径 | 说明 | 来源 |
|------|------|------|------|
| POST | `/api/projects/:id/idea/questions` | 生成本轮问题（≤ 5 个，带默认值），SSE 流式返回 | FR-002 |
| POST | `/api/projects/:id/idea/answers` | 提交答案；可再次触发提问或生成方案 | FR-002 |
| POST | `/api/projects/:id/idea/proposals` | 生成创意方案新版本 | FR-003 |
| PATCH | `/api/projects/:id/idea/proposals/:version` | 逐项修改草稿 | FR-004 |
| POST | `/api/projects/:id/idea/proposals/:version/confirm` | 确认；下游置 `stale` | FR-004、FR-031 |

## 阶段二：脚本

| 方法 | 路径 | 说明 | 来源 |
|------|------|------|------|
| POST | `/api/projects/:id/scripts` | 依据已确认方案生成脚本；未确认返回 `STAGE_NOT_CONFIRMED` | FR-005 |
| POST | `/api/projects/:id/scripts/:version/rewrite` | `{ segment_keys[], instruction }`；仅重写指定段落 | FR-007 |
| PATCH | `/api/projects/:id/scripts/:version/segments/:segment_key` | 手动编辑段落 | FR-007 |
| GET | `/api/projects/:id/scripts/:version/diff?against=` | 版本对比 | FR-008 |
| POST | `/api/projects/:id/scripts/:version/restore` | 以旧版本内容写为新版本 | FR-008 |
| POST | `/api/projects/:id/scripts/:version/confirm` | 确认 | FR-031 |

## 阶段三：分镜表与素材清单

| 方法 | 路径 | 说明 | 来源 |
|------|------|------|------|
| POST | `/api/projects/:id/storyboards` | 依据已确认脚本生成分镜表 | FR-009 |
| PATCH | `/api/projects/:id/storyboards/:version/shots/:shot_key` | 修改镜头字段 | FR-011 |
| POST | `/api/projects/:id/storyboards/:version/shots` | 新增镜头 | FR-011 |
| DELETE | `/api/projects/:id/storyboards/:version/shots/:shot_key` | 删除镜头 | FR-011 |
| PUT | `/api/projects/:id/storyboards/:version/order` | `{ shot_keys[] }` 重排 | FR-011 |
| POST | `/api/projects/:id/storyboards/:version/confirm` | 确认；生成或刷新素材清单 | FR-012 |
| GET | `/api/projects/:id/materials` | 素材需求清单（含状态、版权提示） | FR-012、FR-014、FR-015 |
| GET | `/api/projects/:id/materials/export?format=md` | 导出清单（Markdown，可勾选） | FR-015 |
| GET | `/api/projects/:id/narration-script?format=md` | 按镜头拆分的整段录音稿 | FR-013 |

## 阶段四：素材提交与校验

| 方法 | 路径 | 说明 | 来源 |
|------|------|------|------|
| POST | `/api/projects/:id/assets` | multipart 上传：`file`、`requirement_id?`、`kind`；返回 `202` 与探针任务 | FR-016、FR-037 |
| GET | `/api/projects/:id/assets/:asset_id` | 素材详情、探针结果、校验问题 | FR-017 |
| POST | `/api/projects/:id/assets/:asset_id/accept-risk` | 知悉风险后仍使用 | FR-017 |
| PUT | `/api/projects/:id/assets/:asset_id/file` | 替换文件；有引用时需 `confirm_token` | FR-036 |
| DELETE | `/api/projects/:id/assets/:asset_id` | 删除；有引用时返回 `ASSET_IN_USE` 与引用镜头清单及 `confirm_token` | FR-036 |
| PUT | `/api/projects/:id/shots/:shot_key/usages` | `[{ asset_id, in_ms, out_ms }]` 设置镜头的素材使用 | FR-016 |
| GET | `/api/projects/:id/readiness` | 整体与逐镜头就绪度 | FR-018 |
| GET | `/media/:project_id/:asset_id/proxy` | 代理文件，支持 `Range` 请求 | research R6 |

## 阶段五：剪辑、旁白与成片

| 方法 | 路径 | 说明 | 来源 |
|------|------|------|------|
| GET | `/api/projects/:id/composition` | 当前合成规格（见 [composition-spec.md](./composition-spec.md)） | research R5 |
| POST | `/api/projects/:id/narration` | 上传整段旁白；触发对齐任务 | FR-034 |
| PATCH | `/api/projects/:id/narration/alignment` | `{ global_offset_ms?, shots?: [{shot_key, start_ms, end_ms}] }` 手动微调 | FR-034 |
| POST | `/api/projects/:id/generated-elements` | 生成战术动画、数据卡片、标题或字幕条 | FR-024–FR-026 |
| POST | `/api/projects/:id/generated-elements/:element_id/fix` | `{ instruction }` 只修正被指出的部分 | 用户故事 5 场景 2 |
| POST | `/api/projects/:id/renders` | `{ kind: "preview" \| "final", aspect? }`；返回 `202` | FR-019、FR-021、FR-022 |
| GET | `/api/projects/:id/renders/:version` | 状态、失败镜头、输出路径 | FR-023 |
| POST | `/api/projects/:id/renders/:version/retry` | 从 checkpoint 续算 | FR-023、SC-009 |
| GET | `/api/projects/:id/renders/:version/download?file=video\|srt` | 下载成片或字幕 | FR-020 |

## 修订与版本

| 方法 | 路径 | 说明 | 来源 |
|------|------|------|------|
| POST | `/api/projects/:id/revisions` | `{ target, text }`；返回分类结果与字段级变更或受影响清单 | FR-028 |
| GET | `/api/projects/:id/renders` | 成片版本列表 | FR-029 |
| GET | `/api/projects/:id/renders/:version/diff?against=` | 版本对比：变更镜头与字段 | FR-029 |
| POST | `/api/projects/:id/renders/:version/restore` | 回退：以该版本的分镜快照写为新版本 | FR-029 |

## 事件流（SSE）

`GET /api/projects/:id/events` 推送以下事件，`data` 为 JSON：

| 事件 | 字段 | 用途 |
|------|------|------|
| `agent.delta` | `stage`、`text` | 对话与生成过程逐字输出 |
| `agent.done` | `stage`、`version` | 阶段产出已保存 |
| `job.progress` | `job_id`、`type`、`progress`、`shot_key?` | 任务进度 |
| `job.failed` | `job_id`、`error`、`shot_key?` | 失败原因与所在镜头 |
| `stage.stale` | `stages[]`、`affected[]` | 上游变更导致的待更新 |
