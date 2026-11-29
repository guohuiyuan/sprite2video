<div align="center">
  <img src="docs/assets/sprite2video-logo.png" alt="sprite2video logo" width="540" />

  <h1>sprite2video</h1>

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL_v3-blue.svg" alt="License: AGPL v3" /></a>
    <img src="https://img.shields.io/badge/Remotion-4.x-0b84f3" alt="Remotion" />
    <img src="https://img.shields.io/badge/Agent_Skills-3_included-16a34a" alt="Agent Skills" />
  </p>
</div>

> **一篇文章 / 一个 GitHub 仓库 → 带角色贴图库、连续代码动效、动作绑定音效、AI 配音与 B 站投稿三件套的 Remotion 成片工作台 & Agent Skills。**

纯代码动画看十秒就容易像流水线 PPT。`sprite2video` 把 **角色贴图库生产（锁 DNA/Seed + 全链路 Trace 与一致性留档）+ QQ 秀式台词情绪路由 + OneTake 连续运镜/光标点击动效 + 帧级防撞车音效 + B 站封面/标题/简介自动交付** 整合成了一套可直接给 AI Agent 调用的开源工作台与 Skills。

---

## 视觉与贴图效果预览

### 1. 萌版角色贴图库一致性验收（参考图 vs 12 表情）
| Evil_Neuro_CN（方格纸白边贴纸验收） | 蓝色大肥鱼（深底白蕾丝防透底验收） |
| :---: | :---: |
| ![Evil Neuro Chibi Consistency Sheet](docs/assets/evil-neuro-consistency.png) | ![Dafeiyu Chibi Consistency Sheet](docs/assets/dafeiyu-consistency.png) |

### 2. 双标杆版式（16:9 卡普迪姆风 & 9:16 大肥鱼风）+ 自动 B 站封面
| 16:9 卡普迪姆风 + 角色反应 | 16:9 OneTake 光标点击 + 动作 SFX | 9:16 大肥鱼风竖屏科普 | 自动生成双主题 B 站封面 |
| :---: | :---: | :---: | :---: |
| ![Capdim Frame](docs/assets/demo-frame-capdim.jpg) | ![Cursor Click Frame](docs/assets/demo-frame-cursor.png) | ![Dafeiyu 9:16 Frame](docs/assets/demo-frame-dafeiyu-9x16.jpg) | ![Dafeiyu Bilibili Cover](docs/assets/demo-cover-dafeiyu-16x9.png) |

---

## 核心特性

1. **两大标杆视频版式**
   - **卡普迪姆风（`capdim`，16:9 横屏 `1920×1080`）**：复古米色双层方格纸底纹 + 底部全宽章节高亮导航条（带动态角标）+ 白边模切贴纸角色立绘 + 黑底单行清晰字幕，适合深度解读、技术吐槽、文章拆解。
   - **大肥鱼风（`dafeiyu`，9:16 竖屏 `1080×1920`）**：顶部多段进度条 + `NO.xx` 胶囊 + 变色动态背景 + 信息图组件 + 底部中英双语描边字幕 + 常驻 Q 版贴图，适合 60~90 秒快节奏开源安利与干货清单。
2. **OneTake 风格连续动效 + 动作绑定 SFX**
   - 内置 `src/lib/onetakeMotion.ts` 与 `src/components/OneTakePrimitives.tsx`：`CameraRig` 连续追踪运镜、`DieCutCard` 白边模切卡片、`AnimatedCursor` + `pressPulse` 真实点击反馈。
   - 内置 10 个纯数学合成的免版权短音效（`mallet` / `click` / `pop` / `tick` / `ding` / `stamp` / `thud` / `whoosh` / `sparkle` / `chime`），通过 `SfxTrack` 自动防撞车与连播降音。
3. **高一致性角色贴图库 + 全链路留档（`video-sprite-pack`）**
   - 支持 `2×2 表情网格`（一次出 4 张，一致性极高）与 `锁 DNA + 锁 Seed 单张 1024px 高清` 双模式。
   - 自动切片、防误抠外围泛洪去白边、画布底部锚点对齐，**强制完整留存** `reference/`（参考图 + `dna_spec.json`）、`raw/`（原图与 `archive/`）、`trace/generation_trace.jsonl` 与 `consistency/consistency_sheet.png`。
