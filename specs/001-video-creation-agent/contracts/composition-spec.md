# 契约：合成规格（Composition Spec）

**功能**: 视频创作 Agent | **日期**: 2026-12-15 | **研究**: [../research.md](../research.md) R2、R4、R5

合成规格是**渲染器的唯一输入**：浏览器预览（`<Player>`）与成片渲染（`renderMedia`）消费同一份 JSON。
任何效果若不能在本规格中表达，两条渲染路径都不实现。规格由服务端从「已确认分镜 + 素材使用关系 + 旁白对齐 + 主题」推导而来，
不由创作者直接编辑。`packages/render` 的适配层把它转成 Remotion 的 `inputProps`，`packages/compositions` 是消费这些 props 的组件树。

## 顶层结构

```json
{
  "spec_version": 1,
  "project_id": "01J...",
  "storyboard_version": 3,
  "theme_revision": 2,
  "output": { "aspect": "9:16", "width": 1080, "height": 1920, "fps": 30 },
  "theme": {
    "primary_color": "#F25C05",
    "secondary_color": "#1B1F3B",
    "font_family": "思源黑体",
    "font_file": "assets/01J...ttf",
    "fallback_font_family": "PingFang SC"
  },
  "shots": [],
  "narration": null,
  "music": [],
  "subtitles": []
}
```

## 镜头（`shots[]`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `shot_key` | string | 跨版本稳定标识 |
| `start_frame` / `duration_frames` | integer | 在成片中的位置与长度；`start_frame` 由前序镜头累加，不允许空隙或重叠 |
| `fingerprint` | string | 本镜头所有输入（含素材 sha256、入点出点、元素 spec、主题 revision）的哈希；相同则复用中间产物 |
| `video` | VideoLayer \| null | 底层画面 |
| `overlays` | OverlayLayer[] | 自下而上的叠加层 |
| `transition_in` | `{ type, duration_frames }` | `type ∈ none / fade / slide / wipe`，对应 `@remotion/transitions` 的 `<TransitionSeries>` 预设 |
| `original_audio` | `keep` \| `duck` \| `mute` | 素材原声处理 |
| `placeholder` | `{ text }` \| null | 缺素材时显示说明文字（FR-021）；`kind = final` 时出现即视为规格无效 |

### VideoLayer

```json
{
  "type": "asset",
  "asset_id": "01J...",
  "src": "assets/01J....mp4",
  "proxy_src": "proxies/01J....mp4",
  "in_ms": 125000,
  "out_ms": 129500,
  "speed": 1,
  "fit": { "mode": "contain_blur", "crop_rect": null }
}
```

或系统生成的整幅图形：

```json
{ "type": "generated", "element_id": "01J...", "kind": "stat_card", "props": {} }
```

- `out_ms - in_ms` 除以 `speed` 必须大于等于镜头时长；不足时末帧定格补齐并在校验中产生警告。
- `fit.mode`：`contain_blur`（居中完整呈现，背景为模糊放大的同一画面）、`contain_solid`（纯色背景，取主题辅色）、`crop`（按 `crop_rect` 归一化坐标裁切）。

### OverlayLayer

```json
{
  "type": "generated",
  "element_id": "01J...",
  "kind": "tactic_animation",
  "from_frame": 0,
  "to_frame": 150,
  "props": {}
}
```

```json
{
  "type": "freeze_annotation",
  "at_ms": 2000,
  "hold_ms": 1500,
  "items": [
    { "kind": "circle", "x": 0.42, "y": 0.61, "r": 0.06 },
    { "kind": "arrow", "from": [0.42, 0.61], "to": [0.7, 0.3] },
    { "kind": "text", "x": 0.5, "y": 0.1, "text": "注意 4 号的底角站位" }
  ]
}
```

- `freeze_annotation`：在 `at_ms`（相对镜头起点）处定格画面 `hold_ms`，叠加标注后恢复播放；镜头总时长随之增加 `hold_ms`，
  由推导阶段计入 `duration_frames`。实现用 Remotion 的 `<Freeze>`，不自行实现定格逻辑。
