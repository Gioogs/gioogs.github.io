---
---
# TileWriter

Writer 的方法只产生输出描述，计算消费描述时才执行对应组装阶段，`finish` 交出完成的 parent。本页定义新接口的调用合同。

## 声明

```cpp
template <typename Parent> class TileWriter {
public:
  TileWriter(); // 全静态有效形状
  TileWriter(size_t valid_rows, size_t valid_cols); // 指定 Parent 有效形状
  TileWriter(const TileWriter &) = delete;
  TileWriter(TileWriter &&) = delete;
  template <typename Part> auto first(size_t cell_offset) &;
  template <typename Part> auto first(size_t cell_offset, size_t valid_rows,
                                      size_t valid_cols) &;
  template <typename Part> auto middle(size_t cell_offset) &;
  template <typename Part> auto middle(size_t cell_offset, size_t valid_rows,
                                       size_t valid_cols) &;
  template <typename Part> auto last(size_t cell_offset) &;
  template <typename Part> auto last(size_t cell_offset, size_t valid_rows,
                                     size_t valid_cols) &;
  template <typename Part> auto single(size_t cell_offset) &;
  template <typename Part> auto single(size_t cell_offset, size_t valid_rows,
                                       size_t valid_cols) &;
  Parent finish() &;
};
```

## 输入输出角色

| 对象 | Readable 输入 | Writable 输出 |
| --- | --- | --- |
| 已定义普通 Tile | 是 | 是 |
| Reader.read 返回描述 | 是 | 否 |
| Writer.first/middle/last/single 返回描述 | 否 | 是 |
| Reader/Writer 本身 | 否 | 否 |

上表为 Local 数值协议；Shared Reader 描述属于 `SharedReadable`，不属于 Local `Readable`。Shared Writer 阶段描述由 `SharedWritable` 的子集 `SharedAssemblyOutput` 接受，不属于 Local `Writable`。

Reader 只借用已完成 parent；read 不复制数据，可重读、重叠读取，借用不可超出 parent 生命周期。`TileWriter<Parent>` 持有输出 parent；first/middle/last/single 返回的写入描述只在对应 Writer 的生命周期内有效，每条描述只能消费一次。未完成 Writer 无法构造 Reader，也不能转换为输入 Tile。

## Parent 与 Part 约束

Parent 须为完整的普通 Tile 或 SharedTile，不能是分片范围载体或 Writer 输出描述。Parent 使用 CUBE 或无分块的 RowMajor 布局，具有合法有效尺寸；Local Parent 容量不超过 64 KiB，Shared Parent 容量不超过 256 KiB。

| 对象 | 条件 |
| --- | --- |
| Part | 完整普通 Tile 形状，dtype 与 Parent 一致；BFractal、SFractal 与 Parent 一致 |
| Part 容量 | 精确的 128 B～256 KiB 二次幂容量（SizeCode 1～12），且不超过 Parent 容量 |
| CUBE Parent 的 Part | `Rows` 与 Parent 的 `Rows` 相等；M32 的 64 位元素片段起点和跨度须覆盖完整 CELL 对 |
| RowMajor Parent 的 Part | 行列不超出 Parent 物理行列；起点不得跨行折行，多行片段须保持 Parent 行距 |
| 默认构造 | 仅当 Parent 的有效行列均非 DYNAMIC 时可用 |
| 显式构造 | 指定的有效形状须为正并落在 Parent 物理行列内；Parent 的非 DYNAMIC 轴须与模板值一致 |

阶段方法与 finish 只能在 Writer 左值上调用；Writer 不可复制、不可移动。

<a id="finish"></a>

Writer 的方法只产生输出描述，计算消费描述时才执行对应阶段。以下保存 INIT 结果及对象状态机的规则适用于 Local Writer。first 绑定 INIT 并保存唯一 parent；middle/last 引用该 parent，不产生新真实 Tile 输出；last 完成发布。single 绑定 INIT_LAST。finish 只交出已保存的 first/single 结果，不生成结束指令，也不为之前的计算补 LAST。

Local Writer 的合法调用顺序为 first、零次或多次 middle、last、finish，或 single、finish。状态为 Empty→first→Open→middle*→last→Complete→finish→Finished，single 从 Empty 直接到 Complete。描述仅消费一次；不允许重复 first、请求下一阶段前未消费当前描述、跳过未消费描述、提前/重复 finish、LAST 后写入。finish 只能在最终阶段被消费后调用一次。析构不隐式完成。

## Shared Writer：目标身份与阶段透传

