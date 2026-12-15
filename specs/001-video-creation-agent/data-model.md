# 阶段 1：数据模型

**功能**: 视频创作 Agent | **日期**: 2026-12-15 | **规格**: [spec.md](./spec.md) | **研究**: [research.md](./research.md)

本文定义实体、字段、关系、校验规则与状态迁移。每条校验规则标注来源需求编号（章程门禁 G7）。
时间统一约定：时间点与时长用**毫秒整数**（`*_ms`），镜头在成片中的位置与长度用**帧整数**（`*_frames`），不使用浮点秒。
Zod schema 是唯一真源，位于 `packages/contracts`；本文为其中文说明。

## 实体关系总览

```text
Project 1──1 Theme
Project 1──* IdeaProposalVersion        （创意方案版本）
Project 1──* ScriptVersion 1──* ScriptSegment
Project 1──* StoryboardVersion 1──* Shot
Shot *──1 ScriptSegment                （按 segment_key 跨版本追溯）
Shot 1──* ShotAssetUsage *──1 Asset    （同一素材可被多个镜头复用）
Shot 0..1──1 GeneratedElement          （系统生成镜头的图形依据）
Project 1──* MaterialRequirement *──* Shot
MaterialRequirement 1──0..1 Asset      （当前满足该条目的文件）
Project 1──0..1 NarrationTrack         （当前生效的整段旁白）
Project 1──* RenderVersion             （成片版本）
Project 1──* RevisionRequest
Project 1──* Job                       （可恢复的后台任务）
```

## 实体

### Project（视频项目）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id | string（ULID） | 主键 | — |
| title | string | 1–80 字 | FR-001 |
| idea_text | string | 1–2000 字；原始想法 | FR-001 |
| reference_notes | string[] | 每条 ≤ 500 字；链接或备注 | FR-001 |
| platform | enum | `douyin` `bilibili` `xiaohongshu` `wechat_channels` `youtube` `other` | FR-002 |
| aspect | enum | `16:9` `9:16` `1:1` | FR-022 |
| target_duration_ms | integer | 15000–600000 | 假设（15 秒至 10 分钟） |
| fps | integer | 24/25/30/50/60；默认 30 | 假设 |
| current_stage | enum | 见「阶段状态机」 | FR-031 |
| stage_status_json | object | 各阶段 `draft` / `confirmed` / `stale` | FR-031 |
| created_at / updated_at | ISO 8601 | — | FR-030 |

**校验**：`target_duration_ms` 超出范围时拒绝创建并提示拆分为系列（边界情况）。

### Theme（视觉主题）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| project_id | string | 主键 / 外键 | FR-027 |
| preset_id | string | 必须是内置预设之一 | FR-027 |
| primary_color / secondary_color | string | `#RRGGBB`；对白色文字的对比度 ≥ 4.5:1 才允许作为字幕底色 | FR-027 |
| font_family | string | 内置字体名，或已上传字体的 `font_asset_id` | FR-027 |
| font_asset_id | string \| null | 指向 `Asset`（kind = `font`）；上传字体校验失败则不可选 | FR-035 |
| fallback_font_family | string | 系统中文黑体，固定 | FR-035 |
| revision | integer | 每次修改 +1；系统生成元素记录渲染时的 revision 以判定是否需重渲 | 用户故事 5 场景 5 |

### IdeaProposalVersion（创意方案版本）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id | string | 主键 | — |
| project_id | string | 外键 | — |
| version | integer | 项目内自增，从 1 起 | FR-004 |
| questions_json | Question[] | 每轮 ≤ 5 个，按重要性排序；每项含 `default_answer` | FR-002 |
| answers_json | object | 问题 id → 答案 | FR-002 |
| title_candidates | string[] | 长度 ≥ 3 | FR-003 |
| hook / highlights / outline / tone | string / string[] / OutlineItem[] / string | 均非空 | FR-003 |
| estimated_duration_ms | integer | > 0 | FR-003 |
| conflicts_json | Conflict[] | 每条冲突含 ≥ 2 个 `options` | FR-003、用户故事 1 场景 3 |
| status | enum | `draft` `confirmed` | FR-004 |

