---
name: douyin-feishu-breakdown
description: 抖音爆款短视频的自动拆解+复刻全流程。用户贴抖音链接，自动下载视频、crv 抽帧画面机位识别、ffmpeg 抽音频 + whisper 旁白转录（中文错字人工校正），按「画面/文案/逻辑/借鉴」四维度 ×「开头/塑品/痛点/转化」四阶段结构化拆解，分配语义编号（[代号]-[品类]·[场景]·[风格]）写入飞书「爆款短视频拆解库」（文档一）。后续接新产品卖点后，按指定爆款编号复刻，生成上下对比表+分镜脚本续表（含机位景别+拍摄建议），按产品独立入库飞书（文档二）。支持全自动（默认）/ 手输入千问文本（降级）双模式，覆盖内容杠杆+一人公司效率路径。
---

# 抖音爆款拆解+复刻 → 飞书双文档全流程

## 1. 范式：双文档 + 语义编号

```
抖音爆款短视频（链接）
   │
   │  Stage 1：自动拆解（视频 → 19 值格 + 语义编号）
   ▼
[爆款短视频拆解库] 飞书文档一（每条爆款 = 一张表 + 语义编号头）
   │
   │  Stage 2：新产品 + 卖点 → "按 A1 复刻"
   ▼
[仿写产出] 飞书文档二（每产品独立一个飞书文档：上下对比表 + 9 分镜脚本续表）
```

- **语义编号**：`[代号]-[核心品类]·[主场景]·[风格]` 例 `A1-蜂蜜小鸡腿·夜宵追剧·治愈系`、`A2-无骨鸡爪·办公室解馋·爽感系`。代号顺序 A1/A2/A3……保证唯一，语义部分一眼可识别。
- 文档一/二皆**新建飞书文档**（不是单文档累计）。

## 2. 何时调用

- 用户贴 1~N 个抖音爆款链接 → 走 Stage 1 全自动（默认）
- 用户说"按 A1 复刻 XX 产品"+ 给卖点 → 走 Stage 2
- 用户贴千问/AI 拆解文本（手输入模式）→ 走 §6 降级路径
- 多品牌可扩展（语义编号天然支持跨品类批量调）

## 3. Stage 1：自动拆解（视频 → 文档一）

### 3.1 全自动链路命令

```bash
# 1) 下载抖音无水印视频（需 Chrome cookies）
yt-dlp --cookies-from-browser chrome \
  -o "E:/e/<workspace>/crv-out/<代号>/source.mp4" \
  "<抖音链接>"

# 2) crv 抽帧 + 接触印（画面机位识别）
crv "E:/e/<workspace>/crv-out/<代号>/source.mp4" \
    -o "E:/e/<workspace>/crv-out/<代号>" \
    --grid --why "按开头/塑品/痛点/转化四阶段分析画面机位+可借鉴爆点"

# 3) ffmpeg 抽音频供 whisper
ffmpeg -y -i "E:/e/<workspace>/crv-out/<代号>/source.mp4" \
    -vn -acodec pcm_s16le -ar 16000 -ac 1 \
    "E:/e/<workspace>/crv-out/<代号>/audio.wav"

# 4) whisper base 中文转录（必须清代理，见 §8.2）
env HTTPS_PROXY= HTTP_PROXY= ALL_PROXY= NO_PROXY=* \
  "/c/Users/Jungle Guo/.workbuddy/binaries/python/versions/3.14.3/python.exe" \
  -m whisper "E:/e/<workspace>/crv-out/<代号>/audio.wav" \
  --model base --language Chinese --output_format txt \
  --output_dir "E:/e/<workspace>/crv-out/<代号>"
```

**输出**：
- `frames/` 52 帧 + `frames.json`（带时间戳）
- `grids/grid_01~06.jpg` 接触印（contact sheet）
- `audio.txt` whisper 旁白