`TileWriter<SharedTile<Shape>>` 保存 Shared 目标身份、Parent 几何及输出描述所需的信息。同一 Shared 目标的各 Writer 对象须绑定同一个 Core-wide Sx；这是库与 lowering 的目标身份合同，不能各自独立分配成不同 Sx；各对象通过本地引用该共同身份。每个 Writer 只能绑定一次；绑定时须使用已定义的 Shared 身份，且有效形状须与 Writer 匹配。

first/middle/last/single 构造阶段描述，由消费描述的 TileOP 透传到底层。first 生成分配目标的 B.IOS 与 INIT；middle/last 通过同一个 Sx 的 source-form B.IOS（保留 .reuse）和紧邻的 B.VIEW.DST（旧称 B.ASSEMBLE）选择正在组装的 generation。合法性由整个 generation 的阶段、覆盖及发布规则决定，不要求单个 Writer 对象独立经历 first 到 last。

因此，一次调用可以只消费 middle 或 last，而 first 由更早的调用执行。描述仍只能消费一次，不能遗漏协议要求的参与阶段；single 表示 INIT_LAST，是否允许由具体操作及 generation 合同决定，不能解释为“每个提交各写一次”。

Shared finish 交出指向同一 Sx 的 SharedTile 句柄，不需要读取其他对象保存的 INIT 结果，也不要求当前对象执行过 last。它不发指令、不补 LAST、不等待或完成同步，也不证明 generation 已发布。句柄的 payload 只能按 Shared 发布、就绪和消费规则读取，不能借 finish 绕过未完成 generation 的输入限制。阶段执行与消费者的顺序仍须满足底层合同。