### ScriptVersion / ScriptSegment（脚本与段落）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| ScriptVersion.id / project_id / version | — | version 自增 | FR-008 |
| ScriptVersion.based_on_proposal_version | integer | 必须指向已确认的创意方案版本 | FR-004、FR-005 |
| ScriptVersion.status | enum | `draft` `confirmed` | FR-031 |
| ScriptSegment.segment_key | string | 跨版本稳定的段落标识；重写段落时保持不变 | FR-007、FR-010 |
| ScriptSegment.order | integer | 版本内唯一，连续 | FR-005 |
| ScriptSegment.narration / visual_desc / on_screen_text | string | 旁白可为空，其余非空 | FR-005 |
| ScriptSegment.estimated_ms | integer | 按旁白字数 ÷ 语速估算（默认 4 字/秒），无旁白时取画面描述估计值 | FR-006 |

**校验**：
- 总估时与 `target_duration_ms` 偏差 > 10% 时生成提示（FR-006）。
- 「只重写第 N 段」：新版本中其他段落的 `narration`、`visual_desc`、`on_screen_text` 必须逐字相同，由服务端在保存时断言（FR-007、用户故事 1 场景 5）。

### StoryboardVersion / Shot（分镜表与镜头）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| StoryboardVersion.based_on_script_version | integer | 指向已确认脚本版本；不等于当前确认版本时，分镜标记 `stale` | FR-031 |
| Shot.id / shot_key | string | `shot_key` 跨版本稳定，用于修订定位与对比 | FR-028 |
| Shot.order / number | integer | 版本内唯一；`number` 为展示镜号 | FR-009 |
| Shot.segment_key | string | 必须存在于所依据的脚本版本 | FR-010 |
| Shot.duration_frames | integer | ≥ 1 | FR-009 |
| Shot.source_type | enum | `creator_asset` `tactic_animation` `stat_card` `title` `annotation` | FR-009 |
| Shot.framing / camera_motion | string | 景别构图建议、运镜或动效 | FR-009 |
| Shot.narration / on_screen_text | string | — | FR-009 |
| Shot.transition_in | enum | `none` `fade` `slide` `wipe`（`@remotion/transitions` 预设）；时长 ≤ 镜头时长的一半 | FR-009 |
| Shot.music_cue / sfx | string | — | FR-009 |
| Shot.original_audio | enum | `keep` `duck` `mute`；默认 `duck` | FR-009、边界情况 |
| Shot.fit_mode | enum | `contain_blur` `contain_solid` `crop`；默认 `contain_blur` | FR-022 |
| Shot.crop_rect | {x,y,w,h} \| null | 仅 `fit_mode = crop` 时必填；归一化 0–1 | FR-022 |
| Shot.speed | number | 0.25–4，默认 1；仅允许由修订写入 | 用户故事 6 |
| Shot.freeze_annotations | Annotation[] | 每项含 `at_ms`、`hold_ms`、`kind`（circle/arrow/text）与几何；由 Remotion `<Freeze>` 实现 | FR-026、用户故事 5 场景 4 |

**校验**：
- 每个已确认脚本段落至少对应一个镜头（FR-010、SC-002）。
- 旁白估时 > 镜头时长时标记冲突，提供「精简文案 / 延长镜头」（边界情况）。
- 手动编辑只能改分镜字段；不存在独立的时间线对象（FR-011）。

