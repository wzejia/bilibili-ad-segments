# B站视频广告段数据集 · 火花.cn

> 火花.cn（`xn--vnxu30b.cn`）检测结果的开放数据集。**2026-11-30 快照：30,444 个视频、33,277 个分 P、5,104 个广告植入段**，起止时间精确到秒。
>
> 许可：[CC BY-NC-SA 4.0](LICENSE) · 结果由 AI 自动判定，未经人工逐条复核 · 不含任何用户标识

## 这是什么

火花.cn 自动检测 B站视频里的广告植入段（口播广告、带货、商单），给出精确到秒的时间段，供网页查询和浏览器扩展自动跳过。检测分两步：规则引擎从弹幕、字幕、音频转写、视频简介、章节标题和置顶评论里筛出候选区间，再由大模型逐个精判并校准时间边界。

本仓库是这些检测结果的公开快照，可以直接拿来用，也可以当研究或评测的基准。

## 文件

| 文件 | 内容 | 行数 |
|---|---|---|
| [`pages.jsonl`](pages.jsonl) | 主数据。每行一个 JSON 对象，对应一个「视频 × 分 P」的分析结果，含无广告的 | 33,277 |
| [`segments.csv`](segments.csv) | 广告段平表，每行一个广告段，方便用表格软件看 | 5,104 |
| [`videos.csv`](videos.csv) | 每个视频一行，把各分 P 的结果汇总 | 30,444 |
| [`stats.json`](stats.json) | 本次快照的统计数字 | — |
| `excluded_bvids.txt` | 下架清单（见文末） | — |

CSV 是 UTF-8 编码、带 BOM、逗号分隔、带表头，用 Excel 或 WPS 双击就能正常显示中文。程序读取时，pandas 的 `read_csv` 可以直接读；用 Python 标准库的 `csv` 模块时，编码请写 `utf-8-sig`。以 `=`、`+`、`-`、`@` 开头的文本单元格（全角的也算）在前面加了一个单引号，防止表格软件把它当公式执行；需要原值请读 `pages.jsonl`。

## 字段

`pages.jsonl` 每行的结构：

| 字段 | 类型 | 说明 |
|---|---|---|
| `bvid` | string | 视频 BV 号 |
| `page` | int | 分 P 序号，从 1 起。时间是该分 P 自身的播放时间（秒） |
| `segments` | array | 广告段列表，按时间先后排列；无广告时为 `[]` |
| `segments[].start` / `end` | number | 广告段的起、止时间（秒） |
| `segments[].brand` | string | 品牌，模型给出的规范写法；识别不出时为空串（约 19%） |
| `segments[].product` | string | 商品或服务名 |
| `segments[].info` | string | 一句话卖点 |
| `whole_suspect` | bool | `true` 表示这一分 P 至少有一段的长度达到分 P 时长的九成以上，被判为「整条都像广告」。这类段不下发，不在 `segments` 里，此时 `segments` 为空 |
| `duration_sec` | number \| null | 分 P 时长（秒）；未知为 `null` |
| `page_count` | int | 视频的分 P 总数。仅在已知时出现 |
| `title` | string | 检测时记录的视频标题，**最长 60 个字符，可能被截断**（约 1,200 行达到了这一上限） |
| `detected_at` | string | 这条结果对应的那次检测的时间，`YYYY-MM-DD HH:MM:SS`，北京时间 |
| `channel` | string | 结果来自哪条检测渠道，见下表 |
| `pinned_ad` | bool | 检测时视频是否有带货置顶评论。为 `true` 而 `segments` 为空的分 P 见「使用前请读」第 3 条 |
| `tname` | string | B站分区名。仅在已知时出现 |
| `pubdate` | int | 视频发布时间，Unix 秒。仅在已知时出现 |

`channel` 的取值：

| 值 | 含义 | 本次页数 |
|---|---|---|
| `watch` | 监测池：对已收录 UP 主的新视频主动检测 | 23,691 |
| `hot` | 热榜视频 | 5,971 |
| `web` | 用户在火花.cn 网页上查询 | 2,369 |
| `backfill` | 历史视频回填 | 865 |
| `comment` | 用户在评论区 @ 机器人触发 | 320 |
| `subscription` | 用户订阅的 UP 主发了新视频，主动检测 | 56 |
| `message` | 用户私信触发 | 4 |
| `admin` | 管理台复核 | 1 |

`segments.csv` 的列：`bvid, page, start, end, brand, product, info, title, detected_at`。

`videos.csv` 的列：`bvid, title, page_count, pages_analyzed, pages_with_ads, segments, first_detected_at, last_detected_at, channels, tname`。其中 `pages_analyzed` 是数据集里这个视频有几个分 P 的结果，`channels` 是涉及渠道，用 `+` 连接。

