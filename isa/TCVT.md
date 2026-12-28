---
---
# TCVT

按 RMode 将 src 的元素数值转换为目标 dtype；同类型浮点的显式舍入模式按舍入到整数值的专用规则执行。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TCVT](../figures/TCVT.svg)

## 数学语义

按 RMode 将 src 的元素数值转换为目标 dtype。元素数值按目标类型转换，不能作为 raw bitcast 使用。

| RMode | 作用 |
| --- | --- |
| LINX_RNONE=0 | float→integer 为 RTZ，其他需要舍入的转换为 RNE |
| LINX_RNE=1 | 最近偶数 |
| LINX_RTZ=2 | 向零 |
| LINX_RDN=3 | 向负无穷；UE8M0 scale 的 floor 路径 |
| LINX_RUP=4 | 向正无穷 |
| LINX_RNA=5 | 最近，平局远离零 |
| LINX_RTO=6 | 按转换的 round-to-odd 合同；同类型 FP16/BF16/FP32/FP64 禁止 |
| LINX_RHB=7 | 最近，平局向正无穷（half-up）；例如−1.5→−1、1.5→2 |

同类型 FP16/BF16/FP32/FP64 使用显式非零合法模式时，执行“舍入到整数值”，结果仍是同一浮点 dtype。比如 FP32 的 1.75 经过 RTZ 为 FP32 的 1.0，不会变为 S32；有限非整数置 NX，负数舍入到零保留负零。RNONE 不等于强制该路径。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <int RMode = LINX_RNONE, typename D, typename S>
void TCVT(D &&dst, S &&src);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `RMode` | 舍入模式编码 | `LINX_RNONE` |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `S` | `src` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |

D/S 分别决定目标/源 dtype；dst(out) 接收转换结果，src(in) 提供已定义数值，无普通参数默认值。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using F32 = Tile<Location::Vec, float, 32, 32, BankDistribution::Continuous>;
using F16 = Tile<Location::Vec, __half, 32, 32, BankDistribution::Continuous>;
void narrow(F16 &dst, F32 &src) { TCVT(dst, src); }
void truncate(F32 &dst, F32 &src) { TCVT<LINX_RTZ>(dst, src); }
```

src 全为 1.75 时 narrow 输出 1.75，truncate 输出 1.0；源已定义，输出独立。

`F32`、`F16` 是[Local Tile](../terms.md#常用术语)类型。

### UE8M0 指数 scale 的双向转换

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tcvt_e8m0 {
using F32 = VecTileM32<float, 32, 8, BankDistribution::Continuous>;
using UE8M0 = VecTileM32<__fp8_e8m0, 32, 8, BankDistribution::Continuous>;
void encode(UE8M0 &dst, F32 &src) {
  TCVT<LINX_RNE>(dst, src);
}
void decode(F32 &dst, UE8M0 &src) {
  TCVT<LINX_RNE>(dst, src);
}
}
```

两个载体的有效形状均为32×8，物理容量分别为1024B和256B。输入已定义，输出独立。`encode` 的源全为2.0时，目标各元素编码为 `0x80`；`decode` 输入各元素编码为 `0x80` 时输出2.0，两次转换均精确。`encode` 的源为零、负数或NaN时，目标为 `0xff` 并置NV；`decode` 的源为 `0xff` 时输出canonical quiet NaN，该转换不新增NV。状态为sticky，已有状态位继续保留。

### E6M2 与 RCPE6M2

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tcvt_e6m2 {
using F16 = VecTileM32<__half, 32, 8, BankDistribution::Continuous>;
using E6M2 = VecTileM32<__fp8_e6m2, 32, 8, BankDistribution::Continuous>;
using RcpE6M2 = VecTileM32<__fp8_rcpe6m2, 32, 8, BankDistribution::Continuous>;
void encode(E6M2 &dst, F16 &src) {
  TCVT<LINX_RNE>(dst, src);
}
void decode(F16 &dst, E6M2 &src) {
  TCVT<LINX_RNA>(dst, src);
}
void reciprocal_decode(F16 &dst, RcpE6M2 &src) {
  TCVT<LINX_RNE>(dst, src);
}
}
```

F16容量512B，两种scale载体容量均为256B，均为M32、有效32×8。E6M2编码 `0xc4` 表示2，RCPE6M2相同编码表示1/2。因此 `encode` 输入2.0得到 `0xc4`；`decode` 输入 `0xc4` 得到2.0；`reciprocal_decode` 输入 `0xc4` 得到0.5。这三个值均可精确表示，RCPE6M2按其精确倒数语义进行一次目标舍入。

| 函数与输入 | 结果 | 本次新增状态 |
| --- | --- | --- |
| `encode`，FP16 +0或−0 | `0x00`，表示2^-48 | UF、NX |
| `encode`，FP16 −1 | `0xff` | NV |
| `encode`，FP16 +∞，默认Sat=0 | `0xff` | OF、NX |
| `decode`，`0xff` | FP16 canonical quiet NaN | 无 |
| `reciprocal_decode`，`0xff` | FP16 canonical quiet NaN | 无 |

### 两种 packed 浮点格式

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tcvt_packed {
using F32 = VecTileM32<float, 32, 8, BankDistribution::Continuous>;
using E2M1 = VecTileM32<__fp4_e2m1x2, 32, 8, BankDistribution::Continuous>;
using E1M2 = VecTileM32<__fp4_e1m2x2, 32, 8, BankDistribution::Continuous>;
void encode_e2m1(E2M1 &dst, F32 &src) {
  TCVT<LINX_RNE>(dst, src);
}
void decode_e2m1(F32 &dst, E2M1 &src) {
  TCVT<LINX_RNE>(dst, src);
}
void encode_e1m2(E1M2 &dst, F32 &src) {
  TCVT<LINX_RNE>(dst, src);
}
void decode_e1m2(F32 &dst, E1M2 &src) {
  TCVT<LINX_RNE>(dst, src);
}
}
```