### MaterialRequirement（素材需求项）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id / project_id | string | — | — |
| description | string | 非空 | FR-012 |
| shot_keys | string[] | ≥ 1；均存在于当前分镜 | FR-012 |
| source | enum | `creator` `system` | FR-012 |
| orientation | enum | `landscape` `portrait` `square` `any` | FR-012 |
| min_short_side_px | integer | 例如 1080 | FR-012 |
| min_duration_ms | integer | ≥ 0 | FR-012 |
| needs_audio | boolean | — | FR-012 |
| capture_tips | string | 获取或拍摄建议 | FR-012 |
| required | boolean | — | FR-012 |
| copyright_flag | enum | `none` `broadcast` `commercial_music` | FR-014 |
| status | enum | `pending` `submitted` `passed` `accepted_with_risk` `failed` `stale` | FR-015、FR-018 |
| satisfied_by_asset_id | string \| null | — | FR-016 |

**规则**：旁白录音不产生需求项（澄清 Q1、FR-013）；分镜改动后受影响的条目置为 `stale` 并在界面标出（用户故事 2 场景 5）。

### Asset（素材文件）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id | string | 主键 | — |
| kind | enum | `video` `image` `audio` `narration` `font` | FR-016、FR-034、FR-035 |
| stored_path | string | 项目目录内副本路径 | FR-037 |
| original_path | string | 仅作来源信息 | FR-037 |
| sha256 | string | 64 位十六进制 | FR-037 |
| size_bytes | integer | — | — |
| submitted_at | ISO 8601 | — | FR-037 |
| probe_json | object | 容器、编解码器、宽高、显示宽高比、帧率、时长、音轨数 | FR-017 |
| validation_issues | Issue[] | 每项含 `code` 与中文 `message`；例如 `orientation_mismatch` | FR-017 |
| validation_state | enum | `pending` `passed` `failed` `accepted_with_risk` `corrupt` | FR-017、用户故事 3 场景 4 |
| proxy_path | string \| null | 540p 代理，后台生成 | research R6 |

**规则**：
- 删除或替换：若存在 `ShotAssetUsage` 引用，必须先返回引用清单并要求带确认令牌再执行；替换后引用镜头置为 `stale`（FR-036）。
- 入库前检查磁盘可用空间 ≥ 文件大小 × 1.1；不足则拒绝并不写入半个文件（边界情况）。
- 写入采用「写临时文件 → 校验 sha256 → 原子改名」（SC-009）。

### ShotAssetUsage（镜头素材使用关系）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id | string | 主键 | — |
| shot_key | string | 外键（跨分镜版本稳定） | 澄清 Q4 |
| asset_id | string | 外键 | 澄清 Q4 |
| in_ms / out_ms | integer | `0 ≤ in_ms < out_ms ≤ asset 时长` | FR-016、SC-011 |

**规则**：同一 `asset_id` 可出现在多条记录中，各自的入点/出点互不影响（用户故事 3 场景 2）。

### GeneratedElement（系统生成元素）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id / shot_key | string | — | FR-024–FR-026 |
| kind | enum | `tactic_animation` `stat_card` `title` `lower_third` | FR-024–FR-026 |
| source_text | string | 创作者的自然语言描述 | FR-024 |
| spec_json | object | 战术：球员、位置、路线、事件序列；数据卡：字段与数值 | FR-024、FR-025 |
| data_provenance | {field, provided_by_creator: true}[] | 数据卡中每个数值必须能追溯到创作者提供的数据，否则拒绝生成 | FR-025 |
| theme_revision | integer | 生成时的主题 revision | 用户故事 5 场景 5 |
| revision | integer | 局部修正时 +1，只改被指出的部分 | 用户故事 5 场景 2 |

### NarrationTrack（整段旁白）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id / project_id / asset_id | string | asset.kind = `narration` | FR-034 |
| alignment_method | enum | `asr` `silence` `proportional` | research R7 |
| alignment_json | {shot_key, start_ms, end_ms}[] | 区间按镜头顺序单调递增，不重叠 | FR-034 |
| overflow_shots | string[] | 实际旁白时长 > 镜头时长的 `shot_key` | FR-034 |
| global_offset_ms | integer | 创作者整体平移 | research R7 |

