# TLOAD

将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。

> 本页的接口和示例取自待实现的规范，不是已发布 SDK 的接口。照本页示例编译失败时，先看[项目总览](../../../README.md)开头的规范状态说明。标有“说明”的内容是本站按[接口规范](https://linxisa.github.io/PTO-C/#TLOAD)的规则推导的，不是规范原文。

## 最小例子

> 说明：接口规范的基础示例以 CUBE Tile 为目标。本节把其中的 Tile 类型换成普通 RowMajor Tile，先展示不带布局转换的加载；原示例见[加载到 Local CUBE](#加载到-local-cube)。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Matrix = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
using GMInput = global_tensor<const float, RowMajor<32, 32>>;

void load_matrix(Matrix &dst, const float *input) {
  GMInput src(input);
  TLOAD(dst, src);
}
```

| 项目 | 内容 |
| --- | --- |
| 输入 | GM 中可读的 32×32 FP32 区域，起始地址为 `input` |
| 输出 | Local Tile `dst`，共 1024 个元素 |
| 数据怎么变 | GM 中第 `r` 行第 `c` 列的元素装入 `dst` 的逻辑位置 `[r,c]`；GM 只读不写 |
| 结果 | `input[r*32+c]` 的值为 `r*32+c` 时，`dst` 的逻辑元素 `[r,c]` 具有相同的值 |

例子里的几个术语：

- Local Tile：存放在当前 PE（处理单元）的 Local 存储中的 Tile。
- CUBE Tile：按 CUBE 布局（`CubeM16`、`CubeM32`、`CubeN8`）存放的 Tile。CUBE 执行矩阵乘，矩阵乘的输入和累加结果使用 CUBE 布局。GM 中的矩阵按行列排列，CUBE Tile 按 128 B 的 CELL 排列；`TLOAD` 的目标类型是 CUBE 布局时，在加载的同时完成这两种排列之间的转换，即标题中的 ND→CELL 布局转换。
- `global_tensor`：用 GM 指针建立的外部矩阵视图，描述 GM 区域的基址、形状和行距，不分配内存。可读输入的元素类型带 `const`，例如 `global_tensor<const float, ...>`。

其他公共概念（Tile、GM、PE、CELL、`Readable` / `Writable` 等）在[文档导航](../README.md#公共概念)中定义。

`TLOAD(dst, src)` 的 `dst` 位置要求 `Writable` 协议。普通目标 Tile 满足 `Writable`，所以 `dst` 可以直接传入。`src` 不是 Tile，而是 GM 视图，遵守接口规范的 [GlobalMemoryView](https://linxisa.github.io/PTO-C/#CommonTypes--globalmemoryview) 协议。GM 视图不接受 Reader 片段或 Writer 输出描述。

## 数学语义

![TLOAD](../../figures/TLOAD.svg)

对普通 RowMajor 布局、非 packed 的元素类型，`dst` 第 `r` 行第 `c` 列的元素从 GM 的下面这个地址读取：

```
dst[r,c] = load(src.base + r * row_stride_bytes + c * sizeof(element))
```

- `src.base` 是 GM 视图的起始地址，`row_stride_bytes` 是相邻两行起点之间的字节距离，`sizeof(element)` 是单个元素的字节数。
- GM 必须覆盖按上式实际访问到的全部地址。
- 目标是 Local Tile 时，要加载的行数 `R` 和列数 `C` 由目标 Tile 的计算视图决定。
- 目标是 Shared Tile 时，`R` 和 `C` 由 parent 的有效区域决定，物理列距同样由 parent 提供。
- 目标是 Local CUBE 时，元素的逻辑坐标 `[r,c]` 不变，只是元素在 Tile 内的物理排列方式改变。
- 加载不读取 `dst` 中原有的值，对 GM 只读不写。

## 参数与默认值

### 调用形式与重载选择

实参类型、显式模板参数与参数列表共同决定重载选择。

| 调用形式 | 选择条件 | 默认行为 |
| --- | --- | --- |
| `TLOAD(dst, src)` | Local Writable 目标 | CUBE 目标使用 Zero padding |
| `TLOAD<Pad>(dst, src)` | Local CUBE Writable 目标 | Pad 显式指定 |
| `TLOAD<shp, PEMask>(src)` | 返回完整 SharedTile | shp、PEMask 显式指定 |
| `TLOAD<WeightLayout, PEMask>(dst, src, params)` | 完整 Shared 权重目标 | PEMask 默认 1 |
| `TLOAD<PEMask>(dst, src)` | SharedWritable 目标 | PEMask 显式指定 |

| 参数 | 适用重载 | 方向 | 含义 | 默认值 |
| --- | --- | --- | --- | --- |
| `dst` | Local、Shared 目标、权重加载 | 输出 | 目标，存储与布局按对应重载确定 | 必填 |
| `src` | 全部加载重载 | 输入 | 可读 GM 视图 | 必填 |
| `params` | 权重加载 | 输入 | `WeightTLOADParams`，权重形状与 N/K 元素窗口参数 | 必填 |

### 填充值 Pad

`Pad` 是 Local CUBE 目标尾部的填充值，取 Zero、Max、Min 或 Null，仅对 CUBE 转换重载有效。

- 不写 `Pad` 时，`TLOAD(dst, src)` 的 CUBE 目标使用 Zero padding。
- `TLOAD<Pad>(dst, src)` 显式选择填充值，只接受 Local CUBE 目标。
- 各取值写入的内容见[padding](#padding-与加载完成后的可用性)。

### PEMask 与 PE 的对应

`PEMask` 是编译期参数，用位掩码选择参与加载的 PE。接口规范的对应关系如下：

| PE | 位 | `PEMask` 取值 |
| --- | --- | --- |
| PE0 | bit3 | 8 |
| PE1 | bit2 | 4 |
| PE2 | bit1 | 2 |
| PE3 | bit0 | 1 |

各重载的合法取值和默认值：

| 重载 | `PEMask` 的合法取值 | 默认值 |
| --- | --- | --- |
| `TLOAD<shp, PEMask>(src)`；以及 `dst` 为完整 Shared Tile 的 `TLOAD<PEMask>(dst, src)` | 单 bit：1、2、4、8 | 无，显式指定 |
| `dst` 为 Shared Writer 输出描述的 `TLOAD<PEMask>(dst, src)` | 1、2、4、8、12、14、15，按组装阶段及覆盖规则使用 | 无，显式指定 |
| 权重加载 `TLOAD<WeightLayout, PEMask>(dst, src, params)` | 单 bit：1、2、4、8 | 1 |

权重重载的默认值 1 对应 PE3。

`TSTORE` 的多 PE 行为与 `TLOAD` 不同。`TSTORE` 的 Shared 重载默认 `PEMask` 是 15，每个参与 PE 用自己的 GM 基址写出所选源视图，mask 不自动切分源。`TLOAD` 的完整 Shared 目标由一个 PE 发布，多个 PE 各写一个片段时走 Writer 分片。两者不要套用同一个默认值，`TSTORE` 的规则见 [TSTORE](TSTORE.md)。

### 行距的单位

`global_tensor` 构造器的行距按元素表达，库把它换算成接口实现所需的字节跨度。传入带行距的子矩阵时，不能提前再乘一次元素字节数。

> 说明：下面的例子取自接口规范的[GM 视图构造与子区域](https://linxisa.github.io/PTO-C/#CommonTypes--gm-视图构造与子区域)，表中的数字由例中的值算出。
>
> ```cpp
> using In = global_tensor<const float, RowMajor<DYNAMIC, DYNAMIC>>;
> using Out = global_tensor<float, RowMajor<DYNAMIC, DYNAMIC>>;
> In input(in_ptr, 64, 128, 160);   // in_ptr: const float*
> Out output(out_ptr, 32, 32, 32);  // out_ptr: float*
> auto window = input.subview(16, 32, 32, 32); // 保留 160 元素行距
> // TLOAD(tile, window); TSTORE(output, tile);
> ```
>
> `DYNAMIC` 表示该维度的数值在运行时给出。构造器的三个运行时实参依次是行数、列数、行距，单位都是元素。
>
> | 量 | 元素数 | 字节数 |
> | --- | --- | --- |
> | `input` 的形状 | 64 行 × 128 列 | 64 行 × 512 B |
> | `input` 的行距 | 160 | 640 |
> | `window` 的形状 | 32 行 × 32 列 | 32 行 × 128 B |
> | `window` 的起点 | `in_ptr + 16 × 160 + 32`，即 `in_ptr + 2592` | `in_ptr` 之后 10368 B |
>
> `TLOAD(tile, window)` 读取 `window` 的 32 行，每行 32 个元素。相邻两行的起点相距 160 个元素，也就是 640 字节。构造器里写的是 160；写成 640 会把行距放大四倍。

## 类型、布局与容量

### 可加载的元素类型

下表按目标形式分别列出可加载的元素类型。“设计允许”指接口规范允许这种组合；“当前实现可用”指某个 SDK 已经实现并能运行。接口规范不标注实现版本，因此“当前实现可用”一栏没有可查证的依据，全部标为待验证。

| 目标形式 | 可加载的元素类型 | 布局限制 | 设计允许 | 当前实现可用 |
| --- | --- | --- | --- | --- |
| 普通 RowMajor 目标（Local 或 Shared） | FP64、FP32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E8M0；E2M1X2、E1M2X2、HiF4X2、S4X2、U4X2；S/U 8、16、32、64 | GM 视图与目标的元素类型相同 | 允许 | 待验证 |
| Local CUBE 目标（`CubeM16`、`CubeM32`、`CubeN8`） | 同上，但 HiF4X2 除外 | `CubeM16` 不能用于 FP64、S64、U64；`CubeM32` 的这三种类型每个逻辑列占两个 CELL；`CubeN8` 的 U64 只用于 ND2N8 加载参数载体 | 允许 | 待验证 |
| 卷积权重加载到 Shared | FP32、TF32、HF32、S32、U32；FP16、BF16、S16、U16；HiF8、E4M3、E5M2、E8M0、S8、U8 | 其余元素类型不属于该加载模式 | 允许 | 待验证 |

- `TLOAD` 是同类型传输，没有目标转换 dtype 参数，不用于数值类型转换。CUBE 路径显式要求源与目标的 dtype 相同。
- packed 类型（例如 E2M1X2、S4X2）的地址关系按其存储格式计算，不能直接套用上面的 `sizeof(element)` 公式。
- 能加载不等于能计算。E2M1X2、E1M2X2、HiF4X2 可以由 `TLOAD` 加载进 RowMajor Tile，但不能直接用 `TADD` 相加，见 [TADD 的元素类型](TADD.md#元素类型)。

### 容量

- Local 的单个对象分配容量为 128 B～64 KiB，Shared 为 128 B～256 KiB。
- CUBE 的 CELL 存储必须装入目标容量。

## 约束

逐条检查下面的条件，每条只约束一件事。

| 编号 | 检查条件 | 检查时机 |
| --- | --- | --- |
| 1 | `src` 指向的 GM 可读，元素类型与加载目标相同 | 类型在编译期，内存在运行时 |
| 2 | GM 覆盖按地址关系实际访问到的全部地址 | 运行时 |
| 3 | 目标有效区域的行数、列数为正，并且不超过目标的物理形状 | 取决于目标是否为运行时维度 |
| 4 | 目标的分配容量装得下要加载的数据 | 取决于目标是否为运行时维度 |
| 5 | `global_tensor` 的行距不小于列数，并且有底层存储覆盖 | 取决于实参是否为编译期常量 |
| 6 | `Pad` 只用于 Local CUBE 目标 | 编译期 |
| 7 | `PEMask` 的取值在[参数与默认值](#pemask-与-pe-的对应)列出的合法集合内 | 编译期 |

条件不满足时的处理：

- 类型、布局、`Pad` 的适用目标和 `PEMask` 的取值是编译期条件，由编译器诊断。
- GM 地址的有效性、对齐和访问权限由调用者保证。普通加载在首个 GM 故障处停止；先前完成的读取事件及部分目标数据可能保留，部分 Local 结果或 Shared generation 尚未构成完整就绪结果。

## 特殊用法

### 加载到 Local CUBE

下面的例子把 GM 中按行列排列的 32×32 FP32 矩阵加载到 `CubeM32` 布局的 Tile。目标的类型 `VecTileM32<float, 32, 32>` 是 CUBE 布局，`TLOAD(dst, src)` 自动选择布局转换。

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

若 `input[r*32+c]` 为 `r*32+c`，`dst` 的逻辑元素 `[r,c]` 具有相同值；其物理存储已经变为 CUBE_M32。也就是说，逻辑坐标不变，元素在 Tile 内的物理排列变成 CELL 排列。

调用方须保证 GM 生命周期与访问同步；`TLOAD` 不等于对任意其他生产者完成同步。

### padding 与加载完成后的可用性

**padding 写入的内容。** CUBE 目标的有效区按目标坐标加载，尾部按 `Pad` 填充：

| `Pad` | 有效区之外写入的内容 |
| --- | --- |
| Zero（`TLOAD(dst, src)` 的默认值） | 零 |
| Max、Min | dtype 对应的填充值 |
| Null | 尾部保持未定义 |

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

`input` 指向 100 个连续可读 FP32 值，结果有效 20×5 逐元素相等；物理 M32 32×8 为 1024 B，其余位置为未定义的 Null padding。Pad=Zero 时尾部写原始零，Max/Min 分别使用 dtype 对应的极值 padding。

无论选哪种 `Pad`，普通加载的有效区之外的数据都不作为已定义结果使用，普通模式的 padding 不作为有效输入。

**加载完成后能不能用。** 加载返回不等于数据已经可以被后续操作使用，要分别确认下面三件事。

| 关注点 | 规则 |
| --- | --- |
| GM 数据是否就绪 | 调用方须保证 GM 生命周期与访问同步；`TLOAD` 不等于对任意其他生产者完成同步 |
| Shared 结果能否被读取 | Shared generation 必须完成发布才能被消费者使用 |
| 加载中途出错 | 普通加载在首个 GM 故障处停止，先前完成的读取事件及部分目标数据可能保留，此时部分 Local 结果或 Shared generation 尚未构成完整就绪结果 |

### Shared Tile：由一个 PE 发布完整目标

`TLOAD` 有两种不经过 Writer 的 Shared 加载形式，都由一个显式选中的 PE 发布整个 Shared Tile。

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

这些函数按内联设备代码使用。每个 input/weights 指向 256 B 连续可读 FP16 数据，元素初始化为其线性下标。仅 PE0 执行整块 Shared 发布，结果逻辑值为 r*16+c。单 bit mask 为 1/2/4/8 时分别选择对应 PE 完成整块发布；多 PE 的组装另按 Writer 分支调用。

| 函数 | 调用形式 | 结果 |
| --- | --- | --- |
| `load_shared` | `TLOAD<Shape, 8>(source)`，返回值形式 | 直接返回完整的 SharedTile，没有 Writer 参数 |
| `load_into_shared` | `TLOAD<8>(dst, source)`，写入调用者给出的 Shared 目标 | 由选中的 PE 发布整个目标 |

`load_weights` 是权重加载，见下一节。

### 卷积权重加载与重排

`TLOAD` 可以把卷积权重从 GM 的原始排列直接加载成矩阵乘需要的 `[N,K]` 排列，省去在 GM 中预先重排的步骤。

```cpp
struct WeightTLOADParams {
  uint64_t shape_word = 0;
  uint64_t start_word = 0;
};
constexpr WeightTLOADParams make_weight_tload_params(
    uint16_t cin, uint16_t cout, uint8_t kernel_h, uint8_t kernel_w,
    uint32_t n_start = 0, uint32_t k_start = 0);
```

`cin`/`cout` 为输入/输出通道数；`kernel_h`/`kernel_w` 为核高/宽，均为必填。`n_start`/`k_start` 为 N/K 元素窗口起点，默认均为 0。构造器只打包参数，返回 `WeightTLOADParams`，不执行加载，无内存或加载副作用。窄类型实参在 C++ 转换后打包，调用者须在转换前保证数值可表示。

| 字 | 位段 | 字段 |
| --- | --- | --- |
| shape_word | 15:0 / 31:16 | cin / cout |
| shape_word | 39:32 / 47:40 | kernel_h / kernel_w |
| shape_word | 63:48 | 保留，构造器写 0 |
| start_word | 31:0 / 63:32 | n_start / k_start |

例如 `make_weight_tload_params(20, 64, 3, 3, 2, 32)` 得 `shape_word=0x0000030300400014`、`start_word=0x0000002000000002`。

| 权重源布局（`WeightLayout`） | GM 中的排列顺序 |
| --- | --- |
| OHWI | `[Cout,Kh,Kw,Cin]` |
| OIHW | `[Cout,Cin,Kh,Kw]` |

两种布局的输出相同：非 boxed、非 CUBE 的 RowMajor Shared `[N,K]`。K 的规范顺序是 `[kh,kw,c1,c0]`，c0 最快。通道数不足一个 C0 组时补齐通道，补齐的通道写 raw zero，并且不读取 GM。

逐条检查的条件：

| 编号 | 条件 | 单位或合法值 |
| --- | --- | --- |
| 1 | `cin`、`cout` 为正的通道数 | 元素 |
| 2 | `kernel_h`、`kernel_w` 的取值范围 | 1..255 |
| 3 | `n_start` 加有效 N 不超过 `cout` | 元素 |
| 4 | `k_start` 加有效 K 不超过完整 K | 元素 |
| 5 | `k_start` 和有效 K 都按 C0 对齐 | C0 的整数倍 |
| 6 | 物理列数为非零二次幂 | 元素 |

完整 K 的计算方法：`C1=ceil(cin/C0)`，完整 K 为 `kernel_h*kernel_w*C1*C0`。

C0 是 32 字节中所能容纳的该 dtype 的元素数。是否对齐按 C0 判断，不能用 128 B CELL 对齐代替。

| dtype | C0（元素） |
| --- | --- |
| FP32/TF32/HF32/S32/U32 | 8 |
| FP16/BF16/S16/U16 | 16 |
| HiF8/E4M3/E5M2/E8M0/S8/U8 | 32 |

> 说明：按上面的规则计算 FP16 权重的例子。Cin=20、3×3 kernel 时，C0=16、C1=2、完整 K=288。`k_start=32`、有效 K=64 合法：32 和 64 都是 16 的整数倍，并且 32+64 不超过 288。`k_start=40` 不合法：40 不是 16 的整数倍。Cin=20 不是 C0 的整数倍，最后一个 C0 组里有 4 个真实通道和 12 个补齐通道。

接口规范的 `load_weights` 例子：`make_weight_tload_params(16, 8, 1, 1)` 的 C0=16、C1=1、K=16、N=8，OHWI 地址与输出 NK 一致。

这种加载方式不提供 grouped/depthwise、batch>1 或 OHWI2KN/OIHW2KN。

## 完整声明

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

| 重载 | `dst` 的协议 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| Local TLOAD | Writable | Local | 不适用 | Local Writer |
| 显式 Pad 的 Local CUBE TLOAD | Writable | Local CUBE | 不适用 | Local CUBE Writer |
| Shared 目标形式 | SharedWritable | Shared | 不适用 | Shared Writer |
| 权重加载 | `SharedTile<shp>` | 完整 Shared | 不适用 | 不适用 |

## 分片

`TLOAD` 的目标可以是 Writer 的输出描述，用来把多次加载的结果组装进同一个 Tile。每次分片加载的 GM 起点由调用者传入，Writer 的 CELL 偏移只定位目标，不会自动推进 GM 指针。Reader 和 Writer 的合同见接口规范的 [TileReader](https://linxisa.github.io/PTO-C/#Reader) 和 [TileWriter](https://linxisa.github.io/PTO-C/#Writer)。

### Local 目标的分片

Local `TLOAD` 按目标选择加载区域：加载的行列数取自输出描述中 Part 的有效维度。接口规范的例子是 `Part = VecTileM16<float,16,2>`、`first<Part>(0,4,2)` 保存有效形状 4×2，把它作为 Local `TLOAD` 的目标时，输出描述提供 4×2 的目标区域。原文见接口规范的[维度与范围绑定](https://linxisa.github.io/PTO-C/#Writer--维度与范围绑定)。

### Shared 目标的分片

多个 PE 各写 Shared Tile 的一个片段时，每个 PE 使用 Shared Writer 的输出描述作为 `dst`。这里要区分两个对象：

- Parent：被组装的完整 Shared Tile。它的有效形状决定加载的行列数，它的物理列距决定 GM 的读取行距。
- Part：本次写入的片段。它的容量决定一次写入的字节数，它的 CELL 偏移决定这个片段落在 Parent 的什么位置。Part 的有效行列不覆盖 Parent 的维度。

Shared 组装按 Parent 的物理元素容量分成四个源区间。多 PE 时，PE i 从自己的 GM 基址读取第 i 个四分之一区间与 Parent 有效区域的交集，并受 Writer 载荷容量的限制。单 PE 时，源地址按整个 Parent 的有效矩形探测。

> 说明：接口规范给出的例子如下，字节范围由例中的值算出。Parent 是 FP32 的 32×8、1024 B，四个 PE 参与，Part 是 8×8、256 B，四个 PE 使用同一个 32×8 的 GM 基址，行距 32 B。
>
> | PE | GM 基址 | 读取的源行区间 | 读取的字节范围 | 目标 CELL 偏移 |
> | --- | --- | --- | --- | --- |
> | PE0 | 同一个基址 | [0,8) | 0～255 | 0 |
> | PE1 | 同一个基址 | [8,16) | 256～511 | 2 |
> | PE2 | 同一个基址 | [16,24) | 512～767 | 4 |
> | PE3 | 同一个基址 | [24,32) | 768～1023 | 6 |
>
> 库已经按 PE 选好了各自的四分之一区间。调用者如果再把每个 PE 的基址前移 8×i 行，实际源地址会被重复前移。

### 待核实的范围

接口规范首页写明：`TLOAD` 和 `TMOV` 的普通 Shared TLSU 跨调用点提交映射仍待核实。待核实的只限于这一项，即 Shared Writer 的 first、middle、last 阶段分布在不同调用点时的提交方式。接口规范没有把由单个 PE 发布完整 Shared Tile 的两种形式列为待核实。

以上示例取自接口规范。接口规范声明：示例未经过真实库编译、ASL 执行或硬件验证。
