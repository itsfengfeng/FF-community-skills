# 流派 04：科学写实解剖派（《Newton》/ Google `research-visuals` 同源）

> **代表来源**：科学杂志《Newton（ニュートン）》（ニュートンプレス）、学研科学图鉴、以及 Google DeepMind `research-visuals` 官方演示样片（EUV 光刻机光路、涡扇发动机剖面、大西洋洋流 3D 切块、古罗马引水渠横截面）。
> **指定渲染路线**：**`image + code`（Nano Banana 生成高精度写实/半透明剖面底图 + HTML/SVG 正交垂直引线标注）**。

## 1. 大师级哲学内核

《Newton》的核心信条是**“科学をわかりやすくビジュアルに（把看不见的科学变成肉眼看得见的精密画面）”**。它不靠逗笑，而靠**结构可信度**和**材质细节**建立绝对信任——当你把光束折射、金属叶轮、岩层褶皱、数据滤网用教科书级别的精度切开给人看时，读者的大脑会跳过怀疑，直接进入“原来内部是这么运作的”理解状态。

## 2. 视觉基因与硬性规范（对齐官方样片 4 条铁律）

- **主体压迫感**：核心剖面或流水线必须**横向贯穿画幅 65%～75%（宽图甚至 85%）**，干净利落，上下预留纯白标注区。
- **材质与光影**：
  - 工程/硬件/软件流水线：拉丝铝金属壳体、磨砂玻璃透镜、精确螺栓与剖面斜线填充（cross-hatching）、半透明单一强调色光束（深青 **`#0F766E`** 或科学蓝 **`#2563EB`**）。
  - 地形/建筑/历史机制：博物馆级钢笔淡彩水彩地质横截面、清晰岩层、克制的低饱和自然石材色（冷灰、橄榄灰），**唯一亮色留给核心路径/水流**。
- **引线铁律（最见专业功底）**：
  - **100% 正交垂直直线**！需要避让时最多加**一次 90° 直角折弯**；**严禁拉歪斜线乱飞**。
  - 圆点锚点（半径 `3.5px`，外圈加 `1.3px` 纯白描边）必须**像素级精准落在对应物理部件上**，绝不悬空在空气里！
- **上下双排标签网格**：
  - 顶部一排、底部一排整齐对齐；每条标签固定**两行短字**：① **加粗中文部件/步骤名**（`14.5～15px`） + ② 浅灰硬数字/单位或一句话机理（`12～12.5px`）。
  - **砍掉副标题、药丸徽章、底部双栏大总结条**——顶部只留**一句陈述句标题**。

## 3. Nano Banana 专用生图 Brief 模板

```text
Generate a stunning, wide horizontal textbook cutaway illustration in the exact precision editorial style of Newton science magazine / Scientific American / DK Eyewitness.
Pure flat solid #FFFFFF white seamless background (zero borders, zero frame, zero text, zero numbers, zero letters anywhere).
The cutaway spans cleanly across 85% of the image width with generous pure #FFFFFF white space above and below for vertical leader lines.
Style: [择一填写]
- (硬件/流水线) Brushed-aluminum mechanical housing, frosted-glass lenses, delicate cross-hatching, fine rivets, translucent deep-teal (#0F766E) data/light beam as the ONLY color accent.
- (地形/建筑横截面) Refined watercolor-and-ink geological cutaway with straight clean bottom and side edges, muted limestone/cool-slate strata, single deep-teal (#0F766E) dashed path/stream as the ONLY accent.
Scene components left-to-right:
1. [左端输入/起点物理意象]
2. [中间转换/过滤/门槛结构]
3. [右端输出/高阶状态]
Strict negative constraints: ZERO text, ZERO numbers, ZERO labels, ZERO people, ZERO borders, ZERO background gradients.
```

## 4. 交付前大师级验收单

- [ ] **材质可信**：单看无字底图，能一眼认出每个物理部件（镜头、齿轮、岩层、滤网），**绝对不是干瘪方块**。
- [ ] **引线全正交**：无任何斜飞引线，全部垂直直线或单次 90° 折弯。
- [ ] **锚点零悬空**：逐个放大核验每个圆点都压在对应物理部件的正上方/中心。
- [ ] **双排对齐**：上下两排标签各自基线齐平，字距与行高均匀，无拥挤碰撞。
- [ ] **一色定焦点**：全图大面积中性灰/石材色，唯一强调色准确引导读者看穿核心机理。
