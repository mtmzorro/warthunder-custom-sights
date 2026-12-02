# 制作笔记：从参考准星到 Sosna-U 风格零刻度准星

这份文档记录仓库里这套 Sosna-U 风格 `.blk` 瞄具是怎么做出来的：坐标系怎么理解、字段怎么用、
尺寸怎么标定、对比怎么做，以及实际踩过的坑。内容以仓库里的文件和 git 记录为准；
个别“为什么这样写”的解释是整理时根据文件注释和提交信息还原的，已经标明。

---

## 1. 目标与思路

要做的是一套**配合弹道计算机的地面载具瞄具**：

- 造型参考游戏自带的 Sosna-U（“松树U”）火控准星——中心贯通的分段十字，横纵主划各留一段缝隙后接外侧短划；
- 尺寸和线宽要跟自带准星一致，不能“看着差不多”；
- 不要下坠刻度，距离交给弹道计算机，只保留 `y = 0` 上的两段基线短划，用来确认当前修正量；
- 在同样的主体上换几种 0° 标记造型（实线 / 加长 / 虚线 / 点线 / 箭头），方便挑手感。

---

## 2. 制作流程

1. **找参考**：截取游戏自带“松树U 火控准星”在固定倍率下的画面，作为尺寸基准。
2. **量坐标**：以准星交点为原点，把需要复刻的点（主划端点、缝隙起止、外侧短划端点）
   按千分数估出来。参考图上没有标尺时，用已知元素（比如自带刻度间距）反推比例。
3. **起草**：关掉原生十字线，用 `drawLines` 把量到的坐标写进去；颜色、线宽、字号先按经验给一个值。
4. **进游戏对比**：同倍率下截图，把自己的准星和自带准星对齐叠加，看长度、缝隙、线宽差多少。
5. **迭代**：调坐标和 `lineSizeMult` / `fontSizeMult`，直到叠图上基本重合。
6. **派生变体**：主体定稿后，只改 0° 那两段（或几段）线，生成不同造型的版本。

第 4 步是整个过程里最花时间的部分，也是唯一能确认“对齐”的手段，光看数字很难判断。

---

## 3. 坐标系与 0° 基线

### 3.1 原点与单位

- 原点 `(0,0)` 就是准星交点，`x` 向右为正，`y` 向上为正。
- `thousandth:b = true` 时坐标按密位解析，`1` 千分 = 1/6000 圆周 ≈ `0.06°`（`ussr` 制式）。
- 想换制式在文件头写 `thousandth:t = "ussr" | "nato" | "real"`，分别对应 1/6000、1/6400、1/6283。
  `explain.blk` 就是显式写了 `ussr` 的写法示例。
- 没写 `thousandth` 或写 `false` 的元素（比如 `distanceCorrectionPos`、`textPos`）用的是归一化坐标，
  大致是相对屏幕的比例，跟密位不是一回事，混用会得到完全错位的结果。
- `thousandth:t` 不写就沿用游戏默认制式；Sosna-U 系列没有写这一行，全靠默认值。

### 3.2 `move:b = yes`

带 `move` 的元素会跟随瞄具的距离修正上下平移。所以把两段短划放在 `y = 0` 并打开 `move`，
它们就永远停在“当前修正后的瞄准基线”上——开弹道计算机抬枪时，能直观看到基线偏移。

`SosnaU_ZeroScale.blk` 里这两行注释写的是“基线本身，勿改”，原因就在这里：坐标一改，零点就偏了。

### 3.3 Sosna-U 系列的几何

五个 Sosna-U 文件的主体完全一样：

| 部件 | 坐标（千分） | 说明 |
| --- | --- | --- |
| 横向主划 | `-9.98 → 9.98`，`y = 0` | 中心贯通 |
| 横向外侧短划 | `11.93 → 17.0` 与 `-17.0 → -11.93` | 与主划间隔 1.95 |
| 纵向主划 | `y = -6.0 → 6.0`，`x = 0` | 中心贯通，比横向短 |
| 纵向外侧短划 | `7.97 → 9.98` 与 `-9.98 → -7.97` | 与主划间隔 1.97 |

结果是“横长纵短”的扁宽十字，外圈还有四条不相连的短划，跟参考截图的分段感一致。

---

## 4. `.blk` 字段理解

### 4.1 文件结构

`.blk` 是键值 + 块（`{ }`）的文本格式，`//` 之后是注释。一个瞄具文件大致分四层：

1. **全局参数**：制式、颜色、缩放、适用载具；
2. **测距 / 距离显示**：进度条、距离修正文字；
3. **刻度表**：`crosshair_hor_ranges`、`crosshair_distances`，控制原生刻度和数字；
4. **自绘图元**：`drawLines` / `drawCircles` / `drawTexts` / `drawQuads`。

