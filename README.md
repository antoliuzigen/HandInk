# 墨线画 · 实时双手线稿与音乐控制

> 《墨线画》是一幅实时生成的墨线画。画面是一张暖白的纸，中央安静地聚着一团细线；当你把双手伸到镜头前，线稿便围绕双手展开。双手靠近时，线条向中间聚拢；双手拉开时，节点分开、引线被拉长。拍手、握拳、翻掌时，音乐也会随之变化。停手之后，残影渐淡，画面回到最初安静的线簇。

> *Ink Lines is a real-time ink drawing that comes alive with your hands. A quiet tangle of ink lines rests on warm paper — raise both hands and it unfolds around them: pull apart and the lines stretch, bring them together and it gathers, then slowly fades back to stillness. Gestures shape the music too.*

**本仓库带音乐工程**：除了 TouchDesigner 画面工程（`HandInk.toe`）之外，还附带配套的 Ableton Live 音乐工程（`手势控制 音乐工程12 27/手势控制house 存.als`）。画面里的手势会实时控制音乐——双手远近调声像、握拳 / 食指 Solo、手背调 Delay、竖拇指触发 Beat Repeat、拍手切换场景（详见下方「音乐工程」一节与手势映射表）。

TouchDesigner 实时双手交互作品。1:1 正方形画面，偏白纸面，中央是一团黑灰细线、小节点框和弧线组成的线稿。稳定检测到双手后，线稿被双手的 21 个关节点带动；双手靠近时向中间聚拢，拉开时两侧节点分开、中间引线拉长；手停下后残影淡出，画面回到安静的线簇。

## 文件

```
墨线手部控制/
├── HandInk.toe          ← TouchDesigner 可编辑工程（作品本体）
├── preview_rest.png     ← 静止状态预览
├── preview_apart.png    ← 双手拉开预览（Test Mode 生成）
├── deps/
│   ├── MediaPipe.tox    ← MediaPipe TouchDesigner 插件（178 MB，含模型）※仓库未上传
│   └── hand_tracking.tox← 手部/手势解析组件
├── 手势控制 音乐工程12 27/
│   └── 手势控制house 存.als ← 配套的 Ableton Live 音乐工程
└── README.md
```

**仓库未上传的大文件（请按需自行补齐）：**
- `deps/MediaPipe.tox`（178 MB）：到 MediaPipe TouchDesigner Plugin 官方仓库 https://github.com/torinmb/mediapipe-touchdesigner 下载 `MediaPipe.tox`，放到 `deps/` 下并保持文件名不变。没有它，工程里的 `MediaPipe` / `hand_tracking` 组件会提示找不到外部 tox。
- 音乐工程 `Samples/` 里的 wav 采样（约 48 MB）：没有上传；把原工程里的 `Samples/` 文件夹放回 `手势控制 音乐工程12 27/` 下同名位置即可，否则 Ableton Live 打开工程时会提示缺少采样。

依赖通过 relative external tox 引用（`deps/MediaPipe.tox`、`deps/hand_tracking.tox`）。**不要删除或移动 `deps/`**，否则打开工程时两个组件会找不到源文件。

## 打开与运行

1. TouchDesigner **2025.33230 或更新版本**打开 `HandInk.toe`。
2. 允许 TouchDesigner 使用摄像头。
3. 工程打开后 `MediaPipe` 组件会自动启动本地识别服务；第一次启动需要几秒加载模型。
4. 画布中的 `HandInk` 组件就是作品，点它的 viewer 或看 `null_visual`。
5. 根目录的 **`Preview`** 是专用方形预览元件：选中它看 viewer，或双击打开 540×540 的预览面板；它实时显示 `HandInk/null_visual`。
6. 摄像头预览：`HandInk` 的 `out_tracking`（输出 0），或看 `HandInk/MediaPipe/switch1`。

**输出连接器：**
- `HandInk` 输出 0 = 摄像头识别预览（`out_tracking`）
- `HandInk` 输出 1 = 纯画面（`out_visual`）

> 当前使用 **1080×1080（1:1）**。本机 TouchDesigner 是 Non-Commercial 授权，TOP 分辨率上限 1280×1280，1080 是安全的。Commercial/Pro 授权下可提高到 1280×1280 或更高；改分辨率时同步调整 `render_ink`、`paper`、`grain`、`noise_*`、`feedback_trails`、`comp_*`，并按比例调整 `line_mat` 的 `widthnear/widthfar`（当前 1.7）。

## 根目录结构（TD 网络里的注释框）

根目录有 1 张「HandInk · 工程总览」说明卡 + 6 个带颜色注释框的功能区域；每个模块内部也有中文分区注释（中文为主、保留英文术语）：

