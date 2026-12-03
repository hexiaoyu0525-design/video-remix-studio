# 00 · 工具与平台适配层（唯一写具体工具名的地方）

本技能是**导演方法论**，与具体生成平台无关。SKILL.md 与 references 01–07 里只提"角色"（文生图、图生视频、配音、剪辑……），**具体工具名只允许出现在这份适配层**。

换 agent / 换视频平台时，**只改这一份文件**，方法论不动。

## 一、工具角色清单（跨平台抽象）

| 角色 | 职责 | 何时用 |
| --- | --- | --- |
| 下载工具 | 把视频链接（抖音/B站/快手/YouTube 等）保存为本地文件 | 阶段 2 拿素材 |
| 转写工具 | 音视频转字幕/ASR，**词级时间戳**（中文平台显式指定 zh） | 阶段 2 建立 transcript |
| 媒资工具 | 探测时长/分辨率/帧率/音轨；按时间码抽帧、切片、网格 | 阶段 2 拆参考 |
| 文生图 | 从文字生成图片 | 阶段 5 身份锚点图、空镜静帧 |
| 图生图 | 以图为基础派生/重绘/多视角，保持身份 | 阶段 5 反打机位、换装换场景 |
| 文生视频 | 文字生成视频，无固定视觉锚点 | 阶段 5 空镜/氛围/通用动作 |
| 图生视频 | 以参考图/首尾帧驱动视频 | **阶段 5 克隆主力**（身份锚点驱动表演） |
| 多模态视频 | 视频+图+音频融合参考生成 | 阶段 5 多素材、严格参考转移 |
| 视频编辑 | 对已有视频做内容级修改（换人/物/背景/风格） | 阶段 5 改单条 |
| 配音合成 | 文字转语音，按角色音色 | 阶段 5 旁白/统一配音 |
| 剪辑工具 | 拼接/转场/裁切/调速/滤镜/运镜/分屏 | 阶段 6 确定性组装 |
| 字幕工具 | 字幕文件压制进画面 | 阶段 6 标准字幕条 |
| 混音工具 | 人声+BGM+音效混合、淡入淡出、音量 | 阶段 6 声音 |
| 专业编辑器 | 花字、头部追踪、逐字卡拉OK、逐帧 MG | 阶段 6 精细动效（人工后期） |

## 二、豆包环境适配（当前默认）

你在豆包对话里使用本技能时，按此映射调用：

| 角色 | 豆包环境实现 |
| --- | --- |
| 下载工具 | 本技能内置下载流程（规则见 [08](08-source-acquisition.md)，实现见本文第六节） |
| 转写工具 | `analyze_audio`（返回逐字稿；时间戳颗粒度以实际返回为准，中文显式指定 zh） |
| 媒资工具 | `byted-mediakit-video`（探测/抽帧/切片/网格/OCR） |
| 文生图 | `image_gen`（Seedream 5.5） |
| 图生图 | `image_edit`（Seedream 5.5，多图参考） |
| 文生视频 | `text_to_video`（Seedance） |
| 图生视频 | `image_to_video`（Seedance） |
| 多模态视频 | `media_to_video`（Seedance） |
| 视频编辑 | `video_edit`（Seedance） |
| 配音合成 | `text_to_audio_plus`（单次时长上限以当次 schema 为准） |
| 剪辑工具 | `byted-mediakit-editing`（20 个工具：concat/stitch/trim/crop/rotate/flip/adjust-speed/adjust-volume/filter/camera-motion/extract-audio/mux-audio-video/mix-audio/fade 等） |
| 字幕工具 | `byted-mediakit-editing` 的 add-subtitle-to-video |
| 混音工具 | `byted-mediakit-editing` 的 mix-audio / fade-audio / fade-video-audio |
| 专业编辑器 | 剪映（技能 `jianying-create`，多轨道剪辑/画布/预览导出）或即梦画布；花字追踪、逐字卡拉OK、逐帧 MG 仍人工在剪映里做 |

### 豆包环境下的模型口径

