---
---
# 行列归约与索引归约：公共规则

**算子声明：** [TCOLARGMAX](isa/TCOLARGMAX.md)、[TCOLARGMIN](isa/TCOLARGMIN.md)、[TCOLMAX](isa/TCOLMAX.md)、[TCOLMIN](isa/TCOLMIN.md)、[TCOLSUM](isa/TCOLSUM.md)、[TROWARGMAX](isa/TROWARGMAX.md)、[TROWARGMIN](isa/TROWARGMIN.md)、[TROWMAX](isa/TROWMAX.md)、[TROWMIN](isa/TROWMIN.md)。

头文件 `<common/pto_tileop.hpp>`，命名空间 `pto`。[TROWSUM](isa/TROWSUM.md) 单独说明行求和及物理载体；本章列出其他行/列归约。参数均无默认值，输入有效行列须为正。

## 参数约定

D 为结果 Tile 类型，S 为源 Tile 类型。dst(out) 接收结果，不读取旧值；src(in) 提供完整有效 R×C 矩形。有效维度来自 src，物理容量不扩大归约范围。

## 每个操作的结果

| 操作 | 输出有效形状 | 对应结果 |
| --- | --- | --- |
| TROWMAX | R×1 | dst[r,0] = max(src[r,0..C−1]) |
| TROWMIN | R×1 | dst[r,0] = min(src[r,0..C−1]) |
| TCOLSUM | 1×C | dst[0,c] = sum(src[0..R−1,c]) |
| TCOLMAX | 1×C | dst[0,c] = max(src[0..R−1,c]) |
| TCOLMIN | 1×C | dst[0,c] = min(src[0..R−1,c]) |
| TROWARGMAX | R×1，U16 | 每行最大值的最小列索引 |
| TROWARGMIN | R×1，U16 | 每行最小值的最小列索引 |
| TCOLARGMAX | 1×C，U16 | 每列最大值的最小行索引 |
| TCOLARGMIN | 1×C，U16 | 每列最小值的最小行索引 |

索引从 0 开始，单位为元素位置。索引归约只输出索引，既不额外输出极值，也不将其编码进输入 dtype。

