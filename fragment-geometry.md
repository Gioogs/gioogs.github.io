---
---
# Reader/Writer 的片段位置与范围

## 读取一个片段

`Parent` 是完整 Tile 的类型，`Part` 是本次读取的片段类型。以下调用使用已完成且有效元素已定义的 `parent`。

```cpp
using namespace pto;
using Parent = VecTileM32<float, 32, 8, BankDistribution::Contiguous>; // 1024 B
using Part   = VecTileM32<float, 32, 2, BankDistribution::Contiguous>; // 256 B
// parent 是调用者提供的 Parent 左值
TileReader<Parent> reader(parent);
auto tail = reader.read<Part>(6, 32, 1);
```

| 调用中的值 | 含义 | 本次读取 |
| --- | --- | --- |
| 6 | 从 Parent 起点计数的 CELL 偏移，每个 CELL 为 128 B | 从字节偏移 768 开始 |
| Part | 片段的 dtype、物理布局及容量 | M32 FP32，覆盖字节范围 [768, 1024) |
| 32, 1 | 本次片段的有效行数、列数，单位为元素 | 物理形状为 32×2，有效形状为 32×1 |

## 偏移、范围与布局边界

以 CELL 计数，起点加上 Part 的物理 CELL 数须小于等于 Parent 的 CELL 数。上例的 Parent 占 8 个 CELL，Part 占 2 个。偏移 6 刚好满足 `6 + 2 = 8`，偏移 7 会越界。将有效列数从 2 改为 1，片段仍占 2 个 CELL。运行时偏移遵守相同的范围要求，计算区间时须避免整数溢出；违反范围属于未定义行为，Clang 可在编译期诊断可静态判定的常量偏移错误。

Parent 与 Part 须具有相同 dtype；需要不同元素解释时，仅 Local Reader 片段可使用 [reinterpret_tile](types.md#reinterpret_tile)。Part 须为完整普通 Tile 形状，BFractal、SFractal 与 Parent 一致，容量须为 128 B～256 KiB 的精确二次幂且不超过 Parent 容量。

布局还决定片段可以从哪些 CELL 开始。例如 M32 的 64 位元素用两个 CELL 表示一列，片段的起点和跨度均须以两个 CELL 为单位。CUBE Parent 的 Part 须保持与 Parent 相同的 `Rows`；RowMajor Parent 的 Part 行列不超出 Parent 物理行列，起点不得跨行折行，多行片段须保持 Parent 行距。Reader 对 Parent 的借用条件及省略有效维度时的取值见 [Reader](reader.md)。

## 写入同一位置

对同类型的 Parent 和 Part，`writer.first<Part>(6, 32, 1)` 选择相同的 256 B 目的范围，并提供 32×1 的片段有效形状。将该描述传给支持 Writer 输出的生产操作，首笔操作执行 INIT 并写入偏移 6 处。本次计算的维度来源见生产操作页。后续写入和最终覆盖见 [Writer](writer.md)。

当前接口不提供顺序片段迭代器；每个片段的 CELL 偏移由调用者显式传入。使用上例 Part 时，连续四项的起点可由调用者分别指定为 0、2、4、6。

## 单片容量

Part 的存储类别决定可用的容量编码。Local 和 Shared 的容量表见[公共类型](types.md#local-与-shared-分配容量)。Reader/Writer 片段的容量还须为精确的 SizeCode 1～12 二次幂容量（128 B～256 KiB），且不超过 Parent 容量。

## 序列和 Local 索引

TCI/TCI_2D/TCI_ROW/TCI_COL 的 r/c 从输出 Part 的 0 开始；每个片段的 s 独立提供，库不根据 CELL 偏移调整起点。

TGATHER 的 off 是源 Part 内的行号，必须小于源 Part 的有效行数；列坐标保持 Part 内的列号。TSCATTER 的 off 是目标 Part 内的行号；零初始化仅作用于本次目标 Part，不清除其他 Writer 片段。重复目标检查作用于本次调用，Writer 的各物理片段仍须互不重叠。索引不会因 CELL 偏移自动加减 Parent 行号。

## 按操作查询片段约束

| 算子族 | 输入与输出 Part 的合同 |
| --- | --- |
| [逐元素、标量](elementwise-rules.md) | 相同计算几何，dtype 配对符合该算子；各输入可选不同 CELL 偏移 |
| [行归约](reduction-rules.md) | 输入 R×C，输出 R×1；仅归约选中片段的 C 列 |
| [列归约](reduction-rules.md) | 输入 R×C，输出 1×C；仅归约选中片段的 R 行 |
| [ARG 归约](reduction-rules.md) | 返回片段内从 0 开始的元素索引；库不推导全 parent 坐标 |
| [ROW 广播](broadcast-rules.md) | 矩形 R×C 配广播源 R×Cb（Cb≥1），按 BroadcastByteOffset 选列，输出 R×C |
| [COL 广播](broadcast-rules.md) | 矩形 R×C 配广播源 Rb×C（Rb≥1），读取第0行，输出 R×C |
| [TCVT](isa/TCVT.md) | 输入/输出相同逻辑有效 R×C；各自按 dtype 推导物理容量和 SizeCode，满足该布局的转换规则 |
| [TPERMUTE](isa/TPERMUTE.md) | 每个源表在 Part 内建立；U8 索引按输出元素字节数扩展；不得索引选中表外的 parent 数据 |
| [TSHUFFLE](isa/TSHUFFLE.md) | lane/segment 从 Part 的第 0 行计，边界处理相对于 Part 有效区域；完整 segment 和控制 word 映射须保留 |
| [TPACK / TUNPACK](isa/TPACK.md) | 按 Part 内 raw-word 配对和选中字节有效范围校验；尾 word 与 U64 配对条件见操作页；输出列数按目标 dtype 换算 |

沿归约轴分片得到部分归约，finish 只组装结果，不自动求和或合并极值。广播源和矩形源须由调用者选择匹配的逻辑区域，相同 CELL 偏移不保证逻辑对应。所有更严格的布局、dtype、固定形状和物理行对齐要求仍适用。