### 4.2 字段表

| 字段 | 类型 | 作用 |
| --- | --- | --- |
| `thousandth:t` | 字符串 | 全局千分制：`ussr` / `nato` / `real` |
| `fontSizeMult:r` | 实数 | 文字缩放，注释建议 0.45 ~ 1.3 |
| `lineSizeMult:r` | 实数 | 线宽缩放 |
| `drawCentralLineVert:b` | 布尔 | 是否画原生纵向十字线 |
| `drawCentralLineHorz:b` | 布尔 | 是否画原生横向十字线 |
| `matchExpClass { }` | 块 | 适用载具：`exp_tank` / `exp_heavy_tank` / `exp_tank_destroyer` / `exp_SPAA` |
| `crosshairColor:c` | 颜色 | 准星颜色，`R,G,B` 或 `R,G,B,A` |
| `crosshairLightColor:c` | 颜色 | 分划板背光颜色（夜视时可见） |
| `crosshairHorVertSize:p2` | 二维 | 横纵十字线上刻度的长度 |
| `crosshairDistHorSizeAdditional:p2` | 二维 | 十字线两侧附加细刻度的长度 |
| `crosshairDistHorSizeMain:p2` | 二维 | 下坠刻度长度，设 `0,0` 关闭 |
| `drawUpward:b` | 布尔 | 下坠刻度朝上还是朝下 |
| `distancePos:p2` | 二维 | 下坠刻度的横向偏移 |
| `crosshair_hor_ranges { range:p2 }` | 块 | 水平刻度表，每行 `距离, 文本` |
| `crosshair_distances { distance:p3 }` | 块 | 下坠刻度表，每行 `距离, 文本, 刻度长度`，可加 `textPos:p2` |
| `rangefinderUseThousandth:b` | 布尔 | 测距读数是否用千分值 |
| `rangefinderProgressBarColor1/2:c` | 颜色 | 测距进度条 / 背景颜色 |
| `rangefinderTextScale:r` | 实数 | 测距文字缩放 |
| `rangefinderHorizontalOffset:r` / `rangefinderVerticalOffset:r` | 实数 | 测距条相对位置 |
| `drawDistanceCorrection:b` | 布尔 | 是否显示距离修正数值 |
| `distanceCorrectionPos:p2` | 二维 | 距离修正数值的位置 |
| `drawLines { line { } }` | 块 | 自绘线段 |
| `drawCircles { circle { } }` | 块 | 自绘圆 |
| `drawTexts { text { } }` | 块 | 自绘文字 |
| `drawQuads { quad { } }` | 块 | 自绘四边形，支持径向移动 / 旋转 |

### 4.3 `drawLines` 的 `line`

```
line { line:p4 = 起点x, 起点y, 终点x, 终点y; move:b = ...; thousandth:b = ...; }
```

- 四个数顺序固定，写反了会得到镜像或斜线，这是最容易出的错。
- `move:b = yes` 让这条线跟随距离修正。
- `thousandth:b = true` 让坐标按密位解析。

### 4.4 `drawCircles` / `drawTexts` / `drawQuads`

`explain.blk` 里有完整示例，几个要点：

- `circle`：`segment:p2` 是“从 6 点钟方向开始抹去的度数, 绘制度数”，`diameter` 是半径，`size` 是厚度。
- `text`：`align:i` 控制对齐，`highlight:b` 决定能否被点亮，`size:r` 是字号。
- `quad`：四个角点 + `center` / `radialCenter` / `radialAngle` / `radialMoveSpeed` / `moveRadial`，
  可以用来做随动遮罩或指针。

### 4.5 `crosshair_distances` 的写法

标准行是 `distance:p3 = 距离(米), 显示文本, 刻度长度`。

- 首行 `0`、末行 `99999` 用来占位，保证刻度表覆盖全部距离；少了会出问题。
- `textPos:p2` 是这一行文字相对刻度的偏移。
- Sosna-U 系列把长度全设成 0，只保留 `0` / `1` / `99999` 三行占位。
  其中 `1` 那行长度也是 0，配 `textPos:p2=0.1,0`，作用是让刻度表里有一档非零距离，同时不画出刻线。

---

## 5. 标定与对比方法

### 5.1 对齐自带准星

文件注释里的说法是“同缩放预览下实测对齐”“线与游戏自带‘松树U 火控准星’实测同粗”，
对应的操作是：

1. 固定倍率，截自带准星；
2. 同倍率进自定义瞄具，截一张；
3. 以准星交点对齐两张图，做半透明叠加；
4. 量主划长度、缝隙宽度、外侧短划端点的差值，换算成千分数改文件；
5. 反复迭代，直到叠图上线条基本重合。

