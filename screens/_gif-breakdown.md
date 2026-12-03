# pin-main.gif 页面拆解

对照资产：`bg-01`…`bg-06.jpg`，站点 section：`01 Intro` → `06 Safe`。

## 失败根因（上一轮）

1. **把烘焙 UI 当可擦除图层**：GIF/jpg 里的 StellarX、副文案、按钮、顶栏是像素，OpenCV inpaint 必然留下幽灵字/色块。
2. **软抠飞船**：GrabCut/亮度抠图带进紫雾与残字，叠加后像“卡片浮层”，不像 GIF。
3. **错误 CSS**：`translate: … rotate(…)` 非法，可能破坏合成层（浏览器曾出现几乎全黑截图）。
4. **一方向死磕**：反复加强 scrub，而不是先按屏拆内容、定 HTML vs 图 vs 动效边界。

## 策略原则

| 类型 | 做法 |
|------|------|
| 品牌文案 / CTA / 导航 | **HTML**（盖在画面上） |
| 低多边形场景主视觉 | **整帧高保真静帧**（`bg-0N`），不做破坏性擦除 |
| 运动感 | **轻量叠层**：烟雾 SVG、云层 PNG 漂移、视差；不依赖脏抠图 |
| 飞船 | 优先留在底图内；动态烟雾叠在排气位置即可 |

---

## 01 Intro — `bg-01.jpg` / ScreenSpaceIntro

| 块 | 内容 | 实现 |
|----|------|------|
| A | 顶栏 Logo StellarX | 站点 Header HTML |
| B | About / Careers / Media / Contact / EN | Header HTML |
| C | 深紫星空 + 颗粒 | 底图 |
| D | 左上小行星 | 底图 |
| E | 右上大行星 + 水平光晕 | 底图 + 可选 CSS flare |
| F | 左下行星弧 + 白低多边形云 | 底图 + 可选云叠层漂移 |
| G | 右下飞船 + 白烟团尾迹 | 底图 + **SVG 动态烟雾** |
| H | 中心 **StellarX**（X 偏玫瑰金） | HTML |
| I | 副文案 AI-Powered VR… | HTML |
| J | EXPERIENCE → 描边按钮 | HTML |
| K | 右侧 01–06 / INTRO 轨道 | SectionRail HTML |

动效：场景微浮动、云漂移、烟雾、鼠标视差。  
**不要**对中心文案做 inpaint。

---

## 02 Adapted — `bg-02.jpg` / ScreenAdapted

| 块 | 内容 | 实现 |
|----|------|------|
| A | 顶栏 | Header |
| B | 顶中段转场条 01/AI-POWERED VR · 03/SKILL-BUILDING | HTML |
| C | 极光竖帘 + 星空 | 底图或分层渐变/视频感 |
| D | 中心像素风 **Down-to-earth technology** | HTML（点阵字） |
| E | 几何暗面遮罩 | CSS / 底图 |

---

## 03 Easy as A,B,C — `bg-03.jpg` / `#easy`

| 块 | 内容 | 实现 |
|----|------|------|
| A | 顶栏 | Header |
| B | 顶像素标题 Down-to-earth… | HTML |
| C | 主标 Easy as A,B,C + 短横线 | HTML |
| D | 说明段落 | HTML |
| E | EXPERIENCE（实心）+ GET THE DEMO（描边） | HTML |
| F | 极光 + 底部低多边形山 | 底图 / HeroScene |

---

## 04 Create Your World — `bg-04.jpg` / `#world`

| 块 | 内容 | 实现 |
|----|------|------|
| A | 顶栏（深色字） | Header tone light |
| B | 左白底：02 FEATURES | HTML |
| C | Create Your World | HTML |
| D | 圆标 A + 正文 | HTML |
| E | EXPERIENCE 描边 | HTML |
| F | 右：低多边形北极熊 + 全息面板 | 插画层（对角分割） |

---

## 05 Simulate Tasks — `bg-05.jpg` / `#simulate`

| 块 | 内容 | 实现 |
|----|------|------|
| A | 顶栏 | Header |
| B | 左：熊捕鱼插画（对角） | 插画 |
| C | 右白底：02 FEATURES | HTML |
| D | Simulate Tasks | HTML |
| E | 圆标 B + 正文 | HTML |
| F | EXPERIENCE | HTML |

---

## 06 Safe as Houses — `bg-06.jpg` / `#safe`

| 块 | 内容 | 实现 |
|----|------|------|
| A | 顶栏浅色 | Header |
| B | 03 / SECURITY | HTML |
| C | Safe as Houses | HTML |
| D | 隐私正文 | HTML |
| E | 珊瑚色 EXPERIENCE 按钮 | HTML |
| F | 夜雪低多边形：山、屋、烟、人影、树 | 底图 + 可选烟动画 |

---

## 第一屏落地顺序

1. 底图改回 **未擦除的 `bg-01.jpg`**
2. 修非法 keyframes；HTML 文案对齐盖住烘焙字
3. 烟雾 + 云叠层；浏览器截图像素自查
4. 再进入 02–06（本轮先稳 01）