### RenderVersion（成片版本）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id / project_id / version | — | version 自增 | FR-029 |
| storyboard_version | integer | 所依据的分镜版本 | FR-029 |
| theme_revision | integer | — | FR-027 |
| kind | enum | `preview` `final` | FR-021 |
| aspect / width / height / fps | — | 1080p 档：16:9 = 1920×1080，9:16 = 1080×1920，1:1 = 1080×1080 | FR-022 |
| status | enum | `queued` `rendering` `succeeded` `failed` `cancelled` | FR-023 |
| failed_shot_key / error_message | string \| null | 失败时必填 | FR-023 |
| output_path / subtitle_srt_path | string \| null | 成功时必填 | FR-020 |
| change_summary | string[] | 相对上一版本的变更 | FR-028 |
| shot_fingerprints | {shot_key, hash}[] | 镜头内容指纹；用于判定「未改动镜头 100% 不变」并复用中间产物 | SC-006 |

**规则**：`kind = final` 时，若存在 `required = true` 且状态非 `passed`/`accepted_with_risk` 的需求项，拒绝创建（FR-021）。

### RevisionRequest（修改意见）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id / project_id | string | — | FR-028 |
| target | {scope: `film`} \| {scope: `shot`, shot_key} | — | FR-028 |
| text | string | 自然语言，1–1000 字 | FR-028 |
| classification | enum | `shot_edit` `script_level` | 用户故事 6 场景 4 |
| applied_changes_json | FieldChange[] | 字段级前后值 | FR-028 |
| result_render_version | integer \| null | — | FR-029 |

**规则**：`script_level` 不直接修改分镜，而是返回受影响的分镜与素材清单，提示回到脚本阶段（用户故事 6 场景 4）。

### Job（后台任务）

| 字段 | 类型 | 约束 | 来源 |
|------|------|------|------|
| id / project_id | string | — | SC-009 |
| type | enum | `probe` `proxy` `align` `render_shot` `concat` `export` | FR-023 |
| state | enum | `queued` `running` `succeeded` `failed` | FR-023 |
| progress | number | 0–1 | FR-023 |
| checkpoint_json | object | 已完成步骤，用于续算 | SC-009 |
| attempts | integer | ≤ 3 | FR-023 |

## 阶段状态机

```text
idea ──确认──▶ script ──确认──▶ storyboard ──确认──▶ materials ──全部必需项就绪──▶ render ──▶ revise
  ▲              ▲                 ▲                    ▲                              │
  └──────────────┴─────────────────┴────────────────────┴──────── 回到上游修改 ◀─────────┘
```

- 进入下一阶段必须当前阶段 `confirmed`（FR-031）。预览不要求素材全部就绪，导出最终成片要求（FR-021）。
- 上游重新确认后，下游各阶段置 `stale`；下游已有内容保留不删，创作者的手动修改不被覆盖（FR-031）。
- `stale` 判定由版本指针推导：
  - 分镜 `based_on_script_version` ≠ 当前确认脚本版本 → 分镜 `stale`；
  - 素材需求项引用的 `shot_key` 在当前分镜中被删除或其规格字段变化 → 该需求项 `stale`；
  - 系统生成元素 `theme_revision` < 当前主题 revision → 需重渲（不影响阶段状态）。

## 素材需求项状态

```text
pending ──提交──▶ submitted ──校验通过──▶ passed
                     │
                     ├──校验不通过──▶ failed ──知悉风险──▶ accepted_with_risk
                     │                  └──替换──▶ submitted
                     └──文件损坏──▶ failed（不影响其他素材）
任一状态 ──所引用镜头变化──▶ stale ──复核──▶ 原状态或 pending
```

## 成片版本状态

```text
queued ──▶ rendering ──▶ succeeded
               │
               ├──▶ failed（记录 failed_shot_key；重试从 checkpoint 续算）
               └──▶ cancelled
```