### 3.2 解析四维度 × 四阶段（18 值格，去掉编号行——编号在 H1 标题显示）

读 `frames.json` + 接触印 + `audio.txt`，逐阶段填四维：
- **画面**：机位/主体/特写/字幕/B-roll
- **文案**：旁白原文（whisper 校正后）+ 屏幕字幕
- **逻辑**：钩子（稀缺/价格锚/类比/健康兜底）
- **借鉴**（满宽）：①②③④ 句式可复用创作建议

### 3.3 分配语义编号 + 写入飞书文档一

1. 读文档一所有 h1 标题（爆款语义编号）→ 选新代号（A1/A2/A3…）
2. 拼语义标签：`[品类]·[主场景]·[风格]`
3. 写入方式二选一：
   - **整篇重写**：`+update overwrite --content @bank_filled.xml`（用于首次建库或大幅调整）
   - **追加新爆款**：见 §3.3.1 末尾插入铁律（**必须先 fetch 拿末 h1 id，不要凭记忆**）
4. fetch + Python 校验 `<td><p>` 值格 0 空（期望 **18 值格**：5 元信息 + 12 维度×阶段 + 1 借鉴满宽）

### 3.3.1 末尾插入铁律（防位置错位·2026-08-20 靖哥哥反馈后追加）

**错误做法**：用上一轮会话里记下的「末 h1 id」（如 A2 的 id）作为插入点——如果上一条是用 `block_insert_after` 插入的，新块的 id 通常跟「上一轮以为的末 h1」不匹配，新块会插到老 H1 之前/或 A2 表格之前，造成 H1 后没接自己的表格。

**正确做法（每次追加前必做）**：

```bash
# 1. 先 fetch 拿真实末 h1 id（文档顺序流的最后一个 h1）
env HTTPS_PROXY= HTTP_PROXY= ALL_PROXY= lark-cli docs +fetch --doc <TOKEN> --detail with-ids \
  | python -c "
import sys, json, re
d = json.loads(sys.stdin.read())
c = d['data']['document']['content']
last = None
for m in re.finditer(r'<h1[^>]*id=\"([^\"]+)\"[^>]*>([^<]*)</h1>', c):
    last = (m.group(1), m.group(2))
print(last[0] if last else 'NONE')
"

# 2. 把新 H1 插到末 h1 之后
lark-cli docs +update ... block_insert_after --block-id <末 h1 id> --content @A4_H1.xml

# 3. 再把新 table 插到「刚插入的 H1」之后
# （H1 id 可以从步骤2返回的 result.data 取，或立刻再 fetch 一次）
lark-cli docs +update ... block_insert_after --block-id <新 H1 id> --content @A4_table.xml

# 4. 最后 fetch 校验: 三个 h1 + 三张表交错出现，无错乱
```

**插入顺序铁律**：新 H1 必须在 新表格之前；新 H1 必须 紧接上一条爆款的「末尾块」(末 table 而非末 h1 之后)。

**常见陷阱**：
- 上一条插入命令返回的 `result.data[0]` 是 H1 id，但实际"末尾块"是上一条爆款的**表格**——所以新 H1 应插到上一条爆款的「末 table」之后，而非上一条的「H1」之后
- 简单做法：把上一条爆款的「末 table id」作为新 H1 的插入点 → 实战中复刻产品也用同样方法

### 3.4 关键画面嵌入主表（ffmpeg · Stage 1.5，默认开）

**默认开启** —— 每个爆款入库都跑，把 4 张关键帧嵌进主表「画面」行的 4 阶段格，结构是「**上图下文**」：同一 td 内 `<p><img/></p>` 在上 + `<p>文字</p>` 在下（纵向堆叠），**5 列结构不变**。