- 所有坐标归一化到 0–1，相对于**输出画布**，保证三种画幅下位置一致。

## 旁白、音乐与字幕

```json
"narration": {
  "src": "assets/01J....wav",
  "global_offset_ms": 0,
  "segments": [ { "shot_key": "s1", "start_ms": 0, "end_ms": 4200 } ]
},
"music": [
  { "src": "assets/01J....mp3", "from_frame": 0, "to_frame": 5400, "gain_db": -12, "duck_under_narration_db": -10 }
],
"subtitles": [
  { "shot_key": "s1", "start_ms": 0, "end_ms": 2100, "text": "库里的无球跑动，" }
]
```

- 字幕时间以成片时间轴为准（毫秒）；单条 ≤ 18 个汉字，超出由推导阶段按标点断行（FR-020）。
- 旁白出现区间内，音乐按 `duck_under_narration_db` 自动压低（FR-020）。

## 图形组件契约（`packages/compositions`）

组件树是标准 Remotion 组合，不自定义时间轴或帧捕获接口：

- 每个 `generated` 元素对应一个 React 组件，放在 `<Sequence>` 或 `<TransitionSeries>` 中，
  时间由 `useCurrentFrame()` 与 `useVideoConfig()` 驱动；**不得**依赖墙钟时间、
  `Date.now()`、未设种子的随机数或 `requestAnimationFrame` 累计值。
- 战术动画用 `@remotion/three`；转场用 `@remotion/transitions`；字幕用 `@remotion/captions`；
  字体用 `@remotion/fonts` 的 `loadFont` 配合 `delayRender`/`continueRender`。
- 素材入点/出点由 `<OffthreadVideo>` 的 `startFrom`/`endAt` 表达；原声与音乐压低由 `<Audio>` 的 `volume` 函数表达；
  定格由 `<Freeze>` 表达。

- **确定性**：相同 `inputProps` 与帧号必须输出逐像素相同的画面（黄金样例测试依赖）。
- **透明背景**：叠加层组件背景必须透明；整幅图形镜头使用主题辅色作为背景。
- **字体就绪**：首帧渲染前必须等待 `document.fonts.ready`；字体缺字时回退到 `fallback_font_family`。

## 战术动画 `props`（`kind = tactic_animation`）

```json
{
  "court": "half",
  "players": [
    { "id": "O1", "team": "offense", "label": "1", "start": [0.5, 0.75] },
    { "id": "O5", "team": "offense", "label": "5", "start": [0.5, 0.45] },
    { "id": "D1", "team": "defense", "label": "1", "start": [0.5, 0.68] }
  ],
  "ball": { "holder": "O1" },
  "events": [
    { "t_ms": 0, "type": "move", "player": "O5", "to": [0.55, 0.7], "duration_ms": 800 },
    { "t_ms": 800, "type": "screen", "player": "O5", "target": "D1", "duration_ms": 400 },
    { "t_ms": 1200, "type": "dribble", "player": "O1", "to": [0.8, 0.55], "duration_ms": 900 },
    { "t_ms": 2100, "type": "pass", "from": "O1", "to": "O4", "duration_ms": 400 }
  ]
}
```

- 球场坐标归一化：半场以底线中点为 `(0.5, 1.0)`，中线为 `y = 0`。
- `events` 按 `t_ms` 排序；同一球员的 `move`/`dribble` 区间不得重叠（FR-024）。

## 有效性规则

| 规则 | 失败时 |
|------|--------|
| 镜头 `start_frame` 连续且无重叠 | 推导错误，拒绝渲染 |
| 引用的 `asset_id` 存在且 `validation_state ∈ {passed, accepted_with_risk}` | 预览改为 `placeholder`；最终成片拒绝（FR-021） |
| `in_ms < out_ms ≤ 素材时长` | 拒绝并指出镜头 |
| `kind = final` 时无 `placeholder` | 返回 `MISSING_REQUIRED_MATERIALS` |
| 旁白区间单调递增且不重叠 | 拒绝并提示重新对齐 |
| 数据卡片每个数值有创作者来源 | 返回 `DATA_NOT_PROVIDED`（FR-025） |
