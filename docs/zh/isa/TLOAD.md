# TLOAD

## 简介

将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。

## 示意图

![TLOAD](../../figures/TLOAD.svg)

## 数学语义

对普通 RowMajor 布局、非 packed 的元素类型，`dst` 第 r 行、第 c 列的元素从 GM 的下面这个地址读取：

```
dst[r,c] = load(src.base + r * row_stride_bytes + c * sizeof(element))
```

- `src.base` 是 GM 视图的起始地址，`row_stride_bytes` 是相邻两行起点之间的字节距离，`sizeof(element)` 是单个元素的字节数。
- GM 必须覆盖按上式实际访问到的全部地址。
- 目标是 Local Tile 时，要加载的行数 R 和列数 C 由目标 Tile 的计算视图决定。
- 目标是 Shared Tile 时，R 和 C 由 parent 的有效区域决定，物理列距同样由 parent 提供。
- 目标是 Local CUBE 时，元素的逻辑坐标 `[r,c]` 不变，只是元素在 Tile 内的物理排列方式改变。
- 加载不使用 `dst` 中原有的值，对 GM 只读不写。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <Writable D, GlobalMemoryView G>
void TLOAD(D &&dst, const G &src);

template <TmaPadValue Pad, Writable D, GlobalMemoryView G>
  requires is_cube_layout_v<D>
void TLOAD(D &&dst, const G &src);

template <is_tile_data_v shp, int PEMask, GlobalMemoryView gm_shape>
SharedTile<shp> TLOAD(const gm_shape &src);

template <WeightLayoutEnum WeightLayout, int PEMask = 1,
          is_tile_data_v shp, GlobalMemoryView gm_shape>
void TLOAD(SharedTile<shp> &dst, const gm_shape &src,
           WeightTLOADParams params);

template <int PEMask, SharedWritable D, GlobalMemoryView G>
void TLOAD(D &&dst, const G &src);
```

实参类型、显式模板参数与参数列表共同决定重载选择：

| 调用形式 | 选择条件 | 默认行为 |
| --- | --- | --- |
| `TLOAD(dst, src)` | Local Writable 目标 | CUBE 目标使用 Zero padding |
| `TLOAD<Pad>(dst, src)` | Local CUBE Writable 目标 | Pad 显式指定 |
| `TLOAD<shp, PEMask>(src)` | 返回完整 SharedTile | shp、PEMask 显式指定 |
| `TLOAD<WeightLayout, PEMask>(dst, src, params)` | 完整 Shared 权重目标 | PEMask 默认 1 |
| `TLOAD<PEMask>(dst, src)` | SharedWritable 目标 | PEMask 显式指定 |

| 重载 | `dst` 的协议 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| Local TLOAD | Writable | Local | — | Local Writer |
| 显式 Pad 的 Local CUBE TLOAD | Writable | Local CUBE | — | Local CUBE Writer |
| Shared 目标形式 | SharedWritable | Shared | — | Shared Writer |
| 权重加载 | `SharedTile<shp>` | 完整 Shared | — | — |

`Pad` 为 Local CUBE 尾部填充值，取 Zero、Max、Min 或 Null，仅 CUBE 重载有效。`PEMask` 为编译期参与 PE 位掩码：普通 Shared 重载显式指定，权重重载为 1。返回值形式 `TLOAD<shp, PEMask>(src)` 直接返回完整 SharedTile，没有 Writer 参数。

### 权重参数构造

```cpp
struct WeightTLOADParams {
  uint64_t shape_word = 0;
  uint64_t start_word = 0;
};
constexpr WeightTLOADParams make_weight_tload_params(
    uint16_t cin, uint16_t cout, uint8_t kernel_h, uint8_t kernel_w,
    uint32_t n_start = 0, uint32_t k_start = 0);
```

`cin`/`cout` 为输入/输出通道数，`kernel_h`/`kernel_w` 为核高/宽，均为必填；`n_start`/`k_start` 为 N/K 元素窗口起点，默认均为 0。构造器只打包参数，不执行加载，无内存副作用；窄类型实参在 C++ 转换后打包，调用者须在转换前保证数值可表示。

## 示例

### 基础用法

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Matrix = VecTileM32<float, 32, 32>;
using GM = global_tensor<float, RowMajor<32, 32>>;
using GMInput = global_tensor<const float, RowMajor<32, 32>>;

void load_matrix(Matrix &dst, const float *input) {
  GMInput src(input);
  TLOAD(dst, src);
}
```

若 input[r*32+c] 为 r*32+c，dst 的逻辑元素 `[r,c]` 具有相同值；其物理存储已经变为 CUBE_M32。调用方须保证 GM 生命周期与访问同步；TLOAD 不等于对任意其他生产者完成同步。

