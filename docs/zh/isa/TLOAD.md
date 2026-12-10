# TLOAD

将 [GM](../README.md#公共概念) 数据加载到 Local 或 [Shared](../README.md#公共概念) Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TLOAD)）。

## 指令示意图

![TLOAD](../../figures/TLOAD.svg)

## 数学语义

普通 RowMajor、非 packed 元素的地址关系为：

```
dst[r,c] = load(src.base + r * row_stride_bytes + c * sizeof(element))
```

Local 的 R/C 来自目标计算视图；Shared 的 R/C 来自 parent 有效区域，物理列距也由 parent 提供。GM 必须覆盖实际访问的地址集合。CUBE 重载保持逻辑元素坐标，同时改变物理排列。加载不读取旧 `dst`，不修改 GM。

## C++ 接口

```cpp
using Matrix = VecTileM32<float, 32, 32>;
using GMInput = global_tensor<const float, RowMajor<32, 32>>;
Matrix dst;
const float *input;
GMInput src(input);
TLOAD(dst, src);
```

`dst` 是输出，`src` 是输入。普通 [Tile](../README.md#公共概念) 可以直接作为 `TLOAD` 的目标：[`Writable`](../README.md#公共概念) 接受普通目标 Tile。`src` 是 [GM 视图](../README.md#公共概念)：[`GlobalMemoryView`](https://linxisa.github.io/PTO-C/#CommonTypes--globalmemoryview) 是 GM 内存视图的模板约束，`global_tensor<Element, Layout>` 属于该协议。

实参类型、显式模板参数与参数列表共同决定重载选择。

| 调用形式 | 选择条件 | 默认行为 | 示例 |
| --- | --- | --- | --- |
| `TLOAD(dst, src)` | Local Writable 目标 | CUBE 目标使用 Zero padding | [`load_matrix`](#示例) |
| `TLOAD<Pad>(dst, src)` | Local CUBE Writable 目标 | Pad 显式指定 | [`load_tail`](#cube-padding-与尾片) |
| `TLOAD<shp, PEMask>(src)` | 返回完整 SharedTile | shp、PEMask 显式指定 | [`load_shared`](#shared-返回值指定目标与权重) |
| `TLOAD<WeightLayout, PEMask>(dst, src, params)` | 完整 Shared 权重目标 | PEMask 默认 1 | [`load_weights`](#shared-返回值指定目标与权重) |
| `TLOAD<PEMask>(dst, src)` | SharedWritable 目标 | PEMask 显式指定 | [`load_into_shared`](#shared-返回值指定目标与权重) |

| 参数 | 适用重载 | 实参 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- | --- | --- |
| `dst` | Local、Shared 目标、权重加载 | `dst` | 输出 | 目标，存储与布局按对应重载确定 | 必填 |
| `src` | 全部加载重载 | `src` 或 `source` | 输入 | 可读 GM 视图 | 必填 |
| `params` | 权重加载 | `params`（[`load_weights`](#shared-返回值指定目标与权重)） | 输入 | `WeightTLOADParams` 权重形状与 N/K 元素窗口参数 | 必填 |

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `Pad` | Local CUBE 尾部填充值：Zero、Max、Min、Null | 显式指定；仅 CUBE 重载 |
| `shp` | Shared 形状类型 | 返回值形式须显式指定；目标实参形式可推导 |
| `PEMask` | 编译期参与 PE 位掩码 | 普通 Shared 显式指定；权重重载为 1 |
| `WeightLayout` | 权重源布局 | 显式指定 |

| 重载 | 参数 | 协议或存储角色 | 普通 Tile | [Reader 片段](../README.md#公共概念) | [Writer 输出描述](../README.md#公共概念) |
| --- | --- | --- | --- | --- | --- |
| Local TLOAD | `dst` | `Writable` | Local | — | Local Writer |
| 显式 Pad 的 Local CUBE TLOAD | `dst` | `Writable` | Local CUBE | — | Local CUBE Writer |
| Shared 目标形式 | `dst` | `SharedWritable` | Shared | — | Shared Writer |
| 权重加载 | `dst` | `SharedTile<shp>` | 完整 Shared | — | — |

表中“—”表示该参数角色不适用。返回值形式 `TLOAD<shp, PEMask>(src)` 直接返回完整 SharedTile。

### PEMask 与 PE 的对应

[PEMask](../README.md#公共概念) 是四 PE 的语义位掩码，可编码值为 0、1、2、4、8、12、14、15。

| PE | 位 | `PEMask` 取值 |
| --- | --- | --- |
| PE0 | bit3 | 8 |
| PE1 | bit2 | 4 |
| PE2 | bit1 | 2 |
| PE3 | bit0 | 1 |

| 重载 | `PEMask` 的合法取值 |
| --- | --- |
| Shared 完整目标、返回值形式 | 显式单 bit：1、2、4、8 |
| Shared Writer | 显式 1、2、4、8、12、14、15，按组装阶段及覆盖规则使用 |
| Shared 权重 | 仅接受单 bit：1、2、4、8 |

## 示例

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

若 `input[r*32+c]` 为 `r*32+c`，`dst` 的逻辑元素 `[r,c]` 具有相同值；其物理存储已经变为 CUBE_M32。调用方须保证 GM 生命周期与访问同步；`TLOAD` 不等于对任意其他生产者完成同步。

`Matrix` 的类型别名 `VecTileM32` 对应 `CubeM32` 布局，见接口规范的[常用 CUBE 别名](https://linxisa.github.io/PTO-C/#CommonTypes--常用-cube-别名)。`GMInput` 的类型 `global_tensor<Element, RowMajor<Rows,Cols>>` 用 GM 指针建立外部矩阵视图，不分配内存。

## 类型、布局与容量

| 传输形式 | 元素类型 | 要求 |
| --- | --- | --- |
| 非 CUBE 重载 | FP64/32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E8M0；E2M1X2、E1M2X2、HiF4X2、S4X2、U4X2；S/U 8、16、32、64（实现待验证） | 同类型传输；普通 RowMajor 传输按普通 TLSU 类型域检查。源 GM 必须可读，元素类型与加载目标匹配 |
| Local CUBE 目标（`CubeM16`→ND2M16，`CubeM32`→ND2M32，`CubeN8`→ND2N8） | CUBE↔GM 布局转换采用 `BundleCubeTransportDataTypeSupported` 的类型域：HiF4X2 排除；M32 的 FP64/S64/U64 使用双 CELL；N8 的 U64 只用于 ND2N8 加载参数载体 | CUBE 路径显式要求源目标 dtype 相同。Local 边界：M16 排除 b64；N8 的 U64 仅用于允许的参数载体加载，后续消费者仍检查自身类型域。CUBE CELL 存储必须装入目标容量 |
| 卷积权重加载到 Shared | FP32/TF32/HF32/S32/U32；FP16/BF16/S16/U16；HiF8/E4M3/E5M2/E8M0/S8/U8（实现待验证） | 其余 dtype 不属于该权重加载模式 |

- 普通 `TLOAD` 没有目标转换 dtype 参数，不用于数值 cast。
- packed 类型的地址关系按其存储格式计算，不能直接套用上面的 `sizeof(element)` 公式。
- 容量：Local 活动容量 128 B～64 KiB，Shared 为 128 B～256 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `src` | 可读 GM 视图。源 GM 必须可读，元素类型与加载目标匹配 |
| GM 地址 | 覆盖实际访问的地址集合。实际映射的访问权限、地址有效性及对齐由调用者保证，违反架构访问规则可能触发 fault。不能仅凭满足类型协议省略地址、范围和权限要求 |
| `global_tensor` 的 stride | 按元素表达，wrapper 的 `GetStrideBytes(3)` 换算为汇编所需字节跨度。传入 pitched 子矩阵时不能提前再乘一次元素字节数。行距不得小于 cols，视图跨度须有底层存储覆盖 |
| 目标有效区域 | 正行列数且不超过物理形状，GM 对应地址可访问 |
| `Pad` | 仅对 CUBE 转换重载有效 |
| Shared 结果 | generation 必须完成发布才能被消费者使用 |
| GM 故障 | 普通加载在首个 GM 故障处停止；先前完成的读取事件及部分目标数据可能保留，部分 Local 结果或 Shared generation 尚未构成完整就绪结果 |

## 特殊用法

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

### 卷积权重加载

卷积权重 → Shared NK：`TLOAD<OHWI2NK/ OIHW2NK>(dst, src, params)`。

```cpp
struct WeightTLOADParams {
  uint64_t shape_word = 0;
  uint64_t start_word = 0;
};
constexpr WeightTLOADParams make_weight_tload_params(
    uint16_t cin, uint16_t cout, uint8_t kernel_h, uint8_t kernel_w,
    uint32_t n_start = 0, uint32_t k_start = 0);
```

`cin`/`cout` 为输入/输出通道数；`kernel_h`/`kernel_w` 为核高/宽，均为必填。`n_start`/`k_start` 为 N/K 元素起点，默认均为 0。返回 `WeightTLOADParams`，不执行加载。构造器按下表打包，无内存或加载副作用。窄类型实参在 C++ 转换后打包，调用者须在转换前保证数值可表示。

| 字 | 位段 | 字段 |
| --- | --- | --- |
| shape_word | 15:0 / 31:16 | cin / cout |
| shape_word | 39:32 / 47:40 | kernel_h / kernel_w |
| shape_word | 63:48 | 保留，构造器写 0 |
| start_word | 31:0 / 63:32 | n_start / k_start |

例如 `make_weight_tload_params(20, 64, 3, 3, 2, 32)` 得 `shape_word=0x0000030300400014`、`start_word=0x0000002000000002`。正通道/核维度、窗口和 C0 对齐在加载时按本页要求检查。源基址、shape_word、start_word 依次绑定同一条三源 B.IOR，目标 selector 为 0。

| 权重源布局 | GM 中的排列顺序 |
| --- | --- |
| OHWI | `[Cout,Kh,Kw,Cin]` |
| OIHW | `[Cout,Cin,Kh,Kw]` |

cin/cout 为正通道数，kernel_h/kernel_w 为 1..255。输出为非 boxed、非 CUBE 的 RowMajor Shared `[N,K]`；K 规范顺序是 `[kh,kw,c1,c0]`，c0 最快，补齐通道写 raw zero 且不读取 GM。K 起点和有效 K 必须按 dtype 的 C0 对齐。

C0 为 32 字节中的元素数，不以 128 B CELL 对齐代替。

| dtype | C0（元素） |
| --- | --- |
| FP32/TF32/HF32/S32/U32 | 8 |
| FP16/BF16/S16/U16 | 16 |
| HiF8/E4M3/E5M2/E8M0/S8/U8 | 32 |

`C1=ceil(cin/C0)`，完整 K 为 `kernel_h*kernel_w*C1*C0`；要求 n_start+有效N≤cout、k_start+有效K≤完整K，物理列数为非零二次幂。例：FP16、Cin=20、3×3 kernel 得 C0=16、C1=2、K=288；k_start=32、有效K=64 合法，k_start=40 不合法。当前扩展不提供 grouped/depthwise、batch>1 或 OHWI2KN/OIHW2KN。

### CUBE padding 与尾片

普通 `TLOAD(dst, src)` 的 CUBE 目标使用 Zero padding。CUBE 目标也可用 `TLOAD<Pad>(dst, src)` 显式选择 Zero、Max、Min 或 Null；Pad 形式只接受 Local CUBE 目标。Max/Min 使用 dtype 对应的填充值，Null 尾部保持未定义。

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

`TmaPadValue` 的枚举为 Zero=0、Max=1、Min=2、Null=3。input 指向 100 个连续可读 FP32 值，结果有效 20×5 逐元素相等；物理 M32 32×8 为 1024 B，其余位置为未定义 Null padding。Pad=Zero 时尾部写原始零，Max/Min 分别使用 dtype 对应的极值 padding。

CUBE 有效区按目标坐标加载、尾部按 Pad。普通加载的有效区外数据不作为已定义结果使用。普通模式的 padding 不作为有效输入。

以上示例及边界按规范推导，尚未编译或运行硬件。

## 分片

返回 SharedTile 的重载直接返回完整 Tile，没有 Writer 参数。每次分片的 GM 起点由调用者给出，`cell_offset` 只定位目标。完整接口见接口规范中的 [TileReader](https://linxisa.github.io/PTO-C/#Reader) 和 [TileWriter](https://linxisa.github.io/PTO-C/#Writer)。

- Local `TLOAD` 等按目标选择区域的操作使用输出描述的 Part 有效维度。例如 `Part = VecTileM16<float,16,2>`，`first<Part>(0,4,2)` 保存有效形状 4×2。换成按目标选区的 Local `TLOAD` 时，输出描述提供 4×2 的目标区域。
- 完整 Shared 目标与返回值形式由一个显式选择的 PE 发布整个 parent；多 PE 写入由 Shared Writer 提供 B.ASSEMBLE 范围和阶段。默认调用不会隐式重叠写同一个 parent。Shared 首次 producer 建立 generation，后续阶段引用它。
- Shared `TLOAD` 按 parent 有效形状和列距绑定维度，Part 提供输出范围容量；Shared `TLOAD` 的 LB0/LB1/LB2 分别绑定 parent 有效列数、有效行数、物理列数。Part 的容量绑定 WriterSizeCode，`cell_offset` 定位 Shared 目标；Part 的有效行列不覆盖上述 parent 维度。
- Shared 组装按 parent 的物理元素容量分成四个源区间。多 PE 时，PE i 从其自己的 GM 基址读取第 i 个四分之一区间与 parent 有效域的交集，并受 writer payload 容量限制；单 PE 时源地址按整个 parent 有效矩形探测。源在候选片段内从零放置，再按目标 `cell_offset` 提交。
- 例：FP32 parent 32×8、1024 B，四 PE、Part 8×8/256 B，各 PE 使用同一个 32×8 GM 基址及 32 B 行距；源行区间分别为 [0,8)、[8,16)、[16,24)、[24,32)，目标偏移 0/2/4/6 CELL。若调用者再把每 PE 基址前移 8*i 行，实际源地址将被重复前移。
- 普通 Shared TLSU 的跨调用点 first/middle/last 映射仍在接口设计核对范围中。