**为什么上图下文而不是 9 列横排**：飞书 DocxXML **不支持同一 `<p>` 内 inline `<img>` + 文本混排**（会自动丢 text，验证过 3 种写法）——但**支持同一 td 内「图 p + 文字 p」两个独立 p 块上下叠放**（文字不会被吞，2026-08-21 实测 A1 成功）。因此无需扩成 9 列，保持原始 5 列即可，图片在文字上方，更符合中文"先看图再读字"的阅读习惯。

**前置**：`ffmpeg` + `ffprobe` 在 PATH。

**脚本**：`extract_keyframes.py`（已固化在项目，路径 `E:\WorkBuddy\<workspace>\extract_keyframes.py`）
- 输入：`<video.mp4> <out_dir>`
- 内部：`ffprobe` 拿时长 → `ffmpeg` scene detection 找切换点（阈值 0.30）→ 四等分时间轴（0-25% / 25-50% / 50-75% / 75-100%）映射四阶段 → 每阶段取区间内首个切换点（无则取区间中点）→ `ffmpeg -ss <t> -frames:v 1 -q:v 2` 截 4 张 jpg
- 输出：`<out_dir>/1_开头.jpg 2_塑品.jpg 3_痛点.jpg 4_转化.jpg`

**目标表结构（5 列 · 上图下文）**：

```
| 维度 | 开头（0-5s） |        | 塑品（5-13s） |       | 痛点（13-22s） |       | 转化（22-29s） |       |
|     cs=2            cs=2           cs=2           cs=2           |
| 画面 |  [图 td]  | [文案 td]  |  [图]   |  [文案] |  [图]   |  [文案] |  [图]   |  [文案] |
| 文案 |  占位     |  原文案    |  占位   |  原文案 |  占位   |  原文案 |  占位   |  原文案 |
| 逻辑 |  占位     |  原逻辑    |  占位   |  原逻辑 |  占位   |  原逻辑 |  占位   |  原逻辑 |
```

元信息 5 行（产品标题 / 链接 / 人群 / 情绪 / 视觉）+ 借鉴行：label 占第 1 列（colspan=1）、值跨后 4 列（colspan=4）；维度头 4 阶段各占 1 列；画面行每阶段 td 内 = 图 p + 文字 p 上下叠（上图下文）；文案/逻辑行同 5 列；借鉴行满宽（colspan=1 + colspan=4）。总值格 = 5 元信息 + 12 维度×阶段 + 1 借鉴 = **18 值格**。

**完整流程（2026-08-21 实测 A1 跑通）**：

1. 跑 `extract_keyframes.py` 得 4 张中文名 jpg
2. 复制为英文名 `kf1.jpg ~ kf4.jpg` 到 cwd（防 §8.12.B 中文路径上传不稳）
3. 先走 §3.3 流程：用 `block_replace --command block_replace --block-id <主表 id> --content @5col_table.xml` 把整张主表替换为 **5 列模板**（画面行 4 阶段 td 只写画面文字、暂不含图）——见 §5.1§B 5 列骨架
4. fetch + 找「画面」行 4 个**内容单元格**——注意飞书 **td 无 id、`<p>` 有 id**，所以定位的是每个阶段 td 内那段画面文字的 `<p>` block id（用 `>画面</p>` 定位行，再取各内容 td 的首个 `<p id>`）
5. 4 次**串行** `block_replace --block-id <画面文字 p id> --content @img_stageN.xml`，每个 p 块替换为 `<p><img path="@./kfN.jpg"/></p><p>该阶段画面文字</p>`（上图下文；**两条独立 p，文字不丢**）
6. fetch + 校验：画面行 4 阶段各含 1 `<img>` + 文字完整、文案/逻辑行 4 阶段文案完整
7. **不要整表重写带图**：`block_replace` 整张表时 `<img path>` 不会被上传（§8.14），必须用「先整表无图 + 再逐 p 注入图」的两步法

**§5.1§B 5 列 · 上图下文模板骨架**（A4+ 入库首选）：