## 概况

- **规模**：30,444 个视频，其中 4,302 个检出广告；33,277 个分 P 里 4,360 个带广告段；共 5,104 个广告段。
- **时间跨度**：结果对应的检测时间从 2026-06-25 到 2026-11-30。
- **段长**：中位数 42 秒，九成分位 112 秒，九十九分位 301 秒。
- **多 P 视频**：622 个；2,870 行是第 2 P 及以后的分 P。
- **整条疑似**：243 个分 P 带有 `whole_suspect: true`。
- **字段覆盖**：`product` 和 `info` 约 93% 非空，`brand` 约 81% 非空。
- **出现最多的品牌**：转转、神奇小鹿、妙界、爱回收、京东、使命召唤手游、拼多多。

## 使用前请读：口径与限制

1. **AI 判定，没有人工逐条复核。** 有误判和漏判。数据里不区分哪些经过人工确认。
2. **`segments` 为空不等于确定没有广告。** 阴性结论只基于检测时拿到的输入（字幕、音频转写、弹幕、简介等），基于字幕的检测发现不了只在画面或声音里出现的广告。
3. **挂着带货置顶评论、却没定位到广告段的分 P，读起来和「无广告」一样。** 共 1,359 行：`pinned_ad` 为 `true`，`segments` 为空。可能是口播里确实没有广告、广告只在置顶链接里，也可能是漏报。需要干净的「无广告」样本时，把 `pinned_ad` 为 `true` 的行排除或单独看待。
4. **多 P 视频可能只有一部分分 P 有结果。** 622 个多 P 视频里有 178 个缺分 P，合计 1,229 个分 P 没有结果（当时没字幕、超出检测的页数范围、检测失败或超时等）。`page_count` 是分 P 总数，对照实际出现的 `page` 就能看出缺了哪些。缺的分 P 没有结论，不算没广告。
5. **没被分析的视频不在数据集里。** 大约另有 2.2 万个视频因为没有字幕、当时也没做音频转写而被跳过；另有不到 100 个视频因为检测失败、超时或输入不完整而没有结论。它们既不算有广告，也不算没广告。
6. **同一分 P 以最近一次成功检测为准。** 被重复检测过的视频只保留最新结果。
7. **时间边界是模型估计值。** 典型误差在几秒以内；有 2 个分 P 的段终点比分 P 时长多出 2 到 4 秒。
8. **这不是 B站的官方数据**，和视频作者、品牌方都没有关系。「恰饭」与否的判断带有主观成分。
9. 视频标题归原作者所有。本许可覆盖的是本数据集的编排与检测结果。

## 怎么用

查某个视频的广告段：

```python
import json

bvid, page = "BV1xx411c7UA", 1   # 换成你要查的 BV 号和分 P 序号
for line in open("pages.jsonl", encoding="utf-8"):
    row = json.loads(line)
    if row["bvid"] == bvid and row["page"] == page:
        print([(s["start"], s["end"], s["brand"]) for s in row["segments"]])
```

只想要有广告的部分，直接读 `segments.csv`。

## 来源与引用

数据由火花.cn 的检测服务产生。使用时请署名「火花.cn」并注明使用的快照日期，例如：

> 火花.cn. B站视频广告段数据集（2026-11-30 快照）[DS]. https://github.com/wzejia/bilibili-ad-segments

## 更新与下架

- **更新**：不定期发布新快照，每次整体替换数据文件，并在本文件顶部更新快照日期与数量。
- **下架**：如果你是视频作者或品牌方，希望把自己的视频从数据集里移除，请通过[火花.cn 关于页](https://xn--vnxu30b.cn/about)列出的联系方式（B站私信机器人账号）说明 BV 号。确认后该视频会加入 `excluded_bvids.txt`，从下一版起不再包含。已经发布的旧快照不会被回溯修改。

## English

An open dataset of sponsored (ad) segments in Bilibili videos, produced by the automated detection service at 火花.cn (huohua.cn). Snapshot of 2026-11-30: 30,444 videos, 33,277 pages, 5,104 segments with second-level start and end times, brand, product and a one-line note. Pages with no ads detected are included with an empty `segments` list. Results are AI-generated and not individually human-reviewed. No user identifiers are included. License: CC BY-NC-SA 4.0. Two things to know before treating an empty `segments` list as "no ad": 1,359 pages have a pinned sponsored comment (`pinned_ad: true`) but no located segment, and 178 of the 622 multi-part videos have results for only some of their pages (compare `page` with `page_count`). Field descriptions are in Chinese above.
