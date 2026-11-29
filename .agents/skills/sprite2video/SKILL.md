---
name: sprite2video
description: "从一篇文章（文案）或一个 GitHub 仓库，制作带角色贴图库、丰富代码动效和帧级音效的 Remotion 视频。原生支持两大标杆风格：① 大肥鱼风格（dafeiyu，9:16 竖屏强动效信息图科普，顶部进度条 + NO.xx 标题 + 变色动态背景 + 双语字幕 + 底部常驻 Q 版贴图）；② 卡普迪姆风格（capdim，16:9 横屏复古方格纸叙事/吐槽，底部章节导航条 + 截图/图表 + 右侧情绪立绘）。当用户丢来一篇文章、Markdown、或 GitHub 链接要求做成带角色贴图的代码视频时使用。"
display_name: "sprite2video · 贴图驱动代码动画视频导演"
version: 1.3.0
tags: [sprite2video, remotion, video, storyboard, github, explainer, dafeiyu, capdim, sprite, sfx, xhs-compliance]
---

# sprite2video（贴图驱动代码动画视频 Skill）

本 Skill 解决“纯代码动画太单调”的问题：**把文章或 GitHub 仓库拆解为高密度可视化分镜，再用 QQ 秀式情绪路由给每一幕配上透明角色贴图、微动效与帧级音效**。

---

## 两大基准版式与快速预设路由（一句话指定）

| 维度 | `dafeiyu`（竖屏预设） | `capdim`（横屏预设） |
|---|---|---|
| **一句话触发词** | `竖屏` / `9:16` / `大肥鱼` / `抖音风` | `横屏` / `16:9` / `卡普迪姆` / `杂谈` |
| **画幅** | `1080×1920`（9:16 竖屏，30fps） | `1920×1080`（16:9 横屏，30fps） |
| **默认角色 & 音色** | `dafeiyu-chibi` + `voice-120`（大肥鱼） | `evil-neuro-chibi` + `evil-neuro-cn`（Evil_Neuro_CN） |
| **默认场景（未指定时自动判）** | GitHub 仓库安利 / 工具推荐（60~100 秒快节奏） | 长文章 / Markdown 解读 / 实测吐槽（2~3 分钟叙事） |
| **背景** | 每幕切换主题色（青→红→靛→绿→橙→紫）+ 放射线/3D网格/频谱/代码雨 | 统一温暖复古米色双层方格纸底纹（`#e8e6d8`） |
| **导航** | 顶部多段进度条 + `NO.xx` 胶囊 + 倾斜粗描边大标题 | 底部全宽多章标签栏（黑底白字高亮 + 动态小角标） |
| **角色贴图** | 底部居中常驻 Q 版小人；遇大卡片自动切 `corner` 缩到右下角 | 左/右侧白边模切贴纸立绘，按台词情绪反复切换 |
| **字幕** | 底部居中卡拉 OK 扫金中文 + 英文副字幕 | 底部居中半透明黑底白字单行清晰中文字幕 |

> **极简提示词速记**（用户只需给方向词即可自动套用整套默认角色/音色/动效/封面，如需覆盖再补充 `角色=xxx`、`配音=xxx`）：
> - 竖屏默认：`用 sprite2video 竖屏介绍 https://github.com/owner/repo`
> - 横屏默认：`用 sprite2video 横屏把这篇文章做成视频：<文件/文章>`
> - 自由混搭：`用 sprite2video 竖屏介绍 <链接>，角色用 evil-neuro-chibi，配音用 evil-neuro-cn`

---

## 端到端 6 步生产流程

### 第 1 步：提炼源素材（文案或 GitHub Repo）
- **若输入为 GitHub 仓库**：先拉取 `README.md` 与目录结构，**严禁瞎编数据**。提炼：
  1. 一句话痛点 Hook（前 3 秒抓住注意力）
  2. 核心数字证据（Star 数、实测样本量、核心指标对比）
  3. 3~6 个具象特性或改前/改后对比（可配合真实网页截图或终端命令）
  4. 一句安装/上手命令（放入 `TerminalBox`）
  5. 结尾一图总结 / CTA