两个载体均为32×8逻辑元素。F32容量1024B，两种packed目标容量均为128B，每两个4位元素共享一个byte。输入全为1.0时，E2M1逐元素编码为 `0x2`，E1M2为 `0x4`；成对元素在载体中分别为 `0x22` 与 `0x44`。对应decode函数输出1.0，两次转换均精确。所有函数使用已初始化源和独立输出。

| 编码函数与FP32输入 | 4位元素编码与数值 | 本次新增状态 |
| --- | --- | --- |
| `encode_e2m1`，1.25，RNE | `0x2`，1.0 | NX |
| `encode_e1m2`，1.125，RNE | `0x4`，1.0 | NX |
| 任一编码函数，−0 | `0x8`，−0 | 无 |
| 任一编码函数，quiet NaN | `0x0`，+0 | 无 |
| 任一编码函数，signaling NaN | `0x0`，+0 | NV |

上表给出的编码以单个逻辑元素为单位，相邻元素按packed存储规则组合。特殊格式的类型配对与舍入规则见[数值参考](../numerics.md#tcvt-类型配对)。

### Packed 整数的扩展和截断

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tcvt_integer {
using S4 = VecTileM32<__int4x2, 32, 8, BankDistribution::Continuous>;
using S8 = VecTileM32<int8_t, 32, 8, BankDistribution::Continuous>;
void widen(S8 &dst, S4 &src) { TCVT(dst, src); }
void narrow(S4 &dst, S8 &src) { TCVT(dst, src); }
}
```

S4/S8的容量分别为128B/256B。`widen` 输入4位编码 `0xf` 时，按有符号−1扩展为S8的 `0xff`；`narrow` 输入S8的−9（`0xf7`）时，Sat=0保留低4位，得到 `0x7`，即+7。按整数转换路径，这两个操作不新增数值异常位。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

源目标 dtype 可以不同，分别推导 Part 物理容量；逻辑有效形状和转换类型配对必须合法。Reader 与 Writer 各自使用相应 Part 的容量及几何。

| 布局 | 必须相同 | 允许不同 |
| --- | --- | --- |
| 普通布局 | 容量推导的物理 Row、Col、有效 R/C | dtype 对应的容量和 packing |
| CUBE_M16/M32 | 同一 M 布局和逻辑有效 R/C，Local数值存储 | 各 dtype 的物理 Cols、CELL 数和容量 |

普通布局按物理列数区分容量规则：

- 二次幂列数沿用满容量推导物理行数。窄化到1字节类型时，最小128B分配可能扩大推导行数，应为两侧选择相同物理行列及各自容量。例如FP32→U8的1×32有效区，可共同使用4×32物理形状，容量分别512B/128B。
- RowMajor的非二次幂列数 profile 接受FP32、FP16、BF16、E2M1、E1M2，并继续检查类型配对。两侧保留相同物理Rows/Cols；容量只须容纳逐行存储。packed行的末尾半byte属于本行padding，每行分别向整byte取整。库为完整Tile选择容纳存储的最小合法二次幂容量，空余容量保留在逻辑矩形之外。32×17 FP16需要1088B存储、2048B容量；32×17 E2M1需要288B存储、512B容量。

完整Local载体和Reader/Writer的Part均按B.IOT及范围编码的128B..64KiB校验。Reader/Writer还需满足各自子视图与组装几何，非二次幂列数的完整Tile转换示例只验证完整目标分支。CUBE_N8 不属于该路径。

底层维度绑定：LB0/1分别为有效列/行；普通布局的LB2提供物理列数。CUBE_M16/M32省略LB2，由目标dtype与TSize推导物理几何。CUBE预检通过后，目标TSize不足产生Fault_TileAllocation，目标payload保持无效果。

- 源目标 dtype 按类型配对规则选择；UE8M0、E6M2、RCPE6M2、packed 格式各有额外转换规则。特殊格式的完整配对表与默认舍入见[数值参考](../numerics.md#tcvt-类型配对)。
- TCVT 的 source/destination Part 需要按各自 dtype 和物理形状独立推导容量及 SizeCode；推导结果可以相同，例如相同几何的 FP32→S32。Writer 不作为输入，Reader 不作为输出。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| `src` | 提供已定义的数值输入 |
| 同名源/目标 | 普通同类型目标与源 alias 时读取完整旧源快照 |
| `RMode` | 静态 Mode/类型/形状检查可拒绝部分错误 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

默认 Pad 为 Null、Sat=0、Canonicalize=0；类型/容量/编码预检后一起发布 payload、状态和描述符。运行时数据异常不保证统一 C++ exception；输出不得与尚需读取的源任意 alias。

本接口同时遵守[比较与类型转换公共规则](../compare-convert-rules.md#tcvt)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