### Shared 返回值、指定目标与权重

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Shape = Tile<Location::Vec, __half, 8, 16>;
using Shared = SharedTile<Shape>;
using GMInput = global_tensor<const __half, RowMajor<8, 16>>;
Shared load_shared(const __half *input) {
  GMInput source(input);
  return TLOAD<Shape, 8>(source);
}
void load_into_shared(Shared &dst, const __half *input) {
  GMInput source(input);
  TLOAD<8>(dst, source);
}
void load_weights(Shared &dst, const __half *weights) {
  GMInput source(weights);
  auto params = make_weight_tload_params(16, 8, 1, 1);
  TLOAD<OHWI2NK, 8>(dst, source, params);
}
```

这些函数按内联设备代码使用。每个 input/weights 指向 256 B 连续可读 FP16 数据，元素初始化为其线性下标。仅 PE0 执行整块 Shared 发布，结果逻辑值为 r*16+c。权重例的 C0=16、C1=1、K=16、N=8，OHWI 地址与输出 NK 一致。单 bit mask 为 1/2/4/8 时分别选择对应 PE 完成整块发布；多 PE 的组装另按 Writer 分支调用。

### CUBE padding 与尾片

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Tail = VecTileM32<float, 32, 8, 20, 5>;
using Source = global_tensor<const float, RowMajor<20, 5>>;
void load_tail(Tail &dst, const float *input) {
  Source src(input);
  TLOAD<TmaPadValue::Null>(dst, src);
}
```

input 指向 100 个连续可读 FP32 值，结果有效 20×5 逐元素相等；物理 M32 32×8 为 1024 B，其余位置为未定义的 Null padding。Pad=Zero 时尾部写原始零，Max/Min 分别使用 dtype 对应的极值 padding。

以上示例按规范推导，未编译或运行硬件。

## 约束

| 项目 | 规则 |
| --- | --- |
| GM 视图 | `src` 满足 GlobalMemoryView 协议：源 GM 必须可读，元素类型与加载目标匹配，GM 必须覆盖实际访问的地址集合。`const G &` 限制的是视图描述对象的修改；实际地址的有效性、对齐和访问权限由调用者保证 |
| dtype | 同类型传输；FP64/32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E8M0；E2M1X2、E1M2X2、HiF4X2、S4X2、U4X2；S/U 8、16、32、64 |
| 类型转换 | 普通 TLOAD 没有目标转换 dtype 参数，不用于数值 cast；CUBE 路径显式要求源目标 dtype 相同 |
| stride | `global_tensor` 构造器的 stride 按元素表达，wrapper 的 `GetStrideBytes(3)` 换算为汇编所需的字节跨度；传入 pitched 子矩阵时不能提前再乘一次元素字节数。packed 类型的地址关系按其存储格式计算，不能套用 `sizeof(element)` 公式 |
| 容量 | Local 活动容量 128 B..64 KiB，Shared 为 128 B..256 KiB；CUBE CELL 存储必须装入目标容量 |
| 有效区域 | 正行列数且不超过物理形状，GM 对应地址可访问；普通加载的有效区外数据不作为已定义结果使用 |
| Local CUBE | CubeM16→ND2M16，CubeM32→ND2M32，CubeN8→ND2N8。普通 CUBE 加载使用 Zero padding；`TLOAD<Pad>` 可指定 Zero、Max、Min 或 Null，Max/Min 使用 dtype 对应的填充值，Null 尾部保持未定义。CUBE 有效区按目标坐标加载、尾部按 Pad；普通模式的 padding 不作为有效输入 |
| CUBE 类型域 | HiF4X2 排除；M16 排除 b64，M32 的 FP64/S64/U64 使用双 CELL；N8 的 U64 只用于 ND2N8 加载参数载体 |
| Shared PEMask | 完整 Shared 目标与返回值形式由一个显式选择的 PE 发布整个 parent，mask 为单 bit：1、2、4、8。Shared Writer 的 mask 为 1、2、4、8、12、14、15，多 PE 写入由 Writer 提供 B.ASSEMBLE 的范围和阶段。权重重载仅接受单 bit：1、2、4、8 |
| Shared Writer 源区间 | LB0/LB1/LB2 分别绑定 parent 有效列数、有效行数、物理列数；Part 的容量绑定 WriterSizeCode，cell_offset 定位 Shared 目标，Part 的有效行列不覆盖 parent 维度。Shared 组装按 parent 的物理元素容量分成四个源区间：多 PE 时，PE i 从自己的 GM 基址读取第 i 个四分之一区间与 parent 有效域的交集，并受 Writer payload 容量限制；单 PE 时源地址按整个 parent 有效矩形探测。源在候选片段内从零放置，再按目标 cell_offset 提交 |
| 权重模式 | OHWI 源为 `[Cout,Kh,Kw,Cin]`，OIHW 源为 `[Cout,Cin,Kh,Kw]`；输出为非 boxed、非 CUBE 的 RowMajor Shared `[N,K]`，K 的规范顺序为 `[kh,kw,c1,c0]`，c0 最快，补齐通道写 raw zero 且不读取 GM。cin/cout 为正通道数，kernel_h/kernel_w 为 1..255；`C1=ceil(cin/C0)`，完整 K 为 `kernel_h*kernel_w*C1*C0`。n_start/k_start 分别是 N/K 元素窗口起点；要求 n_start+有效N≤cout、k_start+有效K≤完整K，物理列数为非零二次幂。不提供 grouped/depthwise、batch>1 或 OHWI2KN/OIHW2KN |
| 权重 C0 对齐 | K 起点和有效 K 必须按 dtype 的 C0 对齐。C0 为 32 字节中的元素数，不以 128 B CELL 对齐代替 |
| 发布与故障 | Shared generation 必须完成发布才能被消费者使用。分片加载的每次 GM 起点由调用者传入，Writer 的 CELL 偏移只定位目标，不会自动推进 GM 指针。普通加载在首个 GM 故障处停止，先前完成的读取事件及部分目标数据可能保留，部分 Local 结果或 Shared generation 尚未构成完整就绪结果。Shared 首次 producer 建立 generation，后续阶段引用它；Shared mask 及物理范围须满足发布合同 |