- **若输入为文章/文案**：拆分为 6~13 个快节奏分镜（每幕 1 个核心观点，5~10 秒），为每幕提炼 4~6 字短标题和可视化的信息图类型（数字递增 / 进度条对比 / 印章结论 / 终端打字 / 截图高亮）。

### 第 2 步：准备角色贴图库（24 槽位标准库 + 按需扩画）
- 检查 `public/characters/` 下是否已有可用贴图包（如 `dafeiyu-chibi`、`evil-neuro-chibi`）。
- 12 张基础库（`core`）若不够用，直接免重抄 DNA 一键扩充进阶 12 张（`--groups extended`：`grid_explain` / `grid_emotion` / `grid_props`），或在该角色目录写入 `custom_slots.json` 按当前视频主题补画专属道具网格（先出 1 组 2×2 验收再批量）。
- 对于 10 秒以上的长分镜，支持**幕内双表情切换**（随字幕情绪节点实时换贴图），避免单一姿势站桩。

### 第 3 步：QQ 秀式台词自动路由角色反应
将每幕口播台词写入临时文本（每行一句，可按需加入 `[叹气]` `[轻笑]` `[惊呼]` 气声标签），运行：
```powershell
python .agents/skills/video-sprite-pack/scripts/match_script.py `
  --manifest public/characters/<char>/manifest.json `
  --script work/<topic>/script.txt `
  -o work/<topic>/routed.json
