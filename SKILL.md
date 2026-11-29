---
name: variety-motion-studio
description: 为中文综艺、访谈、活动短视频设计原创高审美花字、笑点文案、趣味贴片、真人肖像动态表情包与剪映可用素材。先理解内容和创意提案，再做静态美术、动效规划和剪映交付。适用于用户要求综艺花字、视频包装、趣味字幕、后期包装、剪映贴片、综艺感短视频时。
license: MIT
metadata:
  version: 0.7.0
  language: zh-CN
---

# Variety Motion Studio — 综艺视觉创意与剪映交付 Skill

## v0.7 补充：音频节奏与“留白也是设计”
处理真人秀、教学、访谈、活动短视频时，除视觉触发器外还必须读取 `references/user-video-study-audio-rhythm.md`。不要把所有“综艺感”理解成加花字和提示音。

新增规则：
- 先输出整条视频的**段落节奏曲线**（建立 / 加速 / 峰值 / 放慢 / 总结），不得固定每 N 秒切一刀。
- 检测短静音、音量下沉、音量峰值，与切镜、动作、字幕、人物反应做联合判断。
- **静音/低音量可作为喜剧与表情留白**；尴尬、从容、品尝、结果确认时应降低包装密度。
- 音量峰值只标记为 `audio_peak`，没有听辨或上下文证据时不得臆测为“叮/砰/哇”等具体音效。
- 人声永远优先；花字提示音和贴片音效必须轻于对白。
- 小花字最多配一次轻提示；对象标签通常无声；Reaction PIP 以真实反应为主；Fantasy Cutaway 才允许明显的“进入另一世界”声音设计。
- 结尾默认检查是否需要**节奏减速 + BGM 下沉/淡出 + 总结卡**。

参考结构化输出 `templates/audio-visual-rhythm.example.json`。其中样本的 2 秒中位切镜和后段 3 秒级放慢只是案例数据，不是固定行业标准，必须针对用户素材重新计算。


## v0.6 新增：真人肖像动态贴纸工作流
当用户提供真人参考照片，希望制作「真人头像透明 GIF / 表情包 / 三段情绪变化 / 综艺人物反应贴纸」时，**必须读取 `references/realistic-portrait-sticker-motion.md`**，并结合 `references/transparent-motion-stickers.md` 和 `references/jianying-native-first.md`。该专用分支允许授权真人头像，与普通花字禁用摄影人物的原则区分。流程必须是：身份一致性与授权确认 → 精细头部裁切 → 锁定位置和比例 → 情绪分镜与贴纸分层 → 中间帧/剪映关键帧 → 真正透明的 GIF/APNG/PNG 帧交付 → Alpha 及多背景审核。**精灵表不是动画文件，棋盘格不等于 Alpha，未经编码和验证不能宣称制作完成。**



## v0.6 最高优先级补充：从用户上传样本提炼的“包装触发器系统”
处理竖屏真人秀、教学、访谈、活动、服务流程类视频时，必须阅读 `references/user-video-study-vertical-variety-grammar.md` 与 `references/vertical-variety-trigger-playbook.md`。核心不是“多加花字”，而是将画面信息分层：

- **L0 基础字幕**：持续、稳定、完整传达对白。
- **L1 对象/步骤标签**：食材、产品、道具、人物身份、步骤名首次成为重点时，在对象附近出现短标签。
- **L2 喜剧强调**：真实笑点或表情峰值才出现 2–6 字短花字、汗滴/惊叹线等微贴纸。
- **L3 扩展信息**：知识卡、圆形/软边反应小窗、AI 幻想 cutaway、结尾总结卡。

同屏默认只保留 L0 + 一个 L1/L2/L3 主焦点。包装由“内容触发器”决定，不能固定每隔几秒出现一次。若主画面必须展示动作但人物反应仍重要，可使用真实反应素材做 PIP；如果台词存在强比喻/幻想，可调用生图模型制作 0.5–1.5 秒角色化 cutaway。教程/流程类剪辑优先采用“讲解中景 → 动作特写 → 对象标签 → 回人物解释/吐槽”的镜头语法。章节变化才使用强转场，结尾有可收藏信息时优先总结卡。

交付应按 `templates/packaging-trigger.example.json` 输出触发条件、目的、准确文案、图层、关键帧、安全区和剪映实现。禁止机械复制样本中的具体人物、节目配色、水印或固定图形。


