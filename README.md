# douyin-feishu-breakdown

抖音爆款短视频「自动拆解 + 复刻」飞书双文档 WorkBuddy Skill。
拆解爆款短视频是抖音内容工作岗位高频的固定的行为。这个Skill只需要复制抖音的链接，丢给Agent，比如WorkBuddy，它可以快速的把这个短视频按照既定的格式拆解，后存入到指定的飞书文档，那就可以成为个人和团队的灵感来源，并且带有唯一编号。当你下一次直接调用这个编号，给到各自己产品的产品信息、卖点。则这个Skill就可以仿写一个类似的爆款视频的文案和脚本。
## 它能做什么

- **Stage 1 · 自动拆解**：贴抖音爆款链接 → `yt-dlp` 下载视频、`crv` 抽帧、`ffmpeg` 抽音频、`whisper` 中文转录 → 按「画面 / 文案 / 逻辑 / 借鉴」×「开头 / 塑品 / 痛点 / 转化」四维四阶段结构化拆解，写入飞书「爆款短视频拆解库」（文档一）。每条爆款带语义编号 `A1-核心品类·主场景·风格`。
- **Stage 2 · 按编号复刻**：给产品卖点 + 爆款编号（如「按 A1 复刻 XX 产品」）→ 生成上下对比表（7 列×5 行）+ 9 镜分镜脚本（10 列×9 行，含机位景别 / 拍摄建议），写入每产品独立的飞书文档（文档二）。

## 依赖

- `yt-dlp`（需 Chrome cookies：`--cookies-from-browser chrome`）
- `crv`（视频理解 standalone exe，抽帧 + 接触印）
- `ffmpeg` / `ffprobe`（抽音频、关键帧截取）
- `openai-whisper`（中文旁白转录，需清代理下载模型）
- `lark-cli`（飞书 CLI，需 `--as user` 授权，读写飞书文档）

## 安装

将本目录放入 WorkBuddy 的 skills 目录：

```
~/.workbuddy/skills/douyin-feishu-breakdown/
```

重启 WorkBuddy 后，在对话里贴抖音链接即可触发 Stage 1；说「按 A1 复刻 XX 产品 + 卖点」触发 Stage 2。

## 说明

- 本仓库为单文件 Skill（`SKILL.md`）。`SKILL.md` 中引用的外部脚本 `extract_keyframes.py`、`sync_douyin_videos.py` 按 §3.4 / §8.15 说明，需置于实际运行工作区，不在本 Skill 目录内。
- 全自动链路依赖 Chrome cookies；不可用时回退「手输入模式」（贴千问 / AI 拆解文本，见 §6）。
- 飞书写入有较多 DocxXML 坑（图片上图下文、末尾插入铁律、串行写入等），已固化在 `SKILL.md` §8，照做即可。