```
人工/Agent 快速扫一遍 `routed.json`，必要时微调某幕的 `pose`、`motion` 或 `sfx`。

### 第 4 步：准备配音与 SFX（有真实音频时严禁沿用估算时长）
- 若配置了 `LATENT_AUDIO_KEY`，调用 `.agents/skills/latent-media/scripts/latent.py tts` 逐幕生成 `.mp3`，**务必优先以真实音频的 `duration_ms`（或 `ffprobe` 时长）反推每幕 `durationInFrames = Math.ceil(duration_ms / 1000 * 30) + 8`**，不要直接拿 `match_script.py` 的无配音预估值去定帧数。
- 仅在完全不生成 TTS 的静音草稿阶段，才使用 `match_script.py` 的分段时长估算（支持 `--cn-cps` / `--en-sec` / `--punct-sec` 微调语速）。
- 确保 `public/sfx/` 下 10 个基础音效已就绪（缺失则跑 `python .agents/skills/sprite2video/scripts/generate_sfx.py -o public/sfx`）。

### 第 5 步：用内置组件组装 Remotion 视频
在 `src/videos/<TopicName>.tsx` 新建组合，并在 `src/Root.tsx` 注册 `<Composition>`。**优先复用内置组件，严禁手写简陋纯文字 PPT**：
- `DynamicBackground`（`sunburst` / `grid3d` / `spectrum` / `coderain` / `paper`）
- `TopProgressBar`（`dafeiyu` 顶部进度条 + 胶囊）或 `BottomChapterBar`（`capdim` 底部章节栏）
- `CharacterSprite`（传 `src`、`motion`、`placement="bottom" | "corner" | "right" | "center"`）
- `MotionWidgets`（`CountUpCard`、`CompareBar`、`StampBadge`、`TerminalBox`）
- `BilingualSubtitle`（`dafeiyu` 双语描边 / `capdim` 黑底条）
- `SfxTrack`（传入每幕转场 `whoosh` + 卡片 `pop` + 角色情绪 `sfx`，自动防撞车与连播降音）

### 第 6 步：抽帧视觉质检与渲染（一视频一目录）
**所有输出产物统一按视频建独立目录 `out/<CompId>/` 存放，禁止把成片、封面、文案和质检图平铺堆在 `out/` 根目录**：
```text
out/<CompId>/
├── <CompId>.mp4          # 最终成片（保留视频名，上传多平台不撞名）
├── cover-16x9.png        # B 站 16:9 主封面（1920×1080）
├── cover-4x3.png         # B 站 4:3 动态封面（1440×1080）
├── cover-3x4.png         # 抖音 / 小红书 3:4 竖版封面（1080×1440）
├── publish.md            # 全平台标题 + 简介 + 空降时间轴 + 标签（麦田发布素材亦可放同目录）
└── qa/                   # 抽帧质检图（验收完成后可留档或清理）
```

渲染前先抽 3~4 个关键帧到 `out/<CompId>/qa/` 检查文字是否溢出、贴图是否遮挡正文，**并同步做全平台合规核查（画面、字幕、封面均无网址/外站 UI 栏/私域词）**：
```powershell
npx.cmd remotion still src/index.ts <CompId> out/<CompId>/qa/f1.png --frame=45
npx.cmd remotion still src/index.ts <CompId> out/<CompId>/qa/f2.png --frame=180
```
用 `read_file` 看图无遮挡且合规后，渲染最终成片（一版成片全平台通用）：
```powershell
npx.cmd remotion render src/index.ts <CompId> out/<CompId>/<CompId>.mp4
```

### 第 7 步：全平台发布资产交付（视频一版通用，平台差异收口到标题与简介，不可跳过）

成片渲染完成后，**必须一并产出全平台发布资产包**（全部落盘在同一个视频目录 `out/<CompId>/` 下：文案写 `out/<CompId>/publish.md`，三规格封面输出 `out/<CompId>/cover-16x9.png` / `cover-4x3.png` / `cover-3x4.png`；如需对接麦田工作台可同步按 `maitian-publish` 模板在同目录生成 `发布素材.md`）：

1. **分平台标题（交付前必须实际逐字统计）**
   - **B 站标题（自由发挥，不硬卡短字数，提供 3 组风格主推 1 组）**：
     - **反串圆回流（主推）**：先抛出反常识/挑衅/自嘲钩子制造强烈点击欲（例：“劝你别再练口才了！越背金句越像热搜复读机？社恐逆袭 400 人演讲台全靠这 5 个反常识狠招”），再在后半句或视频正文把观点稳稳圆回来，落到真实可验证的底层方法和收益，绝不做货不对板的空壳标题党。
     - **数据反差流**：把最硬的真实逆袭数字或反差放在前段（例：“七年级上台就社恐大哭，如今 400 人演讲 5.2 万粉：他只做对了 5 件事”）。
     - **情绪共鸣/痛点直击流**：直戳观众日常尴尬瞬间 + 给出具体解决数字。
   - **国内短视频平台短标题（必填）**：
     - **小红书标题**：严格 **≤ 20 字**（含标点与空格），提供 1~2 条。
     - **抖音标题**：严格 **< 30 字**（含标点与空格），提供 1~2 条。
     - **视频号短标题**：**6~16 字**。

2. **三规格全平台通用封面图（`16:9` 1920×1080 + `4:3` 1440×1080 + `3:4` 1080×1440）**
   - 复用内置 `src/components/BilibiliCover.tsx` 注册三组 `<Still>`（组件按画幅自动切换横版左文右图 / 竖版上文下图），用 `npx.cmd remotion still` 一键出图，**必须用 `read_file` 肉眼验收**：
     - 封面大字控制在 **8~14 字**（主标题 2 行巨字 + 1 条高对比红/蓝角标），手机端缩略图 1 秒看清；
     - 放 1~2 张角色最具戏剧张力的透明底白边贴图（如 `shocked_fist` 破防 / `smug_wink` 得意 / `celebrate_star` 举星），与主大字形成情绪互动；
     - 横版右下角预留 B 站时长角标避让区；`3:4` 竖版上下留安全边距，适配抖音/小红书推荐流裁切；
     - **全规格封面默认合规**：`cornerBadge`、`eyebrow`、`takeaways` 一律不印 `github.com` / 网址 / `QQ` / `群友` / `微信` / `公众号` / `公益站` / 海外模型名（底栏统一写 `创作者名 · 主题实验室`），确保一套封面全平台安全通用。

3. **分平台简介（平台差异全部放这里）**
   - **B 站 / YouTube / X（长文可放外链平台）——固定四段式**：
     - **第一段（反串钩子 → 圆回核心观点）**：1~2 句接住标题的反串/夸张悬念，自然圆回视频核心洞见；
     - **第二段（看完这期你能直接带走什么）**：用清晰条目列出 **3~5 个具体、可立刻上手的收获**；
     - **第三段（精准章节空降时间轴 + 开源/参考链接区）**：根据 `timeline.json` 换算 `MM:SS` 章节节点，**GitHub 仓库地址、上下游项目链接、模型型号全部放在这里**（不烧进视频画面）；
     - **第四段（互动提问 + 5~8 个精准 `#话题标签`）**：空格分隔、贴合真实可搜话题词（可带 `#GitHub` `#开源项目`）。
   - **小红书 / 抖音 / 视频号（国内严审平台）**：
     - 口吻像跟朋友分享实战经验，少 emoji、少清单；
     - **严禁外链、私域引流词与海外模型直呼**（不写网址、`QQ/群友/微信/公众号/公益站/私信领/主页找`、`Gemini/GPT/Claude/OpenAI/DeepSeek`，统一用 `AI`/`Agent` 代替）；首个标签放账号名。