### 5.2 两个缩放倍数怎么调

- `lineSizeMult:r` 控制线宽。`1.0` 是与自带准星同粗的经验值，派生版本不要随意改，
  否则几个文件放在一起会明显不一致。
- `fontSizeMult:r` 控制距离数字大小。Sosna-U 系列用 `0.85`；文件注释里给的建议范围是 0.45 ~ 1.3。

### 5.3 整体放大 1.7 倍

Sosna-U 文件注释里写着“尺寸已放大 1.7 倍，与游戏自带‘松树U 火控准星’实测一致”。
按注释推断，做法是：先按参考图起草，再整体放大 1.7 倍对到自带准星，最后把放大后的终值
直接写进文件——所以现在文件里看到的就是终值，没有额外的缩放系数。

### 5.4 虚线 / 点线怎么“画”

`.blk` 没有虚线属性，只能用多条短 `line` 拼：

- 虚线版：段长 0.2、间隔 0.2，每侧 3 段，覆盖 `0.3 → 1.3` 千分；
- 点线版：段长 0.1、间隔 0.2，每侧 4 段，同样覆盖 `0.3 → 1.3` 千分。

每一段都必须单独写 `move:b = yes`，漏一段那段就不跟着距离修正走，会留在原地。

---

## 6. 版本演进

git 历史里与现有文件相关的提交：

| 提交 | 日期 | 内容 |
| --- | --- | --- |
| `e3c930f` | 2026-11-26 | 准星造型重做、注释中文化；两个文件统一改名 |
| `1159bb1` | 2026-11-26 | `SosnaU_ZeroScale_Near.blk` 的 0° 短划内端 `0.2 → 0.3` |
| `1e773ca` | 2026-11-26 | 新增箭头版 `SosnaU_ZeroScale_Arrows.blk`；三个版本线宽对齐游戏自带 |
| `1b13997` | 2026-11-27 | 新增虚线版 `SosnaU_ZeroScale_Dashed.blk`、点线版 `SosnaU_ZeroScale_Dotted.blk` |

### 6.1 命名

早期文件名很长，把单位、造型、用途都塞进去。后来统一成 `SosnaU_ZeroScale` 加造型后缀：

- `_Near`：0° 短划更靠近纵向中线；
- `_Dashed` / `_Dotted`：虚线 / 点线；
- `_Arrows`：箭头。

只看后缀就知道是同一主体的哪一版，排序也整齐。

---

## 7. 踩过的坑

### 7.1 注释被编码转换毁掉（不可恢复）

如果 `.blk` 被用错误的编码打开再保存，中文注释会变成一串 `�`。
实际字节是连续的 `EF BF BD`（U+FFFD 替换字符），说明原字符信息已经丢失，**没法还原**。

- 影响：只影响可读性，因为都在 `//` 之后，游戏解析不受影响；
- 教训：`.blk` 统一存 UTF-8（无 BOM），不要用 GBK 打开再另存为 UTF-8；
- 补救：重写时全部改成 UTF-8 中文注释，并把字段说明集中到 `explain.blk`。

### 7.2 `line:p4` 四个数的顺序

`起点x, 起点y, 终点x, 终点y`。写错顺序不会报错，只会得到一条方向不对的线，
在游戏里表现为“十字不对称”或“短划跑到另一边”。改完一定进游戏看一眼。

### 7.3 忘了关原生十字线

`drawCentralLineVert` / `drawCentralLineHorz` 默认会画。自己再用 `drawLines` 画一套，
两者叠加会显得又粗又错位。Sosna-U 系列明确设成 `no`。

### 7.4 虚线漏写 `move`

虚线 / 点线是拼出来的，每段都要 `move:b = yes`。只要漏一段，那段就变成静止的装饰线，
距离修正时会和其余段“散开”。

### 7.5 段端点留半截

拼虚线时如果外端不取整，最后一段可能只有半截。现在的做法是把外端统一收在 `1.3` 千分，
让每段都是完整的 0.2（或 0.1）长度。

### 7.6 `crosshair_distances` 少了首尾占位

只写中间几档距离时，刻度表可能覆盖不全。固定保留 `0` 和 `99999` 两条占位最稳。

### 7.7 全局刻度参数会“误伤”

`crosshairHorVertSize`、`crosshairDistHorSizeAdditional`、`crosshairDistHorSizeMain` 都是全局量，
改一个会影响所有相关元素。Sosna-U 系列把 `crosshairDistHorSizeMain` 设成 `0,0` 来彻底关掉
原生下坠刻度，需要调这两个值时先确认没把别的东西一起改掉。

### 7.8 语法比想象中宽容

`b = true` 和 `b = yes` 都能用（`explain.blk` 用前者，Sosna-U 用后者）；
`=` 前后的空格、块内换行都不影响解析。所以别把时间花在“格式对不对”上，
数值和坐标顺序才是关键。