“Shared Writer 源区间”一行的例子：FP32 parent 32×8、1024 B，四个 PE、Part 8×8/256 B，各 PE 使用同一个 32×8 GM 基址及 32 B 行距；源行区间分别为 [0,8)、[8,16)、[16,24)、[24,32)，目标偏移 0/2/4/6 CELL。若调用者再把每 PE 基址前移 8*i 行，实际源地址将被重复前移。

约束表“权重模式”和“权重 C0 对齐”两行中的 C0，是 32 字节所能容纳的该 dtype 的元素个数，按 dtype 取值如下。权重加载时，`k_start` 和有效 K 都必须是 C0 的整数倍；是否对齐按 C0 判断，不能用 128 B CELL 对齐代替。

| dtype | C0（元素） |
| --- | --- |
| FP32/TF32/HF32/S32/U32 | 8 |
| FP16/BF16/S16/U16 | 16 |
| HiF8/E4M3/E5M2/E8M0/S8/U8 | 32 |

其余 dtype 不属于该权重加载模式。例：FP16 的 C0=16；Cin=20、3×3 kernel 时 C1=2、完整 K=288。k_start=32、有效 K=64 合法，k_start=40 不合法（32 是 16 的整数倍，40 不是）。

## Bundle 对照

ISA 操作 `TLOAD`：`BSTART.TLOAD`，引擎 `TLSU`、Function `0`。

普通输出绑定完整目标；参数角色允许 Writer 时，`B.ASSEMBLE` 绑定 Parent 身份及容量、Part 的 WriterSizeCode、CELL 偏移及阶段。按操作选择实际计算维度；Shared 结果还须满足发布和同步条件。

| 重载（按声明顺序） | 参数及指令绑定 |
| --- | --- |
| 1 | B.DIM 取目标有效 R/C 及物理 Col；CUBE 省略 LB2，B.IOR 为 base/字节 stride；Pad 为 CUBE 默认 Zero；普通模式默认合同 |
| 2 | B.DIM 取目标有效 R/C 及物理 Col；CUBE 省略 LB2，B.IOR 为 base/字节 stride；Pad 为显式 Zero/Max/Min/Null，默认 Zero |
| 3 | B.DIM 取目标有效 R/C 及物理 Col；CUBE 省略 LB2，B.IOR 为 base/字节 stride；Shared mask 1/2/4/8 显式 |
| 4 | OHWI2NK/OIHW2NK 码 10/11；ShapeWord/StartWord 与 base 绑定三源 B.IOR，默认起点 0；mask 1/2/4/8 |
| 5 | PEMask 编码集合 0/1/2/4/8/12/14/15，PE0 在 bit3；完整发布须非零 singleton；Writer 必须非零并满足阶段/覆盖。128 B CELL 偏移，WriterSizeCode 按 Part、ParentSize 按 parent，Shared 大小 1..12。无默认 mask；B.IOT/B.IOS 按相关源/目标一致绑定。搁置：普通 Shared TLSU 跨调用点的 generation / ordinal 提交映射待核实 |