4. **全平台投稿三件套随片交付（B 站 + 抖音/小红书）**
   - 内置 `BilibiliCover` 组件一键渲染 `16:9`（1920×1080 B 站主封面）、`4:3`（1440×1080 B 站动态）与 `3:4`（1080×1440 抖音/小红书竖版）三规格封面 PNG。
   - Skill 规范内置反串圆回吸睛标题法、含「看完能直接带走什么」与精确空降时间轴的 B 站简介模板。

---

## 内置 Agent Skills（`.agents/skills/`）

支持主流 Agent Skill 生态直接安装或作为工作区加载：

```bash
npx skills add guohuiyuan/sprite2video
```

| Skill | 路径 | 职责 |
|---|---|---|
| **`sprite2video`** | `.agents/skills/sprite2video/` | 文章 / GitHub Repo → 分镜拆解 → 情绪路由 → 配音/SFX/BGM → Remotion 渲染 → 全平台标题/三规格封面/简介 |
| **`video-sprite-pack`** | `.agents/skills/video-sprite-pack/` | 角色 DNA 反推 → 2×2 网格/锁 Seed 批量出图 → 自动切片抠图对齐 → Trace & 一致性验收拼图 → `manifest.json` 路由器 |
| **`latent-media`** | `.agents/skills/latent-media/` | 零依赖调用 `latent.moe` 文生图与 `audio.latent.moe` 多音色语音合成（来自 [guohuiyuan/latent-media](https://github.com/guohuiyuan/latent-media)） |

---

## 目录结构

```text
sprite2video/
├── AGENTS.md                           # AI Agent 协作规则与硬性约定
├── .agents/skills/
│   ├── sprite2video/                   # 贴图驱动代码动画视频导演 Skill
│   ├── video-sprite-pack/              # 角色贴图库生产与台词情绪路由 Skill
│   └── latent-media/                   # 云端文生图 + 语音合成 Skill
├── public/
│   ├── characters/
│   │   ├── demo-chibi/                 # 开箱示例 Q 版贴图库
│   │   ├── evil-neuro-chibi/           # 萌版 Evil_Neuro_CN 12 表情贴图库（含 reference/raw/trace/consistency）
│   │   └── dafeiyu-chibi/              # 萌版蓝色大肥鱼 12 表情贴图库（含 reference/raw/trace/consistency）
│   └── sfx/                            # 10 个免版权数学合成 WAV 短音效
├── out/                                # 渲染产物（按视频分目录归档）
│   └── <CompId>/                       # <CompId>.mp4 + cover-16x9/4x3/3x4.png + publish.md + qa/
└── src/
    ├── Root.tsx                        # 注册双版式视频组合与 B 站双规格封面 <Still>
    ├── lib/onetakeMotion.ts            # OneTake 风格连续动效数学库
    ├── components/                     # CharacterSprite / OneTakePrimitives / SfxTrack / BilibiliCover / DynamicBackground / TopProgressBar / MotionWidgets
    ├── demos/                          # VerticalDafeiyuDemo & HorizontalCapdimDemo 开箱示例
    └── videos/                         # 双版式完整代码案例（WellSpokenEvilNeuro 16:9 & WeReadDafeiyu 9:16）
```

---

## 快速开始

### 1. 环境准备
- Node.js 18+（Remotion 渲染）
- Python 3.9+（`pip install pillow opencv-python numpy`，仅生成新贴图库或重生成 SFX 时需要）
- `ffmpeg` / `ffprobe` 在系统 `PATH` 中

### 2. 配置密钥（仅调用云端生图/配音时需要）
复制 `keys.env.example` 为 `keys.env`（已加入 `.gitignore`，绝不会被提交）：
```bash
cp keys.env.example keys.env
```
填入 `LATENT_IMAGE_KEY=lat_sk_...` 与 `LATENT_AUDIO_KEY=lat_tk_...`。

### 3. 安装依赖并预览/渲染
```bash
npm install
npm run studio           # 启动 Remotion Studio 实时预览
npm run render:capdim    # 渲染 16:9 卡普迪姆风示例
npm run render:dafeiyu   # 渲染 9:16 大肥鱼风示例
npm run still:cover16x9  # 渲染 B 站 16:9 封面 PNG
npm run still:cover4x3   # 渲染 B 站 4:3 封面 PNG
```

*(Windows PowerShell 若遇策略拦截，请使用 `npm.cmd` / `npx.cmd`。)*

> **关于示例音频（`public/audio/`）**：出于第三方音乐版权与体积控制，`public/audio/` 默认在 `.gitignore` 中排除。内置的两个完整案例（`WellSpokenEvilNeuro`、`WeReadDafeiyu`）已通过 `OptionalAudio` 做可选音频降级——**全新 clone 后直接渲染完整案例也能正常出片（保留全部画面动效与内置 `public/sfx/` 音效，缺失的配音与 BGM 自动静音跳过）**；自行用 `latent.py tts` 生成配音并放入对应路径后会自动生效。

---

## 常用脚本命令

### 生成并验收一套新角色贴图库（含 Reference / Trace / 一致性拼图）
```bash
# 1) 先生成第 1 组 2x2 样图验收画风与一致性
python .agents/skills/video-sprite-pack/scripts/generate_pack.py \
  --name my-char --mode grid_2x2 --groups grid_core \
  --ref-image path/to/reference.jpg \
  --dna "chibi, 1girl, bold clean black lineart, anime cel shading, ..." \
  --seed 20261126

# 2) 切片 + 防误抠去白边 + 底部锚点对齐 + 生成 contact-sheet & consistency_sheet & manifest.json
python .agents/skills/video-sprite-pack/scripts/process_sprites.py \
  --pack public/characters/my-char --display-name "My Char"
```

### QQ 秀式台词自动路由角色表情与音效
```bash
python .agents/skills/video-sprite-pack/scripts/match_script.py \
  --manifest public/characters/evil-neuro-chibi/manifest.json \
  --script demo_script.txt -o routed.json
```

### 重新合成 10 个免版权短音效
```bash
python .agents/skills/sprite2video/scripts/generate_sfx.py -o public/sfx
```

---

## 一句话提示词速查（快速指定横屏 / 竖屏）

只要说出 **「竖屏」** 或 **「横屏」**，Agent 会自动绑定对应的版式、默认角色贴图库、默认音色和三规格封面：

- **竖屏（默认：`dafeiyu` 9:16 + 蓝色大肥鱼贴图 + `voice-120` 配音）**
  > `用 sprite2video 竖屏介绍 https://github.com/able8/weread-hot-booklists`
- **横屏（默认：`capdim` 16:9 + Evil_Neuro_CN 贴图 + `evil-neuro-cn` 配音）**
  > `用 sprite2video 横屏把这篇文章做成视频：<粘贴文章或文件路径>`
- **自定义混搭（随时覆盖角色 / 音色 / BGM）**
  > `用 sprite2video 竖屏介绍 <链接>，角色用 evil-neuro-chibi，配音用 evil-neuro-cn`

---

## 致谢与灵感来源

- 语音与文生图后端：[guohuiyuan/latent-media](https://github.com/guohuiyuan/latent-media)
- BGM 检索配套：[guohuiyuan/go-music-dl](https://github.com/guohuiyuan/go-music-dl) · [guohuiyuan/rec2video](https://github.com/guohuiyuan/rec2video)
- 连续运镜与反 PPT 动效哲学参考：[feitangyuan/onetake](https://github.com/feitangyuan/onetake)
- 动作绑定防撞车 SFX 设计参考：[Cuongyd196/remotion-cuongit-template](https://github.com/Cuongyd196/remotion-cuongit-template)

## License

GNU Affero General Public License v3.0 ([AGPL-3.0](LICENSE))