- **图**：Seedream 5.5（默认档，生图/图生图）；5.0 pro 属会员档，非必要不用。
- **视频默认档**：Seedance 2.5（单次 4–30 秒），成片一律走它。
- **视频备选**：Seedance 2.5 Flash（更快更省；在可指定分辨率的通道里其上限低于 2.5，要高分辨率成片时优先 2.5）。
- **视频速览档**：Seedance 2.0 / 2.0 fast / 2.0 mini（单次 4–15 秒），只用于快速看效果、试分镜，**不作交付成片**。
- **分辨率不可指定**：豆包侧视频工具的参数里没有 `resolution`，成片分辨率由平台默认决定、不可保证。要确定的 1080p，只能走能指定分辨率的通道，或生成后用实测宽高核对。
- **比例**：竖屏短视频默认 9:16，横版讲解/TVC 默认 16:9，商品卡可 1:1/3:4。
- **单条镜头生成规范**：进入阶段 5 生成视频时，遵循 `doubao-creative-video` 的五段式提示词、分镜、"生成前确认"与台词密度规则（本技能只补充克隆特有的参考图职责/身份锚点/依赖链，不重复它的规则）。
- **转写**：`analyze_audio` 中文要显式指定 zh。先看实际返回的时间戳粒度（词级还是句级）再定字幕分组口径，不预设词级。
- **真人脸边界**：含真人脸的参考图/视频做换脸/克隆真人主持，豆包视频模型网关大概率拒绝且有合规风险；默认用 AI 数字人/自建模特，或仅在有明确授权时尝试并如实报告失败。AI 自建模特（非真人）不受限。

## 三、宿主能力矩阵实测（进入阶段 5 前做一次）

工具映射只告诉你"用哪个"，不告诉你"能做到什么程度"。批量生成前，先以最小成本探测每个要用到的工具，把实测硬约束写进项目文档，避免中途反复试错。

- **探测项**：实际输出分辨率、帧率、码率区间、单条时长上限、是否支持放大/超分、透明底与多参考支持、转写与字幕时间戳的颗粒度（词级还是句级）。
- **实测方法**：用最短的一条任务跑通，再用媒资工具核对真实文件（豆包 = ffprobe/mediakit 探测），不看任务返回体的字段。
- **字段回显不可信**：部分工具返回的 `resolution` 等字段只是参数回显，传什么显示什么，不代表实际输出；一切以对成品文件的实测为准。
- **参数可能根本不存在**：没有对应字段时不要假定"传了就有"。先查当前 schema，不能指定就按实测产出设计方案、在素材清单里注明，不向用户承诺具体分辨率或码率。
- **能力不达标时**：把硬约束当已知条件设计方案（如入口分辨率封顶，就用静帧伪运动+确定性放大兜底），并在素材清单注明降级，不要反复试同一参数。

## 四、适配到其他平台（换环境时只改这里）

拿到另一套 agent/平台时，按**角色**对号入座，不要按豆包工具名找：

1. 通读本技能 SKILL.md 与 01–07，只认"角色"不认工具名。
2. 在平台能力清单里为每个角色选一个实现，填进下面表格。
3. 有平台缺角色时（例如没有多模态视频），用**流程降级**：该用多模态参考的镜头改用"图生视频 + 剪辑拼接"或"文生视频 + 后期叠加"，并在给用户的素材清单里注明降级。
4. 有平台加角色时（例如支持语音克隆），替换对应角色的职责描述，不影响方法论。

示例映射（常见平台，供参考，以你实际能用的为准）：

| 角色 | 可灵/Kling | Runway | Sora | CapCut/剪映 |
| --- | --- | --- | --- | --- |
| 下载工具 | yt-dlp / 平台自带 | yt-dlp | yt-dlp | yt-dlp |
| 转写工具 | 平台 ASR / Whisper | Whisper | Whisper | 剪映智能字幕 |
| 媒资工具 | ffmpeg / 抽帧脚本 | ffmpeg | ffmpeg | 剪映 |
| 文生图 | 可灵文生图 / Midjourney | Runway 图 | Sora 概念图 | 即梦/MJ 外部 |
| 图生图 | 可灵图生图 | Runway 图生图 | - | - |
| 文生视频 | 可灵文生视频 | Runway Gen | Sora | - |
| 图生视频 | 可灵图生视频（首尾帧） | Runway（图+首尾帧） | Sora（图生） | - |
| 多模态视频 | 可灵多模态 | Runway Act-One | - | - |
| 视频编辑 | 可灵局部重绘 | Runway 编辑 | - | - |
| 配音合成 | 平台配音 / ElevenLabs | ElevenLabs | ElevenLabs | 剪映配音 |
| 剪辑工具 | CapCut / 剪映 / Premiere | - | - | CapCut / 剪映 |
| 字幕工具 | CapCut / 剪映 | - | - | CapCut / 剪映 |
| 混音工具 | CapCut / 剪映 / Audition | - | - | CapCut / 剪映 |
| 专业编辑器 | 剪映专业版 / AE | - | - | 剪映专业版 / AE |

> 表中"-"表示该平台一般不直接承担该角色，用其他工具补位。**方法论文档（01–07）的导演判断不随平台改变。**

## 五、本技能自己的运行时约束（与平台无关）