TCOLSUM、TCOLMAX 的输出有效行数由目标分布决定：目标为 Contiguous 时为 1×C，目标为 Split 时为 K×C，其中 K 为非空源 Bank 数，见[列规约的分片执行](#列规约的分片执行)。

## 合法组合

值归约的源目标 dtype 相同；MAX/MIN 的规范类型为 S/U8、16、32、64、FP16、BF16、FP32，SUM 的规范类型为 S16、U16、S32、U32、S64、U64、FP16、BF16、FP32。SUM 的 S16 输入扩宽为 S32 输出，U16 输入扩宽为 U32 输出。ARG 的输入为 S/U8、16、32、64、FP16、BF16、FP32，输出固定 uint16_t；b64 的 CUBE 形式使用 M32。四 Bank 源/目标的列归约库路径当前支持 S16、U16、S32、U32、FP16、BF16、FP32；S64、U64 仅在非四 Bank 的小 Tile 路径支持，此时目标须为 Contiguous 且与源布局类一致，不支持 Split 目标。TCOLSUM/TCOLMAX 共享列归约库路径不支持 S/U8；TCOLMIN 不经过该共享路径。

输入为 Local Tile，输出使用可承载相应行/列结果的 Local 布局。逻辑 R×1 或 1×C 不要求物理载体恰好如此窄；尤其不足 128B 的结果仍需合法分配容量。保留布局时不得将输出 padding 当成有效元素。源容量没有专为归约设置的 2048B 上限。

目标使用与源不同的 Tile。行归约按列号递增、列归约按行号递增进行左折叠：SUM 从同类型零开始（S16/U16 从扩宽后的类型开始），MIN/MAX/ARG 从首个元素开始；TCOLSUM、TCOLMAX 的列折叠在每个非空 Bank 内按局部行号进行，局部结果的收集与二次规约见[列规约的分片执行](#列规约的分片执行)。每一步使用该操作 dtype 的对应元素函数；整数求和/乘积按位宽取模，浮点每步产生的状态按位或汇总，结果保持规定的折叠顺序。ARG 使用该极值选择规则，保留最早获胜位置；NaN及符号零由同一MIN/MAX profile处理。输入维度为正。

行结果（R×1）的目标必须能容纳每个有效行的一个结果；列结果（1×C）的目标为本代 TCore 线程 0 的四 Bank 规约目标：共 16 物理行，每片 4 行，物理列数由目标容量和结果 dtype 推导。目标容量按这些物理形状计算，ARG的U16结果容量可大于窄类型输入。源可使用等宽非packed解释，RCPE6M2不作为归约backing。

预检完整输入definedness、编码、形状、目标容量和分配；失败发生在发布前。完成时将有效结果、所选padding和累计数值状态一并发布。默认Null padding未定义；其他padding按操作dtype确定。Local Writer只改变输出范围和发布阶段，归约域仍是所选输入Part。

## 列规约的分片执行

TCOLSUM、TCOLMAX 的列归约按源的 [Bank 行分布](types.md#local-tile-的-bank-行分布) 分片执行：每个非空 Bank 在片内折叠出一行局部结果，空 Bank 不产生结果，非空源 Bank 数记为 K。源为 Contiguous 时，局部结果行数为 ceil(R / H)，其中 R 为源有效行数、H 为每 Bank 行块（物理行数 / 4）；源为 Split 时为 min(4, R)。目标为 Contiguous 时，各局部结果行经 [TMOV](isa/TMOV.md) 收集到 Normal 区，再读回同一 Bank 二次规约，合并为 1×C 的整列结果（K=1 时无需合并）；目标为 Split 时保留 K×C，不做收集合并。此目标分布选择属于库接口。TCOLMIN 不按分片执行，保持整列单趟折叠。

SUM 的浮点结果与分片边界相关：分组固定时折叠顺序不变，改变源的行分布可能同时改变和与标志。

目标载体为本代 TCore 线程 0 的四 Bank 规约目标：共 16 物理行，每片 4 行。FP32、32 列的目标应分配 16×32×4 = 2048 B；一行有效数据仅 128 B，不能作为目标容量。

手册原例：源物理 128×64、有效 65 行，第 0 列自上而下为 1 至 65。

| 源分布 | 各 Bank 有效行 | 单次 TCOLSUM 的第 0 列 | 单次 TCOLMAX 的第 0 列 |
| --- | --- | --- | --- |
| Contiguous | 32 / 32 / 1 / 0 | 528、1552、65 | 32、64、65 |
| Split | 17 / 16 / 16 / 16 | 153、408、664、920 | 17、33、49、65 |

目标为 Contiguous 时，Split 源单次规约后，各局部结果行经 TMOV 收集到 Normal SREG，再读回同一 Bank 的 Contiguous Tile 后二次规约，得到整列结果 2145（SUM）与 65（MAX）；Contiguous 源仅前三片有结果，第二次规约只读这三行。空片不贡献一行。目标为 Split 时，直接保留上述局部结果行，不执行收集与二次规约。

有效 65×64、每 Bank 容纳 32 行的四种组合如下：

| 源分布 | 目标分布 | 库调用输出的有效行数 |
| --- | --- | --- |
| Contiguous（K=3） | Contiguous | 1 |
| Contiguous（K=3） | Split | 3 |
| Split（K=4） | Contiguous | 1 |
| Split（K=4） | Split | 4 |

FP32 舍入顺序示例：源物理 128×64、有效 32 行，第 0 列的行 0、8、9 依次为 2²⁶、−2²⁶、1，其余有效行为 +0，采用最近偶数舍入。Contiguous 分布在首片先将相反数相加再加 1，结果为 1；Split 每片 8 个有效行，第二片将 −2²⁶ + 1 舍入为 −2²⁶，按上例收集并再次规约得到 +0。同一输入因行分布不同而得到不同结果。

## 结果可检查的示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Input = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous>;
using RowValue = Tile<Location::Vec, float, 32, 1, BankDistribution::Contiguous>;
using ColValue = Tile<Location::Vec, float, 16, 32, BankDistribution::Contiguous, BLayout::RowMajor, 1, 32>;
using RowIndex = Tile<Location::Vec, uint16_t, 32, 1, BankDistribution::Contiguous>;
using ColIndex = Tile<Location::Vec, uint16_t, 16, 32, BankDistribution::Contiguous, BLayout::RowMajor, 1, 32>;
void reduce(RowValue &row_max, ColValue &col_sum,
            RowIndex &row_index, ColIndex &col_index, Input &x) {
  TROWMAX(row_max, x);
  TCOLSUM(col_sum, x);
  TROWARGMAX(row_index, x);
  TCOLARGMIN(col_index, x);
}
```

若 `x[r,c]=r+c`，row_max[r,0]=r+31，col_sum[0,c]=496+32c，row_index 全为 31，col_index 全为 0。示例输入由调用者预先加载，未编译执行。

## Reader/Writer

src 只能为已完成的输入，dst 为新结果。Reader 分片改变归约集合：沿被归约轴切分会产生部分归约，库不会自动合并。行 ARG 对一个子片段给出的列索引也不能未经调整就当作 parent 列索引。Writer 的 Part 描述归约结果存储，不得从输入 R×C 推导目标片段也为 R×C。

Writer 输出按归约结果的 Part 几何校验。Reader 输入的归约域就是 Part 的有效区域；ARG 的结果为 Part 内从 0 开始的索引，不自动加 parent 偏移。

依据：[TileOperandsLegal_ExecuteTileReduction](https://github.com/PTO-ISA/pto-spec/blob/v0.60.0.0/asl/tile/model/legality/reduction-and-expansion.asl)；[TileReductionInitialValue、TileReductionStepWithFlags、ExecuteTileReductionToValue](https://github.com/PTO-ISA/pto-spec/blob/v0.60.0.0/asl/tile/model/execution/reduction.asl)。