```
第一行：HandInk · 工程总览 │ ① 输入 · 手部识别 │ ② 视觉 · HandInk 线稿 │ ③ 输出 · FinalOut
第二行：④ 音乐联动 · 手势 → Ableton Live │ ⑤ 预览 · Preview │ ⑥ 编辑工具 · TDMCP

① 输入　MediaPipe ──► hand_tracking（交给 HandInk 与 GestureMap，均为参数引用，没有实体连线）
② 视觉　HandInk ──► FinalOut（Syphon：TD_Visual / TD_Tracking / TD_Final）；Preview 显示 HandInk/null_visual
④ 音乐　GestureMap ──► AbletonLink ──► tdAbletonPackage ──► Ableton Live（前两级为参数表达式绑定，没有实体连线）
⑥ 工具　tdmcp（不参与画面与声音）
```

| 根目录模块 | 作用 | 备注 |
|---|---|---|
| `HandInk` | 作品本体，输出 `out_visual`（成品）与 `out_tracking`（摄像头预览） | 内部 5 个分区注释 + 1 张参数页说明卡 |
| `MediaPipe` | 第三方手部识别插件，只开 Hands + Gestures（最多 2 手） | external tox：`deps/MediaPipe.tox` |
| `hand_tracking` | 把手部识别结果整理成 `normalized_data` / `gestures` / `helpers` 等 CHOP | external tox：`deps/hand_tracking.tox` |
| `FinalOut` | 取 HandInk 两路输出，发 3 路 Syphon：`TD_Visual`（1080×1080 线稿）、`TD_Tracking`（摄像头预览）、`TD_Final`（1280×720 合成：左预览 + 右线稿） | OBS / Resolume 用 Syphon 接收 |
| `Preview` | 540×540 方形预览面板，显示 `HandInk/null_visual` | 只用于观看 |
| `GestureMap` | 读 `hand_tracking` 的手势/手掌位置，输出 7 路控制通道 | 参数页 Controls / Back / Thumbs Up |
| `AbletonLink` | TDAbleton 轨道 / 参数组件，用参数表达式绑定 GestureMap 输出 | 四轨 Pan / Solo + Delay / Beat Repeat |
| `tdAbletonPackage` | 第三方 TDAbleton 包，经 OSC 与 Ableton Live 通信 | 需在 Live 里启用 TDAbleton Remote Script |
| `tdmcp` | AI 编辑桥接组件（webserver 端口 13316） | 不参与画面与声音，只播放或分享时可删除 |

**手势 → 音乐映射（GestureMap → AbletonLink）：**

| 手势 / 输入 | GestureMap 输出 | Ableton 目标 |
|---|---|---|
| 双手离镜头远近差 | `out_pan['pan']` | `track_main.Panning` |
| h1 握拳（Closed_Fist） | `out_solo['solo']` | `track_serum.Solo` |
| h2 握拳（Closed_Fist） | `out_solo_left['solo_left']` | `track_bells.Solo` |
| h2 食指上指（Pointing_Up） | `out_solo_point['solo_point']` | `track_group1.Solo` |
| 双手同时手背朝镜头 | `out_delay_wet['delay_wet']`（0–100） | `param_delay_wet` → Delay Dry/Wet |
| h2 竖大拇指 | `out_repeat['repeat_btn']` | `param_beat_repeat` + `param_beat_repeat_on` → Beat Repeat |
| 单手拍手（一次） | `out_double_clap`（脉冲 ~0.15 s）+ `clap_count` | 直接调用 `abletonSong1.FireScene` 切到 `main2` 场景 |

## 音乐工程（手势 → Ableton Live）

`手势控制 音乐工程12 27/手势控制house 存.als` 是配套的 Ableton Live 音乐工程（House 风格），和 TouchDesigner 里的 `GestureMap` → `AbletonLink` → `tdAbletonPackage` 联动：手在镜头前做动作，Live 里的声像、Solo、Delay、Beat Repeat 和场景切换随之变化（映射见上表）。

使用步骤：
1. 用 Ableton Live（12 或更新版本）打开 `手势控制 音乐工程12 27/手势控制house 存.als`。
2. 启用 TDAbleton：TouchDesigner 自带 TDAbleton；在 `tdAbletonPackage/tdAbleton` 的 TDAbleton 参数页检查安装与连接（Install / Connect），并在 Live 的 Settings → Link / Tempo / MIDI 里把控制表面设为 TDAbleton。
3. 先开 Live、再开 TouchDesigner，`AbletonLink` 里的轨道 / 参数组件会通过 `tdAbletonPackage` 连上 Live，手势会实时作用到 Live 的声像、Solo 和效果器上。
4. 拍手一次：直接切到 Live 里名为 `main2` 的场景。