```xml
<table>
<tr><td colspan="1" vertical-align="top"><p>产品标题</p></td><td colspan="4" vertical-align="top"><p>[填值]</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>链接</p></td><td colspan="4" vertical-align="top"><p>[填值]</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>目标人群</p></td><td colspan="4" vertical-align="top"><p>[填值]</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>情绪价值</p></td><td colspan="4" vertical-align="top"><p>[填值]</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>视觉呈现</p></td><td colspan="4" vertical-align="top"><p>[填值]</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>维度</p></td><td vertical-align="top"><p>开头（0-Xs）</p></td><td vertical-align="top"><p>塑品（X-Ys）</p></td><td vertical-align="top"><p>痛点（Y-Zs）</p></td><td vertical-align="top"><p>转化（Z-Ws）</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>画面</p></td>
<td vertical-align="top"><p>[填画面文字 开头]</p></td>
<td vertical-align="top"><p>[填画面文字 塑品]</p></td>
<td vertical-align="top"><p>[填画面文字 痛点]</p></td>
<td vertical-align="top"><p>[填画面文字 转化]</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>文案</p></td>
<td vertical-align="top"><p>[填文案 开头]</p></td><td vertical-align="top"><p>[填文案 塑品]</p></td><td vertical-align="top"><p>[填文案 痛点]</p></td><td vertical-align="top"><p>[填文案 转化]</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>逻辑</p></td>
<td vertical-align="top"><p>[填逻辑 开头]</p></td><td vertical-align="top"><p>[填逻辑 塑品]</p></td><td vertical-align="top"><p>[填逻辑 痛点]</p></td><td vertical-align="top"><p>[填逻辑 转化]</p></td></tr>
<tr><td colspan="1" vertical-align="top"><p>借鉴 / 可复用度</p></td><td colspan="4" vertical-align="top"><p>[填借鉴满宽]</p></td></tr>
</table>
```
（画面行 4 阶段 td 先只写画面文字；图片在 §3.4 流程第 5 步逐 p 注入为「上图下文」）

## 4. Stage 2：按编号复刻产品（卖点 → 文档二）

### 4.1 输入

- 爆款编号（如 `A1` 或完整 `A1-蜂蜜小鸡腿·夜宵追剧·治愈系`）
- 产品卖点（任选或多选）：
  - 规格（袋装数/整箱数/克重）
  - 口味（甜/辣/咸 + 对比描述）
  - 工艺（旋风吊烤/卤制/冻干）
  - 核心视觉钩子（大根/裹料/红油/挂壁）
  - 健康兜底（低脂/高蛋白/不胖/无添加）
  - 价差钩子（南超贵 vs 线上便宜）
  - 主打场景（夜宵/追剧/下酒/办公室/聚餐）
  - 目标人群

### 4.2 仿写规则

**保留原爆款**：
- 四阶段节奏（开头→塑品→痛点→转化）
- 价差钩子位置
- 大根+裹料特写结构
- 健康兜底收尾

**定向替换**：
- 开头钩子（场景痛点）
- 视觉点（颜色/质感/动作）
- 字幕全屏大字
- 道具氛围（案盘/酒壶/木桌等）
- 口感类比（跨品类类比匹配新口味）
- 文案语气（治愈系↔辣系↔爽感系）

### 4.3 产出（每产品独立飞书文档）

**表 1 · 上下对比表（7 列 × 5 行）**

| 阶段 | 画面·A1 | 画面·仿写 | 文案·A1 | 文案·仿写 | 逻辑·A1 | 逻辑·仿写 |
|---|---|---|---|---|---|---|
| 开头/塑品/痛点/转化 | 各阶段 A1 原文 | 各阶段仿写 | 同 | 同 | 同 | 同 |
| 借鉴·A1 / 差异·仿写 | colspan=6 满宽 |  |  |  |  |  |

**表 2 · 分镜脚本续表（10 列 × 9 行）**

