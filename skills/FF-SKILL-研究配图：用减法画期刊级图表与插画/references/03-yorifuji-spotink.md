# 流派 03：拟人二色胶印编辑派（寄藤文平）

> **代表来源**：寄藤文平（グラフィックデザイナー / アートディレクター）《元素生活》（化学同人, 2009）、《大人たばこ養成講座》、《絵と言葉の一研究 「わかりやすい」デザインを考える》（美術出版社, 2014）、《ウンコはどこへ行く、何をする》。
> **指定渲染路线**：**Nano Banana 3 直出完整简体中文出版级图解**（二色网点胶印小人 + 全部简体中文一次生成；出图后逐字核验错字与关键原词无遗漏）。

## 1. 大师级哲学内核

寄藤文平在访谈里说过两句一针见血的话：
1. **“厳密に正確でなくてもいい（不必处处死板精确）”**：文字已经说清的事，你画一张 100% 写实照片，读者只会觉得“知道了你好啰嗦”。反倒是一个带点夸张、留点小破绽的趣味比喻，会让人停下来“咦？”一声，**认知之门就在笑出来的那一秒打开了**。
2. **“誰かが語っているように見える構成（让人感觉有人在对你讲故事）”**：不是冷冰冰的说明书，而是有个活人小角色替你演一遍你的窘态（满头大汗在矮山顶绕圈、瞪着熊猫眼死盯凌晨 3:30 的闹钟），你一眼就照镜子看到了自己。

## 2. 视觉基因与硬性规范（二色刷り / 胶印网点美学）

- **色彩铁律（严格二色 + 墨黑）**：
  - 纸底：无缝纯白 **`#FFFFFF`**（或极微暖道林纸感 `#FCFBF7`，需与 HTML 一致）。
  - 墨黑线稿：**`#1F2937`**（等粗圆润钢笔线，轻微手绘温度，绝无尖锐冷硬感）。
  - **第一专色（旧常态 / 背景 / 山体 / 稳态）**：低饱和灰蓝/靛青 **`#2B4C7E`**（用细密**网点 halftone dot** 平涂制造日本平装书印刷质感！）。
  - **第二专色（痛点 / 转折 / 警告 / 新工具亮点）**：温暖朱红橙 **`#E05A3A`**（占比控制在全图 10%～15%，只点在最关键的小道具、虚线箭头、问号、旗帜上）。
- **角色设计铁律（寄藤式极简小人）**：
  - 极简圆头白身、无多余五官与服饰细节，**全部情绪靠眉毛弧度、汗滴、肢体动作和小道具传递**（钝锯、小红旗、问号、发烫的笔记本、黑眼圈、举手招摇）。
  - **同一个画面里用 2～3 个连续动作的小人演出“痛点 → 犹豫 → 突破”的左→右时间线**，比抽象图表省 10 倍解释成本！
- **文字层（HTML 叠加）规范**：
  - **顶部**：一句大白话问句标题 + 右上角极小流派/主题短标；下压一条干净的 `2px` 墨黑细横线。
  - **主体上下**：**零方框、零阴影、零气泡**！上方一排放 **`① ② ③` 实心圆标 + 一行短结论 + 一行大白话**；下方对应位置画一条同色 `2.5px` 细底杠 + 短小结（刚好跟 3 个小人的故事线垂直对齐）。

## 3. Nano Banana 专用生图 Brief 模板（直接复制改场景）

```text
Generate a genuine Japanese editorial zukai (図解) book illustration inspired by the charming minimalist visual style of Bunpei Yorifuji (元素生活) and popular Japanese print books (二色刷り / 2-color spot-ink print).
NOT a realistic watercolor landscape, NOT a Scientific American cutaway, NOT 3D rendering!
Visual craft: crisp uniform dark charcoal ink outlines (#1F2937), charming simple rounded minimalist white stick-figure characters with funny expressive faces and body language, flat 2-color Japanese risograph/spot-ink fills with subtle light halftone dot shading on a pure seamless flat #FFFFFF white background.
Strict color palette: dark ink (#1F2937), muted slate-blue (#2B4C7E) for the familiar/old state, and warm vermilion-orange (#E05A3A) ONLY for the turning point, warning icon, dashed path, or highlight tool.
Composition (16:9 wide horizontal, left-to-right storytelling with generous pure #FFFFFF margins top and bottom for Chinese labels):
- LEFT: [旧习惯/痛点场景：写清小人动作、表情、汗滴与搞笑道具，如 frantically running in circles holding a blunt saw and a tiny red flag]
- MIDDLE: [犹豫/转折/下坡低谷：写清小人犹豫动作、小问号图标、朱红色虚线箭头路径]
- RIGHT: [突破/新状态：写清放松微笑的小人动作与鲜明高度/轻松度反差]
Strict negative constraints: ZERO text, ZERO letters, ZERO numbers, ZERO speech bubble words, zero borders, zero 3D realism, zero gradients, zero drop shadows.
```

## 4. 经典场景改造库（以后直接套）

| 抽象概念 | 寄藤式幽默小人隐喻（左 → 中 → 右） |
| :--- | :--- |
| 假勤奋 vs 换工具 | 拿钝锯在矮山顶绕圈冒汗 → 抓头犹豫走朱红虚线下坡 → 站高山顶挥发光新工具微笑 |
| 心理账户（15 元熬夜） | 轻松微笑单手端奶茶（小钱） → 箭头过渡 → 凌晨 3:30 熊猫眼狂敲电脑+大闹钟尖叫 |
| AI 上下文腐烂 | 清爽小人端着 1 张纸条 → 纸条堆成摇摇欲坠高塔压弯腰 → 拿剪刀修剪只留关键卡片 |
| 无能老板驾驭天才下属 | 小人自己埋头搬砖累趴 → 切换成戴小领带指挥 → 旁边三臂机器人刷刷干活递成品 |

## 5. 交付前大师级验收单

- [ ] **辨识度与笑点**：遮住所有文字，单看 3 个小人动作和表情，**外行 1 秒能看懂笑点与反转**。
- [ ] **二色胶印纯度**：全图严格守住墨黑 + 灰蓝网点 + 朱红点色，**没有混进写实阴影、3D 高光或第 4 种色**。
- [ ] **底图零乱码**：图片内部没有任何 AI 生成的假文字或怪异符号。
- [ ] **左→右叙事通畅**：小人顺序与上方 `① → ② → ③` 及下方 3 条色杠精准垂直对齐。
- [ ] **无废框**：纯白纸面通透干净，没有给文字硬套圆角气泡框。