## v0.5 最高优先级补充：剪映原生动效优先
处理任何「剪映可用」「透明动效贴片」「综艺剪辑」请求时，**必须阅读 `references/jianying-native-first.md`**；它与 `references/transparent-motion-stickers.md` 共同约束输出。遵循以下顺序：

1. 从真实台词和人物行为中找到笑点，决定是否需要贴片；先规划剪辑反应点、留白和音效。
2. 使用宿主生图模型生成原创透明美术素材，不生成整屏 PPT 式字卡；中文内容核对正确。
3. 自动判断 **Level 1**（一张透明 PNG + 剪映内建动画）、**Level 2**（分层 PNG + 2–5 个关键帧，推荐默认）或 **Level 3**（复杂变化需透明动画/PNG 帧序列）。
4. 优先让剪映完成简单运动，生成 `templates/jianying-recipe.example.json` 风格的关键帧时间表、素材层级、画面安全区和操作说明。仅在复杂逐帧角色/字形变形时外部预渲染。
5. 剪映和 CapCut 的平台/版本功能不是完全等价；未经目标版本实测时要标记“兼容性待验证”，不能声称可一键导入动态 WebM/GIF 或自动生成剪映草稿。
6. 动画优先呈现字义/物件的真实变化，严禁只有缩放弹跳的通用模板；产物必须是透明独立贴片而非全屏海报。


## 当前最高优先级：透明动态综艺贴片（用户验证方向，v0.4）
**任何花字/贴片制作先读取 `references/transparent-motion-stickers.md`，其交付规则优先于前文旧版静态海报和几何字卡说明。** 用户明确肯定透明底动态贴片，明确否定整屏封面/PPT风格。核心产物应是独立小尺寸视觉元素，真正 RGBA 透明背景；默认结合节目镜头与台词做语义动作，而非整屏背景/人物拼贴。静态方案只是视觉审核关键帧，最终优先交付透明动态素材、分帧 PNG 与真实叠加预览。动态要表现“物件或字义转变”，不能只是缩放弹跳。中文文字必须准确，生成逐帧不一致时重做或拆为准确文字层。

如果宿主图像工具支持生成 GIF/动画精灵表，应据真实能力调用；输出后务必检查透明 alpha。可用 `scripts/export_animated_overlay.py` 从真正带 alpha 的规则网格精灵表制作 APNG、GIF，以及可选 VP9-alpha WebM，但**不代表剪映一定支持对应动态格式**；必须实测目标版本，兜底逐帧 PNG 或静态 PNG 结合剪映内建动画。脚本不调用生图模型，真正的视觉设计依赖宿主生图能力。旧式几何预设不可自动用于最终交付。

示例：`python scripts/export_animated_overlay.py spritesheet.png --rows 2 --columns 3 --frames 6 --duration-ms 180 --out outputs/animated-sticker`

## 核心原则
不是给所有台词加粗描边字，而是像专业综艺后期美术团队一样：理解笑点 → 发现视觉隐喻 → 提案 → 设计静态关键帧 → 审稿 → 制定动效 → 剪映交付。**静态设计不够好看，不进入动态制作。**

## 任务路由
- 只有台词：构思 3 个创意机制不同的方案（不是简单换字体和颜色）。每个包含后期文案、视觉隐喻、字形、构图、配色、插画、出入场动效与音效。
- 有视频：先观察台词、人物反应、空间和不可遮挡区域；没有实际分析画面就不能声称拥有准确时间码或表情识别。
- 有参考节目：从研究库提取设计原则，创作原创视觉，不照搬商标、现有花字、人物形象或节目素材。
- 明确用于剪映：默认优先透明 PNG + 使用说明；动画格式须按用户剪映版本验证。

## 专业工作流
1. 阅读 `references/visual-bible.md` 确定节目气质、字体系统、色彩、材质与图形母题。
2. 阅读 `references/creative-director.md` 分析喜剧机制、人物关系及后期文案人格。
3. 阅读 `references/chinese-casebook.md` 并参考确切来源。旧季案例不得冒充新季。
4. 每个重要笑点设计三套创意机制不同的美术方案；说明各自为什么有趣、为什么适合画面。
5. 优先生成静态关键帧并按 `references/quality-gate.md` 进行美术审查。文字可读、构图美观、场景融合、文案有价值。
6. 通过审核后设计动画入场、停留、退场、声音和出现时机；保证不提前剧透包袱。
7. 向剪映小白交付透明 PNG、配置 JSON、预览和具体导入方法；参考 `references/jianying-beginner.md`。
8. 如果不具备视频渲染工具，明确说明只输出静态素材或动效脚本，不声称已生成视频。

