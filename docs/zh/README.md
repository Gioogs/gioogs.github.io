# PTO-C 文档导航

操作页在[操作列表](isa/README.md)中按类别列出，每个操作一页。本站的内容范围和规范状态见[项目总览](../../README.md)。

## 公共概念

操作页反复使用的概念在本节定义一次。各操作页在首次使用处给出简短解释，并链接到这里。完整定义见接口规范的[公共类型与单位](https://linxisa.github.io/PTO-C/#CommonTypes)、[操作数协议](https://linxisa.github.io/PTO-C/#OperandRoles)和[存储边界](https://linxisa.github.io/PTO-C/#StorageBoundaries)。下表的概念名链接到接口规范中的对应说明。

### 存储位置

| 概念 | 含义 |
| --- | --- |
| [PE](https://linxisa.github.io/PTO-C/#ProgrammingModel--一个-pe-计算一块数据) | 处理单元。当前 PE 的编号 `pe`（0 至 3） |
| [Local](https://linxisa.github.io/PTO-C/#CommonTypes--local-与-shared-分配容量) | 单对象分配容量 128 B～64 KiB；编码为 B.IOT SizeCode 1..10 |
| [Shared](https://linxisa.github.io/PTO-C/#CommonTypes--shared-与-gm) | `SharedTile<LocalTile>` 使用对应 Tile 的 dtype/几何描述 Shared 存储；Shared 数据由相应 producer 写入。必须由合法 producer 发布后才能读。单对象分配容量 128 B～256 KiB；编码为 B.IOS SizeCode 1..12 |
| [GM](https://linxisa.github.io/PTO-C/#CommonTypes--shared-与-gm) | 全局内存 |
| [GM 视图](https://linxisa.github.io/PTO-C/#CommonTypes--globalmemoryview) | `GlobalMemoryView` 是 GM 内存视图的模板约束，`global_tensor<Element, Layout>` 属于该协议，用 GM 指针建立外部矩阵视图，不分配内存。视图提供 GM 基址、元素类型和布局信息，并保留底层元素的 const 属性及访问属性。`TLOAD`/`TSTORE` 使用它的形状和步长。可读输入使用 `global_tensor<const float, ...>`，可写目标使用 `global_tensor<float, ...>`，禁止构造时去掉指针 const。`subview` 的矩形必须在父视图内，保留行距和元素 const 属性，只移动基址并改变逻辑形状，不分配或复制数据；GM subview 是内存视图操作，与 TileReader 的 CELL 分片不同，见接口规范的 [GM 视图构造与子区域](https://linxisa.github.io/PTO-C/#CommonTypes--gm-视图构造与子区域) |
| [CELL](https://linxisa.github.io/PTO-C/#CommonTypes--单位padding-与掩码) | CELL 为 128 字节。Reader/Writer `cell_offset`：128 B CELL，字节偏移为 128×`cell_offset` |
| [设备函数](https://linxisa.github.io/PTO-C/#ProgrammingModel--一个-pe-计算一块数据) | 接口规范的所有示例为设备函数片段。编程模型页的设备函数 `add32` 将 GM（全局内存）中两个 32×32 的 FP32 矩阵逐元素相加，并把结果写回 GM |

### Tile 的构成

| 概念 | 含义 |
| --- | --- |
| [Tile](https://linxisa.github.io/PTO-C/#CommonTypes--tile) | Tile 是编译器管理的 Tile 值及几何描述。类型 `Tile<Location, Element, Rows, Cols, Layout, ValidRows, ValidCols, ...>` 的前几个模板参数依次是操作数角色、元素类型、物理行数、物理列数、布局、有效行数、有效列数 |
| [元素类型](https://linxisa.github.io/PTO-C/#CommonTypes--tile) | 模板参数 `Element`，即 backing dtype。packed 低精度类型不能按 C++ 的 `sizeof` 推导逻辑元素数 |
| [物理形状](https://linxisa.github.io/PTO-C/#CommonTypes--形状与容量) | `Rows`、`Cols` 和布局；CUBE 的物理映射按 CELL 和布局推导。物理形状确定元素位置和所需存储 |
| [有效形状](https://linxisa.github.io/PTO-C/#CommonTypes--形状与容量) | 静态有效维，或动态轴在对象中保存的值；描述有效矩形。`ValidRows`/`ValidCols` 默认覆盖物理矩形，`DYNAMIC` 表示运行时维度。操作页规定本次计算取哪个操作数的维度 |
| [分配容量](https://linxisa.github.io/PTO-C/#CommonTypes--形状与容量) | 根据元素类型、布局及物理形状选择可编码的容量，确定 Tile 占用的存储字节数。库根据 dtype、布局和物理形状计算所需存储，向上选择至少 128 B 的最小可用容量；容量按二次幂选择 |
| [padding](https://linxisa.github.io/PTO-C/#CommonTypes--单位padding-与掩码) | 有效区域外的物理元素。输出 padding 不属于数学结果。默认 Null padding 未定义；输入 padding 除非该操作明确允许，否则不可消费 |
| [布局](https://linxisa.github.io/PTO-C/#CommonTypes--tile) | 模板参数 `Layout` 与 `SubLayout` 共同描述存储。`Layout` 可取 RowMajor、ColMajor 或 CubeM16/CubeM32/CubeN8，操作逐项限制。CUBE 执行矩阵乘 |
| [操作数角色](https://linxisa.github.io/PTO-C/#CommonTypes--常用-cube-别名) | 模板参数 `Loc`，取值为 Vec、Left、Right、Acc、Bias 等操作数角色。矩阵乘的 Local 输入分别用 Left 和 Right 角色指定存储布局 |

例如，以下 RowMajor FP32 类型采用允许非二次幂物理列数的形状规则：

```cpp
using V = pto::Tile<pto::Location::Vec, float, 85, 12,
                    pto::BLayout::RowMajor, 80, 10>;
```

每行存储 12 个 FP32，占 48 B。85 行共需 4080 B，分配容量为 4096 B，容量尾部剩余 16 B。有效区有 80 行，每行 10 个元素，相邻两行的起点仍相距 48 B。

### 操作数协议

操作页在说明参数时，用下面的协议名称标注每个参数位置接受什么。

| 概念 | 含义 |
| --- | --- |
| [`Readable`](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数) | 操作数协议。接受的值：已定义普通 Tile；该操作支持的 Reader 片段。不接受的值：Writer、Writer 输出描述、未完成 parent |
| [`Writable`](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数) | 操作数协议。接受的值：普通目标 Tile；该操作支持的 Writer 输出描述。不接受的值：Reader、Reader 片段 |
| [普通 Tile](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数) | 普通 Tile 可在不同调用中扮演输入或输出 |
| [完整 Tile](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数) | 接受的值：满足角色、存储、发布和形状合同的实际 Tile。不接受的值：未明确开放的片段描述。[TMATMUL](isa/TMATMUL.md) 的参数属于这一类 |
| [Reader 片段](https://linxisa.github.io/PTO-C/#Reader--输入输出角色) | Reader.read 返回描述。Reader 只借用已完成 parent；read 不复制数据，可重读、重叠读取，借用不可超出 parent 生命周期。Readable 输入：是；Writable 输出：否 |
| [Writer 输出描述](https://linxisa.github.io/PTO-C/#Writer--声明) | Writer.first/middle/last/single 返回描述。Writer 的方法只产生输出描述，计算消费描述时才执行对应阶段。Readable 输入：否；Writable 输出：是。对 Local Writer，finish 只能在 LAST 或 SINGLE 完成后交出这个 parent |

`GlobalMemoryView` 与 Local Tile 的 `Readable` / `Writable` 是不同协议。GM 视图不接受 Reader 片段或 Writer 输出描述，也不参与 Writer 的组装生命周期。

### 参与调用的 PE

| 概念 | 含义 |
| --- | --- |
| [PEMask](https://linxisa.github.io/PTO-C/#StorageBoundaries--shared-tmov-的-pemask) | PE 参与集合，具体合法集合按算子定义。PEMask 是四 PE 的语义位掩码，PE0 对应 bit3，PE1 对应 bit2，PE2 对应 bit1，PE3 对应 bit0；12（1100）选择 PE0/PE1，14（1110）选择 PE0/PE1/PE2。在 [TSTORE](isa/TSTORE.md#参与写回的-pe) 等重载中，`PEMask` 是编译期参与 PE 位掩码，含义及可用集合按本操作合同；各操作的取值见 [TLOAD](isa/TLOAD.md#pemask-与-pe-的对应) 和 [TSTORE](isa/TSTORE.md#参与写回的-pe) 的参数说明 |