- 技能不含逐帧渲染器/时间线引擎，复杂花字追踪、逐字卡拉OK、数据图表逐帧动画、HTML 级动效属于"专业编辑器"角色。
- 单条视频受平台模型时长上限约束，长片靠分段生成 + 剪辑拼接。
- 数字/价格/年份的显示与发音分别写（见 04）；Logo/品牌/真人脸/数据/功效宣称必须有用户素材或授权（见 05、06 合规）。

## 六、素材取得与媒资操作（豆包环境实测）

本篇是全技能唯一写具体命令的地方；规则与判据见 [08](08-source-acquisition.md)。

### 6.1 抖音链接 → 真实视频

- 只接受 `douyin.com`／`www.douyin.com` 的 `/video/` 作品页，与 `v.douyin.com` 短链；其余按 08 第一节澄清。
- 页面控制用 `computer_use_tool(plane="bu")`，块内 `import aha_browser_use as bu`；不另起浏览器、不在终端导入浏览器库。
- 取地址顺序：目标播放器 → `bu.read_all("video, video source", fields=["tag","src"])` → 仍不足才 JS 读 `currentSrc`／`videoWidth`／`videoHeight` → 只有 `blob:` 才读 `performance` 中 `douyinvod.com` 的已请求资源。
- 下载：`bu.download(url, filename=<本任务唯一名>, timeout=60)`，核对 `state=="completed"`、`path` 存在、`bytes>0`。
- 认证信号（登录墙、验证码、`blocked=auth`）→ 停止该链接，改为用户上传；不接管、不绕。

### 6.2 探测时长与尺寸

本地文件优先，取不到再用云端：

```bash
ffprobe -v error -show_streams -show_format -of json <file>
mediakit-cli video probe-video-metadata --video-url <source>
```

**不要加 `--cloud`**：本构建已经是 Cloud 模式，加上会直接报"当前构建仅支持 Cloud，无需 --cloud 参数"。

读 `format.duration`／`format_meta.duration`、`streams[].width|height`／`video_stream_meta.{width,height,fps}`、音轨是否存在。音轨为 `null` 才是无音轨，字段缺失只表示未知。旋转与像素宽高比要换算成展示画幅。

### 6.3 截取（Cloud 模式）

**本机构建没有 Local 模式，也没有 `--output-path`**：实测 `--local` 返回"当前构建不支持 Local 模式"，`--output-path` 为 unknown flag。只用下面这条，产物从任务结果里取：

```bash
mediakit-cli editing trim-video --video-url <source> --start-time 0 --end-time 30
mediakit-cli shared query-task --task-id <task_id> --poll-complete \
  --poll-interval-seconds 5 --max-poll-attempts 12
```

返回 `task_id` 只代表已受理；`status=completed` 且结果真实存在才继续。

### 6.4 音画合流（本地无损）

```bash
python3 <skill>/scripts/finish_media.py probe --file <mp4> [--expected-duration <sec>]
python3 <skill>/scripts/finish_media.py mux --video <v> --audio <a> --output <mp4> [--expected-duration <sec>]
```

只接受 MP4／M4A 容器；`--expected-duration` 容差 2 秒；音画轨时长差超 1 秒直接报错；不覆盖已有文件；合流走 `-c copy`。依赖 `python3`、`ffprobe`，仅合流需要 `ffmpeg`。

### 6.5 转写、字幕、原声

```bash
mediakit-cli video asr-subtitles --video-url <source> --enable-speaker-info=true --enable-confidence=true
mediakit-cli editing add-subtitle-to-video --video-url <final> --subtitles @./subs.json
mediakit-cli editing extract-audio --video-url <source>
mediakit-cli editing mux-audio-video --video-url <generated> --audio-url <source_audio> \
  --is-audio-reserve=false --is-video-audio-sync=true --sync-mode video --sync-method trim
```

字幕元素形如 `{"subtitle_text":"真实转写","start_time":0,"end_time":1}`；不以计划台词冒充真实发声；已有可靠字幕不叠第二层。`--is-audio-reserve=false` 是整轨替换，用于"原声回贴"这一已定后期，不用于要保留生成对白或环境声的镜头。

## 七、宿主交付协议（豆包环境）

交付时单独成行输出下面这一行，把中括号里的内容换成工具本次真实返回的资源：

<RichMediaCard>{"refs":["工具本次返回的真实资源"]}</RichMediaCard>

- `refs` 只用本次工具真实返回的引用，不编造、不用占位；不要包进代码块、行内代码、引号或 Markdown 链接。
- 视频一律用卡片交付，不用 `present_files`、不发裸 URL 或本地路径。
- 使用纪律（发卡时机、状态记录、取消拒收）见 [09](09-delivery-and-run-control.md)，不在此重复。
