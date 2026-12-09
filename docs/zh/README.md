# PTO-C 文档导航

这里是 PTO-C 文档的入口页，用于按主题定位文档。

> 操作页的接口和示例取自待实现的接口规范，不是已发布 SDK 的接口。完整的规范状态和照示例编译失败时的处理办法见[项目总览](../../README.md)开头。

## 文档分类

### 操作参考

- [操作列表](isa/README.md)：按类别组织的操作页索引，每个操作一页。

## 公共概念

操作页反复使用的概念在本节定义一次。各操作页在首次使用处给出简短解释，并链接到这里。完整定义见接口规范的[公共类型与单位](https://linxisa.github.io/PTO-C/#CommonTypes)、[操作数协议](https://linxisa.github.io/PTO-C/#OperandRoles)和[存储边界](https://linxisa.github.io/PTO-C/#StorageBoundaries)。下表的概念名链接到接口规范中的对应说明。

### 存储位置

| 概念 | 含义 |
| --- | --- |
| [PE](https://linxisa.github.io/PTO-C/#ProgrammingModel--一个-pe-计算一块数据) | 处理单元，编号为 0 至 3。每个 PE 使用自己的 Local Tile。有的操作由每个 PE 各自执行，有的操作要求同一 core 的四个 PE 到达同一协作调用位置 |
| [Local](https://linxisa.github.io/PTO-C/#CommonTypes--local-与-shared-分配容量) | Local Tile 所在的存储。每个 PE 使用自己的 Local Tile。单个 Local 对象的分配容量为 128 B～64 KiB |
| [Shared](https://linxisa.github.io/PTO-C/#CommonTypes--shared-与-gm) | 用 `SharedTile<Shape>` 描述的存储。同一 core 的四个 PE 可以在同一调用位置协作写入同一个 Shared 目标。Shared 数据由相应 producer 写入，必须由合法 producer 发布后才能读。单个 Shared 对象的分配容量为 128 B～256 KiB |
| [GM](https://linxisa.github.io/PTO-C/#CommonTypes--shared-与-gm) | 全局内存。`TLOAD`、`TSTORE` 通过 GM 视图访问它，使用视图的形状和步长 |
| [GM 视图](https://linxisa.github.io/PTO-C/#CommonTypes--globalmemoryview) | `global_tensor<Element, RowMajor<Rows, Cols>>`，用 GM 指针建立的外部矩阵视图，提供 GM 基址、元素类型和布局信息，描述已有内存，不分配存储。可读输入的元素类型带 `const`，例如 `global_tensor<const float, RowMajor<16, 8>>`；可写目标不带，例如 `global_tensor<float, RowMajor<16, 8>>`。`subview(row, col, rows, cols)` 在视图内取一个子区域，参数以元素计，子区域保留行距，见接口规范的 [GM 视图构造与子区域](https://linxisa.github.io/PTO-C/#CommonTypes--gm-视图构造与子区域) |
| [CELL](https://linxisa.github.io/PTO-C/#CommonTypes--单位padding-与掩码) | 128 B 的存储单位。Reader 和 Writer 的 `cell_offset` 以 CELL 计数，字节偏移为 128×cell_offset |
| [设备函数](https://linxisa.github.io/PTO-C/#ProgrammingModel--一个-pe-计算一块数据) | 在设备上执行的函数。接口规范编程模型页的示例 `add32` 是一个设备函数，它把 GM 中的两个矩阵读入 Local Tile，相加后写回 GM |

### Tile 的构成

| 概念 | 含义 |
| --- | --- |
| [Tile](https://linxisa.github.io/PTO-C/#CommonTypes--tile) | 编译器管理的 Tile 值及几何描述。类型 `Tile<Location, Element, Rows, Cols, Layout, ValidRows, ValidCols, ...>` 的前几个模板参数依次是操作数角色、元素类型、物理行数、物理列数、布局、有效行数、有效列数 |
| [元素类型](https://linxisa.github.io/PTO-C/#CommonTypes--tile) | Tile 中每个元素的数值类型，即模板参数 `Element`。接口规范用 FP32、FP16、S8 这样的名字称呼它们，示例中的 C++ 写法例如 FP32 是 `float`，FP16 是 `__half`，S8 是 `int8_t`。packed 低精度类型不能按 C++ 的 `sizeof` 推导逻辑元素数 |
| [物理形状](https://linxisa.github.io/PTO-C/#CommonTypes--形状与容量) | 由 `Rows`、`Cols` 和布局决定，CUBE 布局的物理映射按 CELL 和布局推导。物理形状确定元素的位置和所需的存储 |
| [有效形状](https://linxisa.github.io/PTO-C/#CommonTypes--形状与容量) | Tile 的有效矩形，由 `ValidRows`、`ValidCols` 给出，默认覆盖整个物理形状。写成 `DYNAMIC` 的维度在运行时确定。本次计算取哪个操作数的有效形状由各操作页规定 |
| [分配容量](https://linxisa.github.io/PTO-C/#CommonTypes--形状与容量) | Tile 占用的存储字节数。库根据元素类型、布局和物理形状算出所需存储，容量按二次幂选择，向上取至少 128 B 的最小可用容量 |
| [padding](https://linxisa.github.io/PTO-C/#CommonTypes--单位padding-与掩码) | Tile 有效区域之外的物理元素。输出 padding 不属于数学结果。输入 padding 除非操作明确允许，否则不可消费 |
| [布局](https://linxisa.github.io/PTO-C/#CommonTypes--tile) | 元素在存储中的排列方式，即模板参数 `Layout`，可取 `RowMajor`（按行存放）、`ColMajor`（按列存放）、`CubeM16`、`CubeM32`、`CubeN8`，每个操作逐项限制可用布局。矩阵乘使用 CUBE 布局 |
| [操作数角色](https://linxisa.github.io/PTO-C/#CommonTypes--常用-cube-别名) | Tile 在操作中的身份，即模板参数 `Loc`，例如 `Vec`、`Left`、`Right`、`Acc`。矩阵乘的 A、B、D 分别使用 `Left`、`Right`、`Acc` |

下面的类型来自接口规范的形状例子：

```cpp
using V = pto::Tile<pto::Location::Vec, float, 85, 12,
                    pto::BLayout::RowMajor, 80, 10>;
```

`V` 的物理形状是 85 行 12 列，有效形状是 80 行 10 列。每行存储 12 个 FP32，占 48 B。85 行共需 4080 B，分配容量为 4096 B，容量尾部剩余 16 B。有效区内相邻两行的起点仍相距 48 B。

### 操作数协议

操作页在说明参数时，用下面的协议名称标注每个参数位置接受什么。

| 概念 | 含义 |
| --- | --- |
| [`Readable`](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数) | 输入位置的参数协议。接受已定义的普通 Tile，以及该操作支持的 Reader 片段；不接受 Writer、Writer 输出描述和未完成的 parent |
| [`Writable`](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数) | 输出位置的参数协议。接受普通目标 Tile，以及该操作支持的 Writer 输出描述；不接受 Reader 和 Reader 片段 |
| [普通 Tile](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数) | 已定义的普通 Tile 可在不同调用中扮演输入或输出。因此不使用分片时直接传入 Tile，不需要构造 Reader 或 Writer |
| [完整 Tile](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数) | 第三类参数，只接受满足角色、存储、发布和形状合同的实际 Tile，不接受片段描述。[TMATMUL](isa/TMATMUL.md) 的参数属于这一类 |
| [Reader 片段](https://linxisa.github.io/PTO-C/#Reader--输入输出角色) | `TileReader<Parent>` 的 `read<Part>(cell_offset)` 返回的描述，借用 `Parent` 中从 `cell_offset` 开始、类型为 `Part` 的一个片段，read 不复制数据，借用不可超出 `Parent` 的生命周期。Reader 片段可以作输入，不能作输出 |
| [Writer 输出描述](https://linxisa.github.io/PTO-C/#Writer--声明) | `TileWriter<Parent>` 的 `first`、`middle`、`last`、`single` 返回的输出描述，指定本次结果写入 `Parent` 的哪个片段。Writer 输出描述可以作输出，不能作输入。Local Writer 在 LAST 或 SINGLE 对应的计算完成后调用 `finish()`，取得保存的 `Parent` |

GM 视图与 `Readable` / `Writable` 是不同协议。GM 视图不接受 Reader 片段或 Writer 输出描述，也不参与 Writer 的组装生命周期。

### 参与调用的 PE

| 概念 | 含义 |
| --- | --- |
| [PEMask](https://linxisa.github.io/PTO-C/#StorageBoundaries--shared-tmov-的-pemask) | 选择参与一次调用的 PE 的位掩码，在部分操作中以模板参数出现。PE0、PE1、PE2、PE3 依次对应 bit3、bit2、bit1、bit0，对应的取值是 8、4、2、1，15 表示四个 PE 全部参与。合法取值和默认值由各操作规定，见 [TLOAD](isa/TLOAD.md#pemask-与-pe-的对应) 和 [TSTORE](isa/TSTORE.md#参与写回的-pe) 的参数说明 |

## 操作页结构

每个操作页按下面的顺序组织：

| 节 | 内容 |
| --- | --- |
| 最小例子 | 一段可以直接照着写的调用，并列出输入、输出和数据怎么变 |
| 数学语义 | 操作的数学定义和示意图 |
| 参数与默认值 | 每个参数的方向、含义、单位和默认值，以及重载的选择方法 |
| 类型、布局与容量 | 可用的元素类型、布局限制和容量要求 |
| 约束 | 可以逐条检查的条件，附合法和不合法的写法 |
| 特殊用法 | 该操作特有的用法和容易出错的地方 |
| 完整声明 | 头文件中的全部重载 |
| 分片 | Reader 片段和 Writer 输出描述在本操作中的用法 |

各页按操作的特点增设小节，例如 [TSTORE](isa/TSTORE.md) 的“原子更新”。上表中各节的顺序不变。

页内有两种标记需要区分：

- “说明”引用块：本站按接口规范的规则推导或改编的内容，不是规范原文。
- 类型表中的“设计允许”和“当前实现可用”：前者指接口规范允许这种组合，后者指某个 SDK 已经实现并能运行。接口规范不标注实现版本，后者一律标为待验证。

## 目录结构

`docs/` 目录如下：

```text
├── zh/
│   ├── README.md          # 文档导航（本页）
│   └── isa/               # 操作参考，每个操作一页
│       ├── README.md      # 操作列表
│       ├── TADD.md
│       └── ...
└── figures/               # 操作页使用的示意图
```

## 相关入口

- [根目录 README](../../README.md)：项目定位、内容范围与规范状态