> 音乐工程里的 `Backup/` 是 Ableton 自动备份，可忽略。

## 参数页（HandInk → Controls）

| 参数 | 作用 |
|---|---|
| **Trail Length (s)** | 残影时长，默认 0.5 s。0 = 无残影 |
| **Connection Density** | 双手之间引线数量与额外交叉连接，0–1 |
| **Ink Density** | 墨色浓度、柔化底层强度和节点框数量 |
| **Zoom** | 整体缩放，0.5–2.0，默认 1.2 |
| **Smoothing** | 关节点平滑，0–1 |
| **Hold Time (s)** | 短暂丢失一只手时保持最后位置的时间，默认 0.25 s |

**Paper 页（静态纸面）：**

| 参数 | 作用 |
|---|---|
| **Paper Grain** | 细颗粒 + 低频纸浆不匀强度，0 = 干净纸面，默认 0.5 |
| **Paper Light** | 纸张柔光/明暗不匀强度，默认 0.5 |

当前是 B 版静态纸感：暖白纸底 + 细颗粒 + 低频纸浆不匀 + 柔和明暗。背景**不接双手、不做时间动画**；把两个参数设为 0 即可回到原来的干净纸面。

**Debug 页：**
- **Test Mode**：打开后不读摄像头，使用 `Test Time` 的合成双手动画。
- **Test Time (s)**：0–15 秒的测试时间线，可手动拖动查看各个阶段。
- 残影缓冲在工程打开时为空；要手动清空，pulse `HandInk/feedback_trails` 的 **Reset Pulse**。

## 交互逻辑

- 每只手取 MediaPipe 的 21 个关节点（x/y），经过指数平滑。
- 两只手都稳定存在约 **0.35 s** 后，`activation` 从静止线簇过渡到真实手部；短丢失保持最后位置，超过 Hold Time 后慢慢释放回静止。
- 静止形态是**抽象花结/线簇**，不是手形；检测到双手后，10 个花瓣逐步展开成两只手的 21 个关节点。
- 线稿包含：手部骨骼线、掌弓弧线、拇指-食指弧线、跨手引线、小方框节点、中心定位小框。
- 残影使用 **Feedback TOP** 做屏幕空间 0.5 s 缓冲：当前墨线叠在上一帧残影上，`level_fade` 做指数衰减；手停下后旧轨迹自然变浅。
- 参数 `Trail Length` 控制反馈衰减时间；`Connection Density` 控制引线数量；`Ink Density` 控制墨色/柔化层。

## 测试记录

已实际测试：

1. **静止**：双手离开画面，中央抽象花结线簇静止，反馈清空后无残影。
2. **双手识别**：两只手进入画面，`presence1/presence2 ≈ 0.95/0.97`，`activation → 1`，线稿切换到双手关节。
3. **拉开**：双手向两侧移动，节点分开，中间引线拉长，形成大跨度结构。
4. **聚拢**：双手靠近，节点向中间收拢，引线变短。
5. **停手**：双手放下，`activation → 0`，残影淡出，回到中央静止线簇。

## 技术备注

- 识别组件在工程根目录：`/project1/MediaPipe`、`/project1/hand_tracking`；`HandInk` 通过 `/project1/hand_tracking/normalized_data` 和 `select_hands` 取数据。它们必须留在根目录，因为 MediaPipe 插件内部使用相对路径。
- 根目录的 `tdmcp` 是编辑时使用的 TDMCP 组件，不参与画面；不需要可删除。
- 残影目前是屏幕空间反馈，不是逐关节历史缓存；视觉上等价，且更稳定。如果要逐关节历史，可在 `HandInk/hand_state` 后增加多采样 CHOP 和额外的 ghost 几何层。
- `MediaPipe` 和 `hand_tracking` 的 `Save Backup` 已关闭，所以 `.toe` 只有 418 KB；模型仍在 `deps/` 里。

## 依赖与致谢

- **MediaPipe TouchDesigner Plugin** — Torin Blankensmith & Dom Scott，MIT License  
  https://github.com/torinmb/mediapipe-touchdesigner
- `hand_tracking.tox` 来自同一插件发布包。
- TouchDesigner © Derivative。

如果要在另一台机器打开：复制整个文件夹（保持 `HandInk.toe`、`deps/` 与音乐工程文件夹的相对位置），补齐上面「仓库未上传的大文件」，并安装同版本或更新的 TouchDesigner。摄像头设备名可能需要在 `MediaPipe` 组件的 `Webcam` 参数里重新选择。