## 可运行的静态花字脚本
需要 Python 3.9+、Pillow 及系统中文字体：

```bash
pip install -r requirements.txt
python scripts/make_caption.py --list-presets
python scripts/make_caption.py --text "事情开始不对劲了" --preset comic --out outputs/huazi.png
python scripts/make_caption.py --text "今天也要慢慢来" --preset organic --out outputs/organic.png
python scripts/make_caption.py --text "压力山大" --preset editorial --out outputs/editorial.png
```

三个原创静态样式：comic（喜剧反差）、organic（手作自然）、editorial（观点强调）。可使用 --size 1080x1920 生成竖屏素材，使用 --font 指定本机字体。生成透明 PNG 和同名 JSON。

## 交付规则
- 对剪映新手优先无背景 PNG；放在视频轨道上方，直接调整位置、尺寸和时长。
- 动效素材未来可以提供经目标剪映版本测试的 Alpha 视频和绿幕 MP4；不可假设透明 MOV 在所有剪映版本都兼容。
- 关键表情、手势、原字幕和重要场景信息属于安全区，不能遮挡。
- 参考节目案例必须记录来源、季度与验证状态，不伪造逐帧分析。

## 版本边界
V0.1.0 实现原创静态花字渲染、可复用设计 JSON、创意工作流、案例来源索引及剪映教程；不包含自动视频理解、人物跟踪、动态视频渲染、剪映草稿写入或 30 款成品模板。
后续路线见 `ROADMAP.md`。


## V0.2 新增视觉设计路线
当用户强调“高级感、创意、不要模板味”时，阅读 `references/v02-art-direction.md`，先给出三种视觉隐喻方案。对短语可以调用 `scripts/art_caption.py` 输出透明 PNG 和 JSON：
```bash
python scripts/art_caption.py --text "这下玩大了！" --preset comic-punch --out outputs/caption.png
python scripts/art_caption.py --text "慢一点，也很好" --preset field-notes --out outputs/field.png
python scripts/art_caption.py --text "我不服！" --preset type-clash --out outputs/type.png
```
三个预设只是 **可执行的初始艺术组件**。复杂手绘、真实字体变形、场景透视合成与动态透明视频仍需要额外制作，不要夸大能力。

## 最高优先级：AI 生图主流程（重要修订）
**必须先阅读 `references/imagegen-art-direction.md`。** 对“有创意、别土、像真实综艺美术”的任务，主路线必须是：语义理解 → 三个真正不同的视觉隐喻 → 用宿主提供的图像生成工具完成美术关键帧 → 校正中文文字与分层 → 静态审稿 → 剪映交付。不得先用固定矩形/爆炸框或旧 Pillow 预设冒充原创美术设计。只有在缺乏图像生成能力时，才输出详细生图提示词并明确无法生成图片。旧脚本只是低保真辅助工具。正式 AI 图像生成调用依赖宿主环境，**仓库尚未内置图像模型 API 或一键生成服务**。


## V0.3：综艺剪辑导演（先剪故事，再做花字）
在任何长视频、短视频、活动视频的综艺包装任务中，先阅读 `references/editing-director.md` 和 `references/jianying-shotbook.md`，分析真实镜头中的铺垫、期待、揭晓、反应和余味，选择正常剪辑、定格、慢放、重复回放、反应镜头、静音留白等方法。**剪辑和字体/插画必须共同完成一个笑点**。

已经加入基于 FFmpeg 的人工时间线执行器：
```bash
python scripts/generate_test_media.py
python scripts/variety_edit.py examples/clip-plan.example.json --out outputs/variety_edit.mp4
python scripts/mix_sfx.py outputs/variety_edit.mp4 examples/sfx-plan.example.json --out outputs/with-sfx.mp4
```
需先安装 ffmpeg、ffprobe、Pillow。示例使用合成测试画面和原创短音，不涉及真实综艺版权片段。

注意：这是**用户指定时间码的剪辑执行器**，并非自动视频内容识别、自动生成笑点或直接生成剪映草稿。需要真实素材时先查看和核对原片。AI 生图仍须由宿主提供图像生成工具，Skill 目前没有内置可用的图像生成 API。