### 7.9 命名别用空格和中文

文件要跨平台、还要在游戏里排序显示，只用字母、数字、下划线最省事。

---

## 8. 如果要继续改

- **换颜色**：改 `crosshairColor` 和 `crosshairLightColor` 即可，其余不用动。
- **换 0° 造型**：只动 `drawLines` 里最后那几行带 `move:b=yes` 的线，主体不要碰。
- **加下坠刻度**：把 `crosshairDistHorSizeMain` 从 `0,0` 改回正数，并在 `crosshair_distances`
  里补全距离档位；注意这会和弹道计算机的显示重复。
- **改成别的载具**：`matchExpClass` 里加减 `exp_*` 即可，`exp_SPAA` 等类型都支持。

改完记得进游戏对比，别只看文件。

---

## 9. 参考来源

按用途分组。标「核对」的是整理文档时用来交叉验证的页面，不是造型设计的直接依据。

### 9.1 仓库内文件

- **`explain.blk`**（本仓库，无外链）：字段说明的主要来源。全局参数、测距、距离刻度表，
  以及 `drawLines` / `drawCircles` / `drawTexts` / `drawQuads` 的字段名、取值和中文注释都来自这里。
- **`SosnaU_ZeroScale*.blk`**（本仓库）：实际坐标、0° 标记造型，以及注释里的标定记录
  （“同缩放预览下实测对齐”“尺寸已放大 1.7 倍”）。

### 9.2 War Thunder 官方与社区文档

- [User-made sighting reticles | War Thunder Wiki（英文）](https://wiki.warthunder.com/User-made_sighting_reticles)
  —— 官方自定义瞄具说明。核对：`UserSights` / `all_tanks` / 载具 ID 子文件夹的目录约定、
  千分制（`thousandth`）的用途、安装与切换步骤，以及 2.39 版本加入的游戏内瞄具自定义。
- [Пользовательские прицелы | War Thunder Wiki（俄文）](https://wiki.warthunder.ru/cdk/creation_sight)
  —— 官方参数表的俄文版本。核对：`thousandth:t` 的三种制式取值
  `ussr`（1/6000）、`nato`（1/6400）、`real`（1/6283）。
- [自定义瞄具 wiki 中文版](https://3794432.github.io/warthunder_custom_sighting_reticles/)
  —— 上述官方页面的中文翻译。核对：术语（“瞄具准星”“瞄具界面设置”）和操作步骤的中文表述，
  避免文档里出现自造词。
- [WT Live – Sight by Leo0142](https://live.warthunder.com/post/1176567/ru/)
  —— 社区瞄具作者的成品发布页。核对：社区通行的安装路径写法
  （`production/UserSights/all_tanks`）和 `.blk` 分发方式。
- [War Thunder 官方论坛 – How to use a custom sights folder](https://forum.warthunder.com/t/how-to-use-a-custom-sights-folder-is-it-normal-i-had-to-make-my-own/322393/12)
  —— 玩家关于 `UserSights` 目录和 `all_tanks` 命名的讨论。核对：目录不存在时需要自建、
  按载具 ID 或 `all_tanks` 分组的实际做法。

### 9.3 Sosna-U 真机资料（造型背景）

- [Das Panzerdetail – Geschichte der sowjetischen Panzerzielfernrohre, Teil 2](https://www.kotsch88.de/al_geschichte_zielfernrohre-Teil2.htm)
  —— 记载 SOSNA-U 由白俄罗斯 PELENG 生产，在单一壳体内集成昼间通道、热成像通道、
  激光测距和炮射导弹激光制导。用于确认“多通道瞄准镜”的背景描述。
- [T-72 operators and variants（armor.wikisort.org）](https://armor.wikisort.org/tank/en/Tank/T-72_operators_and_variants)
  —— 说明 PNM Sosna-U 是双轴稳定的全景多光谱瞄准镜，替代原来的 TPN-3-49。
  用于确认型号定位和“全景 / 稳定”这两个特征。
- [Army Recognition – T-72B3](https://www.armyrecognition.com/military-products/army/main-battle-tanks/main-battle-tanks/t-72b3-russia-uk)
  —— 介绍 T-72B3 的 Sosna-U 多通道炮长镜与数字弹道计算机。用于核对
  “瞄具配合弹道计算机使用”这一设计前提。

### 9.4 使用说明

- 这些资料只用于理解字段语义、安装方式和真机造型背景；最终坐标与尺寸以游戏内同倍率叠图对比为准，
  没有直接照搬 wiki 示例里的数值。
- 真机资料来自公开网页，内容可能随来源更新；引用时以链接页面当前内容为准。
