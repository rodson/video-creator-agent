# 契约：Agent 工具输出

**功能**: 视频创作 Agent | **日期**: 2026-12-15 | **研究**: [../research.md](../research.md) R9

每个阶段的模型产出都通过**一次工具调用**返回结构化 JSON；服务端以 `packages/contracts` 中的 Zod schema 校验。
校验失败时把错误列表回传模型修复，最多两次；仍失败返回 `AGENT_OUTPUT_INVALID`，上一版本保持不变。
所有文本字段为简体中文（FR-033）。

## 通用规则

- 模型**不负责**阶段状态、版本号与 `stale` 判定，这些由 `domain` 层计算（FR-031）。
- 模型**不得**生成创作者未提供的统计数据；数据卡片只引用 `provided_data` 中的字段（FR-025）。
- 发现更简单的方案或约束冲突时，必须填入 `conflicts`，而非自行取舍（FR-003、章程原则 I）。

## `ask_clarifying_questions`（阶段一）

```json
{
  "questions": [
    {
      "id": "q_platform",
      "topic": "platform",
      "question": "这期视频主要发在哪个平台？",
      "options": ["抖音", "B 站", "小红书", "视频号"],
      "default_answer": "抖音",
      "importance": 1
    }
  ],
  "ready_for_proposal": false
}
```

约束：`questions.length ≤ 5`；按 `importance` 升序；每项必须有 `default_answer`（FR-002）。
`topic ∈ platform / aspect / duration / audience / video_type / tone / core_message / other`。
当所有关键信息已知时 `questions = []` 且 `ready_for_proposal = true`。

## `propose_concept`（阶段一）

```json
{
  "title_candidates": ["……", "……", "……"],
  "hook": "开头 3 秒……",
  "highlights": ["……"],
  "outline": [ { "segment_hint": "开场", "summary": "……", "estimated_ms": 8000 } ],
  "estimated_duration_ms": 90000,
  "tone": "……",
  "conflicts": [
    { "description": "30 秒内讲 5 个战术信息密度过高", "options": ["只讲 2 个核心战术", "延长到 90 秒"] }
  ],
  "simpler_alternative": null
}
```

约束：`title_candidates.length ≥ 3`；每条冲突 `options.length ≥ 2`（FR-003、用户故事 1 场景 3）。

## `write_script` / `rewrite_segments`（阶段二）

```json
{
  "segments": [
    {
      "segment_key": "seg_01",
      "narration": "……",
      "visual_desc": "……",
      "on_screen_text": "……",
      "estimated_ms": 6000
    }
  ]
}
```

- `write_script`：返回全部段落；`segment_key` 由服务端分配后回填。
- `rewrite_segments`：只返回被要求重写的段落；服务端把它们合并到新版本，其他段落逐字复制（FR-007）。
  若模型返回了未被指定的段落，服务端丢弃并记录警告。

## `build_storyboard`（阶段三）

```json
{
  "shots": [
    {
      "segment_key": "seg_01",
      "duration_ms": 3000,
      "visual": "……",
      "source_type": "creator_asset",
      "framing": "中景，球员居中",
      "camera_motion": "缓推",
      "narration": "……",
      "on_screen_text": "……",
      "transition_in": "cut",
      "music_cue": "……",
      "sfx": "",
      "original_audio": "duck",
      "generated_element_brief": null
    }
  ],
  "materials": [
    {
      "description": "库里第三节底线绕掩护接球三分的完整回合",
      "shot_refs": [0, 1],
      "source": "creator",
      "orientation": "landscape",
      "min_short_side_px": 1080,
      "min_duration_ms": 6000,
      "needs_audio": true,
      "capture_tips": "从转播画面截取，保留出手前 3 秒",
      "required": true,
      "copyright_flag": "broadcast"
    }
  ]
}
```

约束：
- 每个输入段落至少一个镜头（FR-010）；`duration_ms` 由服务端换算为帧。
- `shot_refs` 是本次输出 `shots` 的下标，服务端转换为 `shot_key`。
- 不得产生 `kind = narration` 的素材条目（澄清 Q1）。
- `source_type ≠ creator_asset` 时 `generated_element_brief` 必填。

## `generate_tactic` / `fix_tactic`（篮球元素）

输出即 [composition-spec.md](./composition-spec.md) 中战术动画的 `props`。
`fix_tactic` 输入为当前 `props` 与创作者指令，只返回 **JSON Patch（RFC 6902）**；
服务端拒绝修改未在指令中提及的球员与事件的补丁（用户故事 5 场景 2）。

## `build_stat_card`

```json
{ "layout": "comparison", "title": "……", "rows": [ { "label": "三分命中率", "value_ref": "provided_data.fg3_pct" } ] }
```

数值只能以 `value_ref` 引用 `provided_data`，由服务端取值渲染；模型不直接输出数字（FR-025）。

## `interpret_revision`（修订）

```json
{
  "classification": "shot_edit",
  "target_shot_keys": ["sh_05"],
  "changes": [ { "shot_key": "sh_05", "field": "speed", "to": 0.5 }, { "shot_key": "sh_05", "field": "duration_ms", "to": 4000 } ],
  "summary": ["第 5 镜改为 0.5 倍慢动作，时长延长到 4 秒"],
  "affected_upstream": null
}
```

- `classification = script_level` 时 `changes` 必须为空，`affected_upstream` 列出受影响的段落、镜头与素材条目（用户故事 6 场景 4）。
- 服务端拒绝 `target_shot_keys` 之外的字段变更（SC-006）。
- 可修改的字段白名单：`duration_ms`、`speed`、`transition_in`、`on_screen_text`、`original_audio`、`fit_mode`、`crop_rect`、`freeze_annotations`、`music_cue`。
