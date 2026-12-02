# warthunder-custom-sights

![SosnaU_ZeroScale_Dashed.blk 游戏内效果](docs/images/sosnau-zeroscale-dashed-12021546.png)

*游戏内截图：`SosnaU_ZeroScale_Dashed.blk`（0° 位置为左右各三段虚线）。*

战争雷霆（War Thunder）地面载具自定义瞄具（`.blk`）。

一套 **Sosna-U（“松树U”）风格的分段十字瞄具**：中心贯通、横纵主划各留一段间隙后接外侧短划，
尺寸与游戏自带的“松树U 火控准星”对齐，配合弹道计算机使用。仓库另带一份带中文注释的字段手册
`explain.blk`，方便照着改。

## 特性

- 绿色准星（`crosshairColor:c = 0,255,0`），关闭游戏原生十字线，全部线条由 `drawLines` 自绘。
- 分段十字：横向主划 `±9.98` 千分，外侧短划 `11.93 → 17.0`；纵向主划 `±6.0`，外侧短划 `7.97 → 9.98`。
- 0° 瞄准基线：准星交点 `(0,0)`，外加 `y = 0` 上两段带 `move:b = yes` 的短划，
  随距离修正一起上下平移，用来指示当前修正后的瞄准基线。
- 下坠刻度关闭（`crosshairDistHorSizeMain:p2=0,0`），距离交给弹道计算机和
  `drawDistanceCorrection` 显示。
- 适用载具类型：`exp_tank` / `exp_heavy_tank` / `exp_tank_destroyer` / `exp_SPAA`。

## 文件一览

### 瞄具

五个文件的准星主体、颜色、缩放完全一致，只有 0° 标记的造型不同，按喜好挑一个即可。

| 文件 | 0° 标记 | 说明 |
| --- | --- | --- |
| `SosnaU_ZeroScale.blk` | 左右各一段实线 `0.4 → 0.5` 千分 | 基准版 |
| `SosnaU_ZeroScale_Near.blk` | 左右各一段实线 `0.3 → 1.0` 千分 | 内端更靠近纵向中线，外端更长 |
| `SosnaU_ZeroScale_Dashed.blk` | 虚线，每侧 3 段，`0.3 → 1.3`，段长 0.2 / 间隔 0.2 | 虚线版 |
| `SosnaU_ZeroScale_Dotted.blk` | 点线，每侧 4 段，`0.3 → 1.3`，段长 0.1 / 间隔 0.2 | 点线版 |
| `SosnaU_ZeroScale_Arrows.blk` | 左右各一对小箭头，尖端在 `0.30`，翼展到 `0.50 / ±0.18` | 箭头版（箭杆已注释掉，只剩箭头） |

公共参数：`lineSizeMult:r = 1.0`、`fontSizeMult:r = 0.85`、`distanceCorrectionPos:p2=-0.145, 0.027`，
测距进度条 `239,48,56,64`（红，半透明），背景全透明。

### 字段手册

| 文件 | 说明 |
| --- | --- |
| `explain.blk` | 字段手册 / 模板：几乎所有字段都带中文注释，含 `drawQuads` 示例；黑色准星，不能直接当成品用 |

## 快速使用

1. 下载需要的 `.blk` 文件。
2. 放进游戏目录下的 `UserSights` 文件夹。可以按载具建子文件夹，子文件夹名会作为瞄具分组显示。
3. 进车库或设置里的瞄准镜选项，选中该瞄具。

只有一个 `.blk` 就够了，不需要额外贴图资源。

## 关键概念

### 千分数（thousandth）

`thousandth:b = true` 的元素坐标按密位解析。仓库里的文件按 `ussr` 制式（1/6000 圆周）理解，
`1` 千分 ≈ `0.06°`；也可以在文件头用 `thousandth:t = "ussr" | "nato" | "real"` 切换
（`nato` 1/6400，`real` 1/6283）。

Sosna-U 系列的所有 `line` 都带 `thousandth:b = true`，所以 `line:p4` 里的四个数字可以直接当成
“离中心多少密位”来读：起点 x、起点 y、终点 x、终点 y。

### 0° 瞄准基线

`move:b = yes` 的元素会跟着瞄具的距离修正一起移动。把两段短划放在 `y = 0` 并打开 `move`，
它们就始终标示当前修正后的瞄准基线，可以直观看出弹道计算机把准星抬了多少。

这也是为什么 `SosnaU_ZeroScale.blk` 里注释写着“基线本身，勿改”——改动这两段等于把 0 点挪走。

### 原生十字线 vs 自绘

`drawCentralLineVert` / `drawCentralLineHorz` 控制游戏自带的横纵十字线。Sosna-U 系列把两者都设为
`no`，改用 `drawLines` 自己画，这样才能做出“中心贯通 + 两侧留缝 + 外侧短划”的分段造型；
如果两条都开着，会与自绘线叠加，看起来又粗又错位。

## 常用字段速查

| 字段 | 作用 |
| --- | --- |
| `thousandth:t` | 全局千分制：`ussr` / `nato` / `real` |
| `lineSizeMult:r` / `fontSizeMult:r` | 线宽 / 文字缩放倍数 |
| `drawCentralLineVert:b` / `drawCentralLineHorz:b` | 是否绘制原生横 / 纵十字线 |
| `crosshairColor:c` / `crosshairLightColor:c` | 准星颜色 / 背光颜色 |
| `matchExpClass { ... }` | 适用载具类型 |
| `drawDistanceCorrection:b` / `distanceCorrectionPos:p2` | 是否显示距离修正数值 / 其位置 |
| `crosshairHorVertSize:p2` | 横纵十字线上刻度的长度 |
| `crosshairDistHorSizeAdditional:p2` | 十字线两侧附加细刻度的长度 |
| `crosshairDistHorSizeMain:p2` | 下坠刻度长度，设 `0,0` 即关闭 |
| `crosshair_hor_ranges { range:p2 }` | 水平方向刻度表（距离, 文本） |
| `crosshair_distances { distance:p3 }` | 下坠刻度表（距离, 文本, 刻度长度），可加 `textPos:p2` |
| `drawLines { line { line:p4; move:b; thousandth:b } }` | 自绘线段 |
| `drawCircles { circle { ... } }` | 自绘圆 |
| `drawTexts { text { ... } }` | 自绘文字 |
| `drawQuads { quad { ... } }` | 自绘四边形（可做遮罩或旋转件） |

完整逐字段中文说明见 [`explain.blk`](explain.blk)。

## 注意事项

- **编码**：`.blk` 统一保存为 UTF-8（无 BOM）。如果文件被错误编码打开再保存，中文注释会变成
  `�`（`EF BF BD`）且不可恢复；这些坏字符写在 `//` 之后，不影响解析，但会丢掉说明。
- **语法宽容**：布尔值 `b = true` 和 `b = yes` 都能解析（`explain.blk` 用前者，Sosna-U 系列用后者）。
- **命名**：只用字母、数字、下划线，避免空格和中文，跨平台和游戏内排序都更稳。
- **备份**：改参数前先复制一份；0° 基线短划和 `crosshair_distances` 的首尾占位不要删。

## 制作笔记

坐标系、字段细节、标定对比方法和踩过的坑，见 [docs/making-notes.md](docs/making-notes.md)。

## 许可证

仓库目前没有附带 `LICENSE` 文件。如果要以 MIT 等许可证分发，请在推送前自行补充。