| 分镜 | 阶段 | 秒数 | 画面 | 机位景别 | 旁白 | 字幕 | BGM节点 | 拍摄建议 | 出货意图 |
|---|---|---|---|---|---|---|---|---|---|
| 1~9 | 开头×2 塑品×2 痛点×2 转化×3 | 00:00-00:42 | 镜头描述 | 中景/特写/微距/俯拍 | 旁白文 | 屏幕字幕 | 第 N 秒 | 布光/道具/景深/帧率 | 痛点/钩子/转化 |

文档二 `+create` 时 XML 骨架参考 `demo_production.xml`（见 §5.2）。

## 5. 飞书骨架 XML 速查

### 5.1 文档一·爆款拆解库（首次建 + 每次 overwrite）

```
<title>爆款短视频拆解库（灵感源）</title>
<h1>使用说明</h1><p>本库是所有抖音爆款短视频的原理与灵感来源……</p>
<h2>编号规则</h2>
<p>格式：[代号]-[核心品类]·[主场景]·[风格]</p>
<p>示例：A1-蜂蜜小鸡腿·夜宵追剧·治愈系</p>
<p>复刻调用：「按 A1 复刻 XX 产品」—— 从本文库读取 A1 全量拆解，结合产品卖点输出仿写脚本与分镜脚本。</p>
<h1>[代号]-[核心品类]·[主场景]·[风格]</h1>
<table>**9 列 × 10 行**（5 元信息 + 1 维度头 + 3 维度行×4 阶段 × 图|文双格 + 1 借鉴满宽）；编号已在 H1 显示故去掉"编号"行</table>
```

**字段映射**（2026-08-21 升级：每阶段横向双格 图|文）：
- **H1 标题**：爆款语义编号（如 `A1-蜂蜜小鸡腿·夜宵追剧·治愈系`，飞书左侧目录自动出现一级类目）
- 元信息 5 行（满宽 colspan=1+4）：产品标题 / 链接 / 目标人群 / 情绪价值 / 视觉呈现（**不含"编号"行**）
- 维度头 1 行：维度 + 4 阶段格（每阶段占 1 列，含时间区间）
- **画面行**（关键帧嵌入·上图下文）：label 占 1 列 + 4 阶段各 1 列；每阶段 td 内 = `<p><img></p>` + `<p>画面文字</p>` 上下叠（图在上、文字在下，5 列）
- **文案行 / 逻辑行**：同 5 列结构；各阶段 1 列填文案/逻辑
- 借鉴 1 行满宽（colspan=1+4）
- 总值格 = 5 元信息 + 12 维度×阶段 + 1 借鉴 = **18 值格**

**§A 5×10 旧模板（无图）**：A1/A2 仍为旧 5×10（无图），可后续升级为 §B 上图下文；新爆款（A4+）统一用 §B 5 列上图下文模板。

**§B 5 列 · 上图下文模板骨架**（A4+ 首选，详见 §3.4 §5.1）：
见 §3.4 末尾（§5.1§B）完整 XML 模板块。

### 5.2 文档二·仿写产出（每产品独立）

```
<title>[品牌·产品] 仿写产出（按 [编号] 复刻）</title>
<p>本表是按 A1-... 复刻 XX 产品的对比产出……</p>
<h2>调用的爆款</h2><p>A1-...</p>
<h2>产品卖点</h2><p>• 规格 • 口味 • 工艺 ...</p>
<h2>一、上下对比表</h2><table>7 列 × 5 行（4 阶段 + 借鉴/差异满宽行）</table>
<h2>二、仿写分镜脚本</h2><table>10 列 × 9 行（含机位景别+拍摄建议）</table>
```

## 6. 降级路径：手输入模式（千问/AI 拆解文本 → 飞书）

当全自动链路不可用（whisper 模型下不到 / crv 跑不通 / 抖音下不了）时回退：