---

## 全平台一版合规底线（视频 & 封面默认遵循，必读）

小红书等国内平台会对 **正文 + 封面 + 视频画面 OCR + 字幕 + 口播 ASR** 进行五重机审，任何站外网址、外站 UI 或私域词都会触发「外部平台信息或联系方式」限流。**默认原则：视频本体与封面按全平台最严标准一次做到位，不再重复渲染双版本；开源链接、完整模型名等平台差异信息统一放进 B 站 / YouTube / X 的简介中**：

1. **画面 / 字幕 / 口播 / 封面四类红线清零**：
   - **禁网址与代码仓库路径**：视频画面、字幕、终端框、结尾卡片、封面底栏一律不出现 `github.com/...`、`http(s)://`、`www.`、`.com/.cn`、二维码或 `owner/repo` 路径；口播也不说「开源在 GitHub，地址就在屏幕上」（改说「完整流程和整理好的资料放在简介里」或直接收尾总结）。
   - **禁外站平台与私域词**：不出现 `QQ`、`群友`、`微信`、`wechat`、`公众号`、`小绿书`、`第三方公益站`、`私信领`、`主页找`、`评论区链接`；统一替换为 `朋友`、`图文攻略`、`高性价比接口`、`自动化小流程`。
   - **截图去水印与外站栏**：引用网页、公众号或聊天截图时，必须先用 `read_file` 肉眼检查边角，并通过 CSS `overflow: hidden` + `objectPosition: "center top"` 或预处理裁掉底部的「赞/分享/推荐/写留言」、账号名、平台 Logo、浏览器地址栏与水印。
   - **禁海外模型与厂商直呼**：视频画面、字幕、口播与封面中避免直写 `Gemini`、`GPT`、`ChatGPT`、`Claude`、`OpenAI`、`Anthropic`、`DeepSeek` 等，统一代称为 `AI`、`AI 助手`、`Agent`（具体模型版本只在 B 站/YouTube 简介说明）。
2. **成片封装与响度**：
   - 渲染或后处理输出需保证 **faststart**（`moov` 在文件头，`-movflags +faststart`）且人声响度标准化到 **`-16 LUFS`**，避免小红书报「无视频流信息」。
3. **仅当用户明确要求「B 站独享露网址版」时**：才通过 `compliance?: "default" | "xhs"` 参数按需拆轨；默认一律输出全平台通用合规成片。
