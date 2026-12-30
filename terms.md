---
---
# 常用术语

操作页反复使用的术语在本页定义一次，完整定义见各术语链接的目标页。

## 存储位置

| 术语 | 含义 |
| --- | --- |
| [Bank](programming-model.md#把有效行分到多个-bank) | Local 物理存储的四个存储体；Local Tile 的物理行分属各 Bank |
| [Local](types.md#local-与-shared-分配容量) | 单对象分配容量 128 B～64 KiB；编码为 B.IOT SizeCode 1..10 |
| [Shared](types.md#shared-与-gm) | `SharedTile<LocalTile>` 使用对应 Tile 的 dtype/几何描述 Shared 存储；Shared 数据由相应 producer 写入，必须由合法 producer 发布后才能读。单对象分配容量 128 B～256 KiB；编码为 B.IOS SizeCode 1..12 |
| [GM](types.md#shared-与-gm) | 全局内存 |
| [Normal 区 / Right 区](storage-boundaries.md#shared-与矩阵的存储合同) | Shared 槽位两区：Normal 为 S1–S23，可按 TMOV 与 Local 搬运；Right 为 S24–S31，仅矩阵右输入，由 FP16 TLOAD 直装，不参与 TMOV |
| [组装（B.VIEW.DST）](writer.md#shared-writer目标身份与阶段透传) | Writer 提交输出片段的底层指令，编码为 B.VIEW.DST（旧称 B.ASSEMBLE）；Reader 选择输入片段对应 B.VIEW.SRC |
| [GM 视图](types.md#globalmemoryview) | `GlobalMemoryView` 是 GM 内存视图的模板约束，`global_tensor<Element, Layout>` 属于该协议，用 GM 指针建立外部矩阵视图，不分配内存；`TLOAD`/`TSTORE` 使用它的形状和步长。`subview` 是内存视图操作，与 TileReader 的 CELL 分片不同 |
| [CELL](types.md#单位padding-与掩码) | CELL 为 128 字节。Reader/Writer `cell_offset`：128 B CELL，字节偏移为 128×`cell_offset` |
| [设备函数](programming-model.md#单线程计算一块数据) | 本手册所有示例为设备函数片段；完整调用模型见[编程模型](programming-model.md) |

## Tile 的构成

| 术语 | 含义 |
| --- | --- |
| [Tile](types.md#tile) | 编译器管理的 Tile 值及几何描述。类型 `Tile<Location, Element, Rows, Cols, Layout, ValidRows, ValidCols, ...>` 的前几个模板参数依次是操作数角色、元素类型、物理行数、物理列数、布局、有效行数、有效列数 |
| [元素类型](types.md#tile) | 模板参数 `Element`，即 backing dtype。packed 低精度类型不能按 C++ 的 `sizeof` 推导逻辑元素数 |
| [物理形状](types.md#形状与容量) | `Rows`、`Cols` 和布局；CUBE 的物理映射按 CELL 和布局推导。物理形状确定元素位置和所需存储 |
| [有效形状](types.md#形状与容量) | 静态有效维，或动态轴在对象中保存的值；描述有效矩形。`ValidRows`/`ValidCols` 默认覆盖物理矩形，`DYNAMIC` 表示运行时维度。操作页规定本次计算取哪个操作数的维度 |
| [分配容量](types.md#形状与容量) | 根据元素类型、布局及物理形状选择可编码的容量，确定 Tile 占用的存储字节数。库根据 dtype、布局和物理形状计算所需存储，向上选择至少 128 B 的最小可用容量；容量按二次幂选择 |
| [padding](types.md#单位padding-与掩码) | 有效区域外的物理元素。输出 padding 不属于数学结果。默认 Null padding 未定义；输入 padding 除非该操作明确允许，否则不可消费 |
| [布局](types.md#tile) | 模板参数 `Layout` 与 `SubLayout` 共同描述存储。`Layout` 可取 RowMajor、ColMajor 或 CubeM16/CubeM32/CubeN8，操作逐项限制。CUBE 执行矩阵乘 |
| [Bank 行分布](types.md#local-tile-的-bank-行分布) | 模板参数 `Distribution`，取 `BankDistribution::Contiguous` 或 `BankDistribution::Split`；视图、TileArray 和临时 Tile 从父 Tile 提取分布 |
| [Contiguous](types.md#local-tile-的-bank-行分布) | 连续分布：行按每 Bank 行块连续填充 |
| [Split](types.md#local-tile-的-bank-行分布) | 将有效行按 Bank 均分；只对支持该分布的 Local 创建路径开放 |
| [操作数角色](types.md#常用-cube-别名) | 模板参数 `Loc`，取值为 Vec、Left、Right、Acc、Bias 等操作数角色。矩阵乘的 Local 输入分别用 Left 和 Right 角色指定存储布局 |

## 操作数协议

| 术语 | 含义 |
| --- | --- |
| [`Readable`](operand-roles.md#三类参数) | 操作数协议。接受的值：已定义普通 Tile；该操作支持的 Reader 片段。不接受的值：Writer、Writer 输出描述、未完成 parent |
| [`Writable`](operand-roles.md#三类参数) | 操作数协议。接受的值：普通目标 Tile；该操作支持的 Writer 输出描述。不接受的值：Reader、Reader 片段 |
| [普通 Tile](operand-roles.md#三类参数) | 普通 Tile 可在不同调用中扮演输入或输出 |
| [完整 Tile](operand-roles.md#三类参数) | 接受的值：满足角色、存储、发布和形状合同的实际 Tile。不接受的值：未明确开放的片段描述 |
| [Reader 片段](reader.md#输入输出角色) | Reader.read 返回描述。Reader 只借用已完成 parent；read 不复制数据，可重读、重叠读取，借用不可超出 parent 生命周期。Local 描述为 Readable 输入，Shared 描述为 SharedReadable 输入；均不是 Writable 输出 |
| [Writer 输出描述](writer.md#声明) | Writer.first/middle/last/single 返回描述。Writer 的方法只产生输出描述，计算消费描述时才执行对应阶段。Readable 输入：否；Local 描述为 Writable 输出，Shared 阶段描述为 SharedAssemblyOutput。对 Local Writer，finish 只能在 LAST 或 SINGLE 完成后交出这个 parent |