1. 用户贴千问/AI 拆解文本（含黄金开头/画面/文案/逻辑/借鉴）
2. 按 §3.2 的 18 值格结构化提取
3. 写入文档一（用 §5.1 骨架：H1 标题显示编号 + 5×10 表格，标"手输入模式"备注）
4. 文案维度用屏幕字幕+千问文本，不依赖 whisper

## 7. 执行 SOP

| # | 步骤 | 工具 | 备注 |
|---|---|---|---|
| 1 | 环境探测 | `which lark-cli crv ffmpeg yt-dlp` + whisper import 检查 | 全绿才走 Stage 1 |
| 2 | 视频下载 | `yt-dlp --cookies-from-browser chrome` | 失败 → §6 手输入 |
| 3 | 抽帧+接触印 | `crv --grid` | crv 是 exe，whisper 检测失效正常（见 §8.1） |
| 4 | 抽音频 | `ffmpeg -vn -acodec pcm_s16le -ar 16000` | 16k 单声道 wav |
| 5 | whisper 转录 | `env HTTPS_PROXY= ... -m whisper --model base` | 必须清代理（§8.2） |
| 6 | 解析 18 值 | 读 frames.json + grids + audio.txt | whisper 错字按 §8.5 校正 |
| 7 | 分配语义编号 | 读文档一现有编号 → 新代号 | 命名规则见 §1 |
| 8 | 写入文档一 | `lark-cli docs +update overwrite --content @bank_filled.xml` | 绕 7892 代理（§8.4） |
| 9 | 校验 0 空 | fetch → python 正则 `<td><p>` 数空 | labels 集合过滤 |
| 10 | Stage 2 输入产品 | 用户给编号+卖点 | |
| 11 | 仿写 7×5 + 10×9 | 按 §4.2 规则定向替换 | |
| 12 | 写入文档二 | `lark-cli docs +create --doc-format xml --content @demo_production.xml` | 文档二首次 +create，每产品新建 |
| 13 | 校验+present | fetch → present_files | |

## 8. 关键坑（务必规避）

### 8.1 crv 是 standalone .exe（PyInstaller 打包）
读不到系统 site-packages 里的 whisper → crv 永远报"no existing subtitles"。
**解决**：自己 ffmpeg 抽音频 + 用装好的 openai-whisper 转。**不要试图让 crv 自己转**。

### 8.2 whisper 模型需清代理下载
sandbox 默认走 `127.0.0.1:7892` 不可达。
**必须**前缀：`env HTTPS_PROXY= HTTP_PROXY= ALL_PROXY= NO_PROXY=*`