具体合同见[Shared 存储合同](storage-boundaries.md#shared-writer)。阶段序列须由调用者显式写出，不自动分派跨调用点的提交阶段。

### 普通 Shared TLSU 的提交映射

Shared generation 按提交集合和 ordinal 识别。每个匹配提交加入一次；完整且无重叠的覆盖与全部提交就绪共同决定发布。

普通 Shared TMOV 已有明确的 single 路径：单线程在同一生产位置依次提交 INIT_LAST，使用相同 Sx 和 parent，每次提交使用独立 offset；owner 收齐全部提交与合法覆盖后统一发布。完整输入、调用和输出见 [TMOV single](isa/TMOV.md#单线程依次提交的-shared-single)。single 编码在到达顺序下由 owner 归并为一次 generation。普通 Shared TLSU 的跨调用点 first/middle/last 映射仍在接口设计核对范围中。

## 阶段选择

当前接口不提供顺序片段迭代器 `fragments<Part>(count)`，每个阶段须由调用者显式选择并给出 `cell_offset`。单项使用 `single`；多项依次使用 `first`、零次或多次 `middle`、`last`。每个写入描述须消费一次后才能请求下一阶段，最终阶段被消费后才能调用 `finish`。

## 示例：不同大小、非顺序写入

```cpp
using Parent = VecTileM32<float, 32, 8, BankDistribution::Contiguous>;
using Large = VecTileM32<float, 32, 4, BankDistribution::Contiguous>;
using Small = VecTileM32<float, 32, 2, BankDistribution::Contiguous>;
// x/y 是已定义 Parent；以下使用新接口。
TileReader<Parent> xr(x), yr(y);
TileWriter<Parent> output;
TADD(output.first<Large>(4), xr.read<Large>(4), yr.read<Large>(4));
TADD(output.middle<Small>(0), xr.read<Small>(0), yr.read<Small>(0));
TADD(output.last<Small>(2), xr.read<Small>(2), yr.read<Small>(2));
auto result = output.finish();
```

三次写入覆盖 [4,8)、[0,2)、[2,4) CELL，阶段不由位置决定。FIRST 不必位于零，LAST 不必位于物理末端。范围须不重叠、在 parent 内并满足最终合法前缀覆盖；片段 dtype、布局、容量和更强对齐按架构校验。

违反调用合同属于未定义行为；Clang 可在编译期诊断部分常量参数错误，动态参数和动态控制流由调用者满足合同，库不提供完整运行时检测。所有 TileOP 顺序副作用必须在 IR 与机器层落实；C++ 成员保存 parent 不能自行阻止 use 越过 LAST。循环内 INIT 的 PHI/相对索引分析也需后端支持，推荐 lowering 做首尾 peeling。

相关：[TileReader](reader.md)。

## 动态有效形状

带 valid_rows/valid_cols 的重载以元素为单位提供本次 Part 有效形状，两轴均以显式值为准，即使 Part 模板对应轴已有静态有效维度。省略这两个参数的重载使用 Part 模板的有效维度，要求两轴均非 DYNAMIC；若任一轴为 DYNAMIC，须使用显式维度重载并传入两轴。这是省略参数的重载没有运行时 Part 对象可提供维度所需的接口规则，不限制动态片段本身。不从 Parent 有效形状或 CELL 偏移猜测 Part 形状。显式维度的合法性由 assemble 和消费操作检查，不额外要求与模板中的有效维度逐轴相等。显式传入的有效行数和列数须均为正，且不超过 Part 的物理行列。Writer 的动态 Parent 在构造时确定最终有效形状；各次写入不能改变它。Part 含有动态轴时，须使用带显式有效行列的阶段重载；有动态尾片时以 `last<Part>(offset, rows, cols)` 写尾片，仅一片时使用 `single`。物理容量仍由 Part 类型决定。

## 维度与范围绑定

消费 Writer 描述时分别绑定下列信息：

| 信息 | 来源与用途 |
| --- | --- |
| Parent | 构造时确定的 dtype、布局、物理容量与最终有效形状；INIT 分配、后续阶段引用同一个目标 |
| Part 物理几何 | Part 类型决定本次输出布局、行距与物理容量；容量编码为 B.VIEW.DST 的 WriterSizeCode |
| 插入位置与阶段 | cell_offset 按 128 B 换算，first/middle/last/single 选择组装阶段 |
| Part 有效维度 | 描述中显式传入的 rows/cols，或 Part 静态默认值；供按目标区域工作的操作选择维度 |
| 本次结果区域 | 由消费操作的维度来源和结果形状公式确定，按该操作绑定 B.DIM 或专用参数 |

TADD 等按输入选择计算维度的操作使用输入视图及 UserValidCol/Row；Local TLOAD 等按目标选择区域的操作使用输出描述的 Part 有效维度；Shared TLOAD 按 parent 有效形状和列距绑定维度，Part 提供输出范围容量；归约、转换、TIMG2COL 等使用各自的结果形状规则。每次计算的实际结果须满足 Part 的物理几何、容量和该操作的写入规则。Part 的有效维度元数据与计算结果允许不同；padding 和实际写入范围按消费操作及组装合同处理。最终 parent 的覆盖与发布还须通过整个组装序列的检查。

例如 `Part = VecTileM16<float, 16, 2, BankDistribution::Contiguous>`，`first<Part>(0,4,2)` 保存有效形状 4×2。若 TADD 的两个输入视图有效形状均为 16×2，省略维度实参时计算 16×2；传入 `UserValidCol=2, UserValidRow=4` 时计算 4×2。两种调用的 WriterSizeCode 均来自相同 Part 物理容量。换成按目标选区的 Local TLOAD 时，输出描述提供 4×2 的目标区域。整个序列的其他片段仍须满足对应操作的覆盖与发布条件。

编译绑定与上述来源保持一致：有效计算维度进入操作参数；Part 容量与偏移进入范围修饰；Parent 身份由 INIT 保存并供后续阶段及 finish 使用。

## 单片容量

偏移、Part 容量和有效行列的对应关系见[片段调用示例](fragment-geometry.md#读取一个片段)。

## 支持的操作

用对应的操作名传入 Writer 输出描述，再检查该操作页的重载、参数角色和专用约束。各分类的全部操作见[操作索引](README.md#操作索引)；下表列出模板参数接受 Writable 角色的 93 个操作。`TADD_ASS` 是 TADD 的 Writer 续接形式，仅接受非 INIT 阶段的输出描述（middle、last），不接受 first、single 或完整 Writer。

### 逐元素

[TABS](isa/TABS.md)、[TADD](isa/TADD.md)、[TAND](isa/TAND.md)、[TEX2](isa/TEX2.md)、[TEX2DIF](isa/TEX2DIF.md)、[TEXP](isa/TEXP.md)、[TEXPDIF](isa/TEXPDIF.md)、[TFMA](isa/TFMA.md)、[TFMAS](isa/TFMAS.md)、[TLG2](isa/TLG2.md)、[TLOG](isa/TLOG.md)、[TMAX](isa/TMAX.md)、[TMIN](isa/TMIN.md)、[TMUL](isa/TMUL.md)、[TNEG](isa/TNEG.md)、[TNOT](isa/TNOT.md)、[TOR](isa/TOR.md)、[TRECIP](isa/TRECIP.md)、[TRELU](isa/TRELU.md)、[TRSQRT](isa/TRSQRT.md)、[TSEL](isa/TSEL.md)、[TSHL](isa/TSHL.md)、[TSHR](isa/TSHR.md)、[TSQRT](isa/TSQRT.md)、[TSUB](isa/TSUB.md)、[TXOR](isa/TXOR.md)

### 标量

[TADDS](isa/TADDS.md)、[TANDS](isa/TANDS.md)、[TEXPANDS](isa/TEXPANDS.md)、[TMAXS](isa/TMAXS.md)、[TMINS](isa/TMINS.md)、[TMULS](isa/TMULS.md)、[TORS](isa/TORS.md)、[TSELS](isa/TSELS.md)、[TSHLS](isa/TSHLS.md)、[TSHRS](isa/TSHRS.md)、[TSUBS](isa/TSUBS.md)、[TXORS](isa/TXORS.md)

### 规约

[TCOLARGMAX](isa/TCOLARGMAX.md)、[TCOLARGMIN](isa/TCOLARGMIN.md)、[TCOLMAX](isa/TCOLMAX.md)、[TCOLMIN](isa/TCOLMIN.md)、[TCOLSUM](isa/TCOLSUM.md)、[TROWARGMAX](isa/TROWARGMAX.md)、[TROWARGMIN](isa/TROWARGMIN.md)、[TROWMAX](isa/TROWMAX.md)、[TROWMIN](isa/TROWMIN.md)、[TROWSUM](isa/TROWSUM.md)

### 广播

[TCOLEXPAND](isa/TCOLEXPAND.md)、[TCOLEXPANDADD](isa/TCOLEXPANDADD.md)、[TCOLEXPANDEX2DIF](isa/TCOLEXPANDEX2DIF.md)、[TCOLEXPANDEXPDIF](isa/TCOLEXPANDEXPDIF.md)、[TCOLEXPANDMAX](isa/TCOLEXPANDMAX.md)、[TCOLEXPANDMIN](isa/TCOLEXPANDMIN.md)、[TCOLEXPANDMUL](isa/TCOLEXPANDMUL.md)、[TCOLEXPANDSUB](isa/TCOLEXPANDSUB.md)、[TROWEXPAND](isa/TROWEXPAND.md)、[TROWEXPANDADD](isa/TROWEXPANDADD.md)、[TROWEXPANDEX2DIF](isa/TROWEXPANDEX2DIF.md)、[TROWEXPANDEXPDIF](isa/TROWEXPANDEXPDIF.md)、[TROWEXPANDMAX](isa/TROWEXPANDMAX.md)、[TROWEXPANDMIN](isa/TROWEXPANDMIN.md)、[TROWEXPANDMUL](isa/TROWEXPANDMUL.md)、[TROWEXPANDSUB](isa/TROWEXPANDSUB.md)

### 比较与转换

[TCMP](isa/TCMP.md)、[TCMPS](isa/TCMPS.md)、[TCVT](isa/TCVT.md)

### 序列与 Local 索引

[TCI](isa/TCI.md)、[TCI_2D](isa/TCI_2D.md)、[TCI_COL](isa/TCI_COL.md)、[TCI_ROW](isa/TCI_ROW.md)、[TGATHER](isa/TGATHER.md)、[TSCATTER](isa/TSCATTER.md)

### 重排

[TPACK](isa/TPACK.md)、[TPERMUTE](isa/TPERMUTE.md)、[TSHUFFLE](isa/TSHUFFLE.md)、[TUNPACK](isa/TUNPACK.md)

### 传输

[GMOV](isa/GMOV.md)、[TLOAD](isa/TLOAD.md)、[TMOV](isa/TMOV.md)

### 索引 GM

[MGATHER](isa/MGATHER.md)、[MGATHER_MASK](isa/MGATHER_MASK.md)

### 原子

[MGATHER_ADD](isa/MGATHER_ADD.md)、[MGATHER_AND](isa/MGATHER_AND.md)、[MGATHER_CAS](isa/MGATHER_CAS.md)、[MGATHER_DEC](isa/MGATHER_DEC.md)、[MGATHER_EXCH](isa/MGATHER_EXCH.md)、[MGATHER_INC](isa/MGATHER_INC.md)、[MGATHER_MAX](isa/MGATHER_MAX.md)、[MGATHER_MIN](isa/MGATHER_MIN.md)、[MGATHER_OR](isa/MGATHER_OR.md)、[MGATHER_XOR](isa/MGATHER_XOR.md)

### 地址与块操作

[TLEA](isa/TLEA.md)
