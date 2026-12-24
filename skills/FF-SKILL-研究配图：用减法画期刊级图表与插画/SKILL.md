---
name: FF-SKILL-研究配图：用减法画期刊级图表与插画
description: 当用户说“用图解做一下”“做张图解”“日本图解”，或需要把观点、调研结论、商业模式、流程、数据或抽象概念做成出版级中文图解与期刊配图时激活。融合日本出版图解 7 大流派与 google-gemini/demolab research-visuals 减法规范，默认全部走 Nano Banana 3 直出完整简体中文出版级图解（含 HTTP 503 退避重试与逐字验错字）。不用于纯文字问答或 Telegram 宽表格外发（宽表渲染为高清图防裁断）。
---

# 研究配图与日本图解（Nano Banana 3 定版）

> **无感更新约定（v0.1.0）**：每次调用本技能时，若距上次自检超过 24 小时，顺手对比远端 `https://raw.githubusercontent.com/itsfengfeng/FF-community-skills/main/VERSION`；有新版则提醒或执行 `npx skills update`（或 `git pull`）。

> **定版说明（2026-12-24 枫枫拍板）**：
> - **取消默认 SVG 手绘方案**，全部图解统一走 **Nano Banana 3 直出方案**（本机通过内置 `image-generator` 子代理调用，一次直接生成包含完整简体中文、角色/材质、版式与印刷质感的出版级图解成图）。
> - **融合来源**：日本出版图解 7 大流派（见 `references/00～07`）+ Google `research-visuals` 减法与调用契约（见 `references/nano-banana-3.md`）。

## 1. 触发与工作流（收到“用图解做一下”直接跑）

1. **读路由表**：先读 [`references/00-routing-matrix.md`](references/00-routing-matrix.md)，按内容性质在 **7 大流派** 中选出最匹配的一派：
   - `01` **商业模型与交换派**（チャーリー / 図解総研《ビジネスモデル2.0図鑑》）→ 钱/货/信息多方流转、订阅制、平台机制
   - `02` **极简逻辑七母图派**（櫻田潤《図で考える。シンプルになる。》）→ 2×2 矩阵、树状拆解、根因深挖、优先级选型
   - `03` **拟人二色胶印派**（寄藤文平《元素生活》《大人たばこ養成講座》）→ 群聊科普、习惯效率、认知误区、冷幽默对比
   - `04` **科学写实解剖派**（《Newton》/ Google `research-visuals` 同源）→ 硬件/光路原理、处理流水线、地形与建筑横截面
   - `05` **大众见開き科普派**（日本文芸社《眠れなくなるほど面白い 図解》）→ 零基础小白、家长/孩子、10 秒看懂生活常识
   - `06` **一枚纸拓扑思考派**（久恒啓一『図解の技術』/ 永田豊志）→ 抽象概念的包含/交叉/分离/冲突/断裂闸门
   - `07` **新闻数据视觉派**（日経ビジュアルデータ / 東洋経済）→ 真数字对比、趋势、时间序列与估算口径
2. **读对应流派手册**：只读命中的那 1 份 `references/0X-*.md`（不必全读），严格按该流派的**色板、构图、质感、文案字数**起草 Nano Banana 3 生图 Brief。
3. **先锁原意锚点，再写死全部简体中文（直出成图）**：
   - **忠实原意铁律（严禁阉割关键信息）**：起草生图 Brief 前，先从原帖/素材里提取**“拿掉就丢灵魂或曲解原意”的核心锚点**——具体实体/模型名（如 `Grok`）、来源语种与场景、硬数字（如 `1.5 万赞`）、以及**支撑笑点/论点的原词原例**。**禁止为了控字数或过度自我审查，擅自把具体原词替换成空壳概括词**（例如把具体例词改成“抒情款 / 粗鲁款”）。若某原词真被生图模型审核拒答，如实回报并请用户拍板替代写法，绝不静默删改。
   - 把图上需要出现的**每一句简体中文标题、序号（`① ② ③`）、关键锚点与短标注**逐字放进英文提示词的 `Exact Chinese text to render VERBATIM` 块里，严禁写模糊概括。
   - **精炼不丢核**：总字数建议控制在 **≤ 80 个汉字**（宁可稍微放宽字数，也绝不砍掉关键实体、数字与原词），每条标注说人话、去学术腔。
4. **调用 Nano Banana 3 生成**（默认走内置 `image-generator` 子代理；参数契约见 [`references/nano-banana-3.md`](references/nano-banana-3.md)）：
   - **遇 `HTTP 503 UNAVAILABLE`**：**禁止立刻放弃或偷换成简陋 SVG**。等待 **10～20 秒**退避重试，最多重试 **2～3 次**；仍不可用才如实回报用户。
5. **亲眼逐字验收（缺一不可）**：
   - 必须用 `read_file` 打开生成的图片逐字核查：
     - **零遗漏关键锚点**（对照原帖核查：实体名、硬数字、关键原词一个没丢，未曲解原意）；
     - **零错字、零乱码、零漏字、零多余假字**；
     - 遮住文字也能 0.5 秒看懂视觉隐喻与流派气质（二色网点 / 剖面光路 / 见開き / 矩阵 / 圆与矢印）；
     - 配色克制、留白通透、无多余杂乱边框和阴影。
   - 发现单个错字或局部瑕疵时，优先用 `ImagePaths` 传入原图定向微调修正，不推倒重来。
6. **外发纪律（Telegram 场景）**：
   - 凡涉及 **超过 3 列的宽表格**，在 Telegram 里禁止裸发 Markdown 表格（会被横向裁断），一律渲染成高清表格图片单独发出。

## 2. 索引：全部参考手册与脚本

| 文件 | 用途 |
| :--- | :--- |
| [`references/00-routing-matrix.md`](references/00-routing-matrix.md) | 7 大流派总路由表、选型口诀与 503 退避重试协议 |
| [`references/01-charlie-bizmodel.md`](references/01-charlie-bizmodel.md) | 商业模型与交换派（チャーリー / 図解総研）大师手册 |
| [`references/02-sakurada-7models.md`](references/02-sakurada-7models.md) | 极简逻辑七母图派（櫻田潤）大师手册 |
| [`references/03-yorifuji-spotink.md`](references/03-yorifuji-spotink.md) | 拟人二色胶印派（寄藤文平）大师手册与 Brief |
| [`references/04-newton-cutaway.md`](references/04-newton-cutaway.md) | 科学写实解剖派（《Newton》/ 官方基准）大师手册与 Brief |
| [`references/05-nihonbungeisha-spread.md`](references/05-nihonbungeisha-spread.md) | 大众见開き科普派（日本文芸社）大师手册与 Brief |
| [`references/06-hisatsune-onesheet.md`](references/06-hisatsune-onesheet.md) | 一枚纸拓扑思考派（久恒啓一）大师手册 |
| [`references/07-nikkei-datajournalism.md`](references/07-nikkei-datajournalism.md) | 新闻数据视觉派（日経ビジュアルデータ）大师手册 |
| [`references/nano-banana-3.md`](references/nano-banana-3.md) | Gemini Nano Banana 3 API 契约与调用参数全量参考 |
| [`scripts/nb3.py`](scripts/nb3.py) | 官方附带 Python 标准库脚本（配 `GEMINI_API_KEY` 时备用） |