### 8.3 crv 路径错位
crv 是 Windows Python，把类 Unix 路径 `/e/...` 当 `E:\e\...`。
**实际产物路径**：`E:\e\WorkBuddy\<workspace>\crv-out\<代号>\`
**解决**：所有 crv/yt-dlp/ffmpeg 路径用 `E:/e/WorkBuddy/...` 或 `E:\\e\\...`。

### 8.4 lark-cli fetch/overwrite/block_replace 需绕代理
`+create` 走 docx 端点正常，但 fetch/overwrite/block_replace 走 docs_ai 受 7892 代理影响。
**所有写操作前缀**：`env HTTPS_PROXY= HTTP_PROXY= ALL_PROXY=`

### 8.5 whisper base 中文识别常见错字（必须人工校正）
- "鸡水根" → 鸡翅根
- "中文伪大" → 最伟大 / 真正
- "蜂蜜雜鸡" / "红蜜雜鸡" → 蜂蜜炸鸡
- "线红掉口" → 鲜嫩紧实
- "商超败的可老贵" → 商超卖的可老贵
- "单线用的" → 咱选用的
- "伤伤伤败" → 商超卖得

**校正策略**：与屏幕字幕（grids 接触印里能读到的）交叉验证，保留原意+修正关键错字。

### 8.6 串行写入 + 单格重试
`block_replace` 必须串行（一行一条命令），并行会因版本号竞争致 cell id 失效。
单格瞬时 FAIL：偶发无规律，重试一次即可。

### 8.7 复制表后 cell id 重排（扩表专属）
文档一扩表用 `block_copy_insert_after` 后，飞书会**异步重分配部分子 cell id**。
**必须**复制完成后再 fetch 一次拿权威 cell id 再写。

### 8.8 crv 输出目录必须全新（不能含已存在文件）
crv 看到 `-o` 目录里已有任何文件（哪怕只是 source.mp4）就拒绝跑并报"previous analysis"。
**解决**：输出路径必须用**全新子目录**（如 `a2/crv`），源 mp4 放 `a2/source.mp4` 与 crv 输出目录分离。

### 8.9 block_insert_after 不是幂等
**不要重发同一条 `block_insert_after` 命令**！连发两次 = 插入两份。失败重试前先 fetch 校验；确认已插入则不再重发。
补救：用 `block_delete --block-id h1id,tableid`（逗号分隔）一次删掉重复段。

### 8.10 block_insert_after 插入位置错位（拼记末 h1 失效）

**症状**：追加 A3 时把 block_insert_after 的 `--block-id` 设成会话记忆里的"A2 H1 id"，结果 A3 整段插到 A2 表格之前，导致 A2 H1 后没接自己的表格、A3 H1 与 A3 表格也错位。

**根因**：上一条是用 block_insert_after 插入的，**新块的 block id 在父 h1 之后才稳定**，上一轮"拼接记忆的"末 h1 可能是表格的 id 或父 h1 id，导致新块插到老 h1 旁。

**救法（2026-08-20 靖哥哥反馈后）**：
1. 用 `lark-cli docs +update block_move_after --block-id <目标位 h1> --src-block-ids <错位 src>` 把错位的块挪到正确位置
2. 接下来**每次追加前强制 fetch 拿真实末 h1 id**（详见 §3.3.1）

### 8.11 block_move_after 块重排（修复错位用）

参数：
```
--block-id  <锚点 block id>     ← 移到该 block 之后
--src-block-ids <src id list>  ← 逗号分隔，要移动的源块
```

2026-08-20 修复 A2 表格错位：把 A2 表格（src）移到 A2 H1（block-id）之后 → 一次命令完成重排。

**注意**：移动后 block id 不变，但相对顺序变了；下一次操作前要立刻再 fetch 拿最新顺序。

### 8.12 关键画面截图（Stage 1.5）三个坑

**A. lark-cli `block_insert_after --content @./xxx.xml` 会把 XML 拆成裸 p**
- 表现：插入结果含 2 个 `<p><?xml...?><docx>...</docx></p>` 裸 p 块夹住实际 table
- **必须 fetch 后立刻 `block_delete --block-id 裸xmlid1,裸xmlid2`** 清掉（block_delete 支持逗号分隔多 id，见 §8.11）
- 校验：fetch 后 table 应紧贴前一个 block，裸 xml p 数 = 0

**B. 中文文件名 `<img path="@./1_开头.jpg">` 上传后可能乱码**（Windows 路径编码 + lark-cli 内部转码）
- 复制为英文名 `kf1.jpg ~ kf4.jpg` 到 cwd 再写 XML

**C. fetch 后 `image id` 全部更新为飞书内部 box src**，原 `@local.jpg` 路径消失
- 校验：`<table id>` 内 4 个独立 `<img id=...>` 即成功

**D. 关键画面脚本需 Python 调 ffmpeg/ffprobe subprocess**
- 必须用 absolute 路径调 3.14.3 managed python（与 whisper 一致）
- ffprobe/ffmpeg 通过 PATH 找，Git Bash 环境下可见

### 8.13 飞书 DocxXML 不支持「同 p 内」img+text 混排

**严禁** `<p><img/>text</p>`（同 p 内 img 紧跟 text）——飞书会自动吞掉 text，只留 img。验证过 3 种写法（inline、br、nospace）全丢 text。

**正确结构（上图下文·5 列）**：同一 td 内放**两个独立 p 块**——`<p><img/></p>` 在上 + `<p>文字</p>` 在下（纵向堆叠）。飞书支持「图 p + 文字 p」上下叠放，**文字不会被吞**（2026-08-21 实测 A1 成功）。无需扩成 9 列，保持原始 5 列即可。

**注入方式**：飞书 **td 无 id、`<p>` 有 id**——用 `block_replace --block-id <画面文字 p id>` 把该 p 块替换为「图 p + 文字 p」两段。整表 block_replace 时 `<img path>` 不上传（见 §8.14），须「先整表无图 + 再逐 p 注入图」两步法。

### 8.14 block_replace 整张表重写必须保留 img src

`block_replace --block-id <table id> --content <new table>` 整张表重写时：
- 已转换的 `<img id="..." src="YdAObywAfouqAmxYsENcuZXDnVe">` 字符串**必须原样写到新 XML**
- 否则图就丢了（src 没写入任何地方 → 飞书不知道指哪）

源码模板留底：fetch 时把 `<img id="...KfX.jpg" src="...">` 整段复制到新 XML 的对应格；不要试图简化。

### 8.15 爆款视频批量落盘 + 飞书插入规范（2026-08-21 新增）

**脚本**：`E:\WorkBuddy\2026-08-19-09-12-44\sync_douyin_videos.py`（幂等、可复用）

**需求**：①所有爆款视频存到 `E:\hot video douyin\`，文件名严格按文档命名规则 `[代号]-[核心品类]·[主场景]·[风格].mp4`（即 H1 标题 + .mp4）；②已保存视频以文件块插入对应飞书文档，定位到各视频「原有链接」p 块之后。

**流程**：
1. `lark-cli docs +fetch` 文档一 → 解析所有 H1 爆款（编号=H1文本、链接 p-id、抖音 url）
2. 下载：`yt-dlp --cookies-from-browser chrome` → `E:\hot video douyin\<编号>.mp4`（本地已存在则跳过）
3. 插入：复制为英文名临时副本（防中文路径乱码）→ `<source path="@./eng.mp4" name="中文编号.mp4"/>` → `block_insert_after --block-id <链接p-id>`
4. 幂等：飞书链接 p 后已有 `mime="video/mp4"` 块则跳过插入

**已验证结论（A1 实测 2026-08-21）**：
- 飞书 file 块语法：`<source path="@./x.mp4" name="显示名.mp4"/>`（独立块，飞书自动包 `<figure view-type="Preview">`，mime=video/mp4 可播放）
- 视频块可插入 **table cell 内** 链接 p 之后（同 `<td>`），位置精准、不破坏表格
- 中文名不乱码：上传用英文名临时副本 + `name` 属性填中文正式名
- Python `subprocess` 调 lark-cli/yt-dlp **必须 `bash -c` 包装**（Win CreateProcess 不解析 .cmd/脚本扩展名，裸调用 FileNotFoundError）

**用法**：
```
python sync_douyin_videos.py            # 全量同步
python sync_douyin_videos.py --only A2  # 只处理 A2
python sync_douyin_videos.py --dry      # 仅打印计划不执行
```

## 9. 权限

需飞书 `base:block:read` + 编辑权；写入用 `--as user`。

## 10. 何时建议固化/调用

- 触发词：抖音爆款、拆解、复刻、爆款短视频、仿写、分镜、产品文案、按 A1 复刻、爆款公式、爆款拆解库、语义编号
- 触发词（关键画面·Stage 1.5）：截图、关键画面、插图、关键帧、提取画面、截图到飞书
- 输入：抖音链接（首选全自动） / 千问拆解文本（降级手输入） / 产品卖点+编号（Stage 2）
- 输出：飞书文档一（编号库，可长期滚动）+ 飞书文档二（每产品一个，独立）