# TADD

将两个 Local Tile 的对应有效元素相加，写入目标 Tile。

> 本页的接口和示例取自待实现的规范，不是已发布 SDK 的接口。照本页示例编译失败时，先看[项目总览](../../../README.md)开头的规范状态说明。标有“说明”的内容是本站按[接口规范](https://linxisa.github.io/PTO-C/#TADD)的规则推导的，不是规范原文。

## 最小例子

下面的设备函数将 GM（全局内存）中两个 32×32 的 FP32 矩阵逐元素相加，并把结果写回 GM。调用者提供两个已初始化的输入区域和一个独立的可写区域，每个区域容纳 1024 个 float。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using AddTile = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
using AddGM = global_tensor<float, RowMajor<32, 32>>;
using AddGMInput = global_tensor<const float, RowMajor<32, 32>>;

void add32(float *out, const float *left, const float *right) {
  AddGMInput gx(left), gy(right);
  AddGM gz(out);
  AddTile x, y, z;
  TLOAD(x, gx);
  TLOAD(y, gy);
  TADD(z, x, y);
  TSTORE(gz, z);
}
```

| 项目 | 内容 |
| --- | --- |
| 输入 | GM 中两个 32×32 的 FP32 矩阵 `left`、`right` |
| 输出 | GM 中的可写区域 `out`，共 1024 个 float |
| 数据怎么变 | `TLOAD` 把 `left`、`right` 分别装入 Local Tile `x`、`y`；`TADD(z, x, y)` 把 `x`、`y` 中相同位置的元素相加，写入 Local Tile `z`；`TSTORE` 把 `z` 写回 `out` |
| 结果 | `left` 全为 1、`right` 全为 2 时，`out` 的 1024 个元素全为 3 |

`gx`、`gy` 和 `gz` 描述 GM 区域的位置、形状和布局。声明 `x`、`y` 和 `z` 则给出了当前 PE（处理单元）的 Local Tile 类型。四个 PE 可以各自执行这个函数，每个 PE 使用自己的 `x`、`y` 和 `z`。Tile、GM、PE、Local 等公共概念在[文档导航](../README.md#公共概念)中定义。

`TADD(z, x, y)` 的三个实参都是普通 Tile，可以直接传入。`dst` 位置的参数协议是 `Writable`，`src0`、`src1` 位置的参数协议是 `Readable`。这两个协议是操作数协议：`Readable` 接受已定义的普通 Tile，`Writable` 接受普通目标 Tile，已定义的普通 Tile 既是 `Readable` 输入也是 `Writable` 输出。因此本例不需要构造 Reader 或 Writer；Reader 对象和 Writer 对象本身也不直接作为计算参数。完整规则见接口规范的[操作数协议](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数)，分片的写法见本页[分片](#分片)。

## 数学语义

![TADD](../../figures/TADD.svg)

对 `0 ≤ r < R`、`0 ≤ c < C`，`dst` 的每个有效元素由两个输入在相同位置的元素相加得到：

```
dst[r,c] = src0[r,c] + src1[r,c]
```

`R`、`C` 是本次计算的有效行数和列数，默认取 `src0` 的有效维度。可选的有效维度参数不改变元素类型或物理形状。计算不读取旧 `dst`，不广播，也不进行隐式类型提升。输出有效区域外的值不可依赖。函数返回 `void`，结果位于 `dst`。

## 参数与默认值

| 参数 | 方向 | 含义 | 单位 | 默认值 |
| --- | --- | --- | --- | --- |
| `dst` | 输出 | 目标，结果存储与布局按本页约束 | 无 | 必填 |
| `src0` | 输入 | 第一数值输入 | 无 | 必填 |
| `src1` | 输入 | 第二数值输入 | 无 | 必填 |
| `UserValidCol` | 输入 | 本次计算列数 | 元素 | 0 |
| `UserValidRow` | 输入 | 本次计算行数 | 元素 | 0 |
| `UserPhysicalCol` | 输入 | 本次物理列数 | 元素 | 0 |

三个维度实参的顺序是列、行、物理列，三者按轴独立选择。

默认值 0 的取值来源：

- `UserValidCol`、`UserValidRow` 为 0 时，取第一数值输入 `src0` 计算视图的有效列数、行数。输入是 Reader 片段时，取本次片段描述中的有效维度。
- `UserPhysicalCol` 为 0 时，保留计算视图的物理列描述。

非零实参必须满足的条件：

- `UserValidCol` 不超过各计算视图的物理列数。
- `UserValidRow` 不超过各计算视图的物理行数。
- 本次计算的有效行数和列数均须为正。
- `UserPhysicalCol` 不小于本次有效列，且不超过类型中的 `Cols`。
- 两个输入的有效区域覆盖本次计算区域。

> 说明：设 `x`、`y` 的类型都是 `AddTile`，有效形状都是 32×32。下表的结果由上述规则推导。
>
> | 调用 | 本次计算区域 | 合法性 | 原因 |
> | --- | --- | --- | --- |
> | `TADD(z, x, y)` | 32×32 | 合法 | 两个维度实参取 0，沿用 `src0` 的有效维度 |
> | `TADD(z, x, y, 5, 20)` | 20×5 | 合法 | 5 和 20 都不超过 32；只计算 `z[r,c] = x[r,c] + y[r,c]`，其中 `0 ≤ r < 20`、`0 ≤ c < 5` |
> | `TADD(z, x, y, 40, 20)` | 无 | 不合法 | 有效列 40 超过物理列数 32 |
> | `TADD(z, x, y, 5, 20, 4)` | 无 | 不合法 | 物理列 4 小于本次有效列 5 |
> | `TADD(z, x, y, 5, 20, 8)` | 20×5 | 合法 | 5 ≤ 8 ≤ 32 |

调用之后 `dst` 的有效维度：本次结果的有效区域是 `R×C`。接口规范规定，除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状；`TADD` 的规范页没有规定这种更新。因此后续操作要使用上表中算出的 20×5 区域时，须用操作的显式维度参数或 Reader 的显式片段维度来绑定，不能凭 getter 的返回值推定结果的有效区域。规则原文见接口规范的[有效维度与输出元数据](https://linxisa.github.io/PTO-C/#CommonTypes--有效维度与输出元数据)。

`UserPhysicalCol` 与“不改变物理形状”“改变寻址几何”的关系：

- 不改变物理形状：Tile 类型中的 `Rows`、`Cols` 以及按它们分配的容量在调用前后不变。
- 改变寻址几何：接口规范规定，非零的 `UserPhysicalCol` 改变本次操作的寻址几何，不执行裁剪或布局转换。本次调用按这个物理列数定位各行的元素。
- 适用范围：只作用于本次调用，不能用改变物理列的方式隐式修改输入数据的排列。规则原文见接口规范的[物理列覆写](https://linxisa.github.io/PTO-C/#CommonTypes--物理列覆写)。

> 说明：接口规范没有展开“寻址几何”的计算方法。按其[形状例子](https://linxisa.github.io/PTO-C/#CommonTypes--形状与容量)，RowMajor Tile 相邻两行的起点相距“物理列数 × 元素宽度”。据此理解，`TADD(z, x, y, 5, 20, 8)` 把第 `r` 行的起点定在第 `r × 8` 个元素处，而不是 `r × 32` 处。

## 类型、布局与容量

### 元素类型

下表区分两件事：“设计允许”指接口规范允许 `TADD` 使用这种元素类型；“当前实现可用”指某个 SDK 已经实现并能运行。接口规范不标注实现版本，并写明“实现是否已经落地不影响接口定义”，因此“当前实现可用”一栏没有可查证的依据，全部标为待验证，需要在目标 SDK 上确认。

| 元素类型 | 布局限制 | 设计允许 | 当前实现可用 |
| --- | --- | --- | --- |
| FP32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32 | 三个操作数的布局一致，取普通 RowMajor、CUBE_M16 或 CUBE_M32 之一 | 允许 | 待验证 |
| FP64；S64、U64 | 三个操作数的布局一致，取普通 RowMajor 或 CUBE_M32。不能用 CUBE_M16，因为 M16 使用非 b64 backing；用 CUBE_M32 时每个逻辑列占两个 CELL | 允许 | 待验证 |
| E2M1X2、E1M2X2、HiF4X2（FP4 类型） | 无 | 不允许。这三种类型不在 `TADD` 的元素类型列表内 | 不适用 |

能加载不等于能计算。`TLOAD` 的可加载类型多于 `TADD` 的可计算类型：上述三种 FP4 类型可以由 `TLOAD` 加载进 Tile，但不能直接用 `TADD` 相加。

接口规范的示例中出现过的 C++ 类型写法：FP32 是 `float`，FP16 是 `__half`，E4M3 是 `__fp8_e4m3`，S8 是 `int8_t`，U8 是 `uint8_t`，U32 是 `uint32_t`，U64 是 `uint64_t`。

三个操作数的元素类型必须相同。`TADD` 不做隐式类型提升，加法直接按操作数的元素类型进行，不会先转换成更宽的类型。

### 布局

- 三个参数的布局必须一致，可选普通 RowMajor 或持久 Local CUBE_M16/M32。
- 源可以通过 `reinterpret_tile` 提供等位宽、非 packed 的 backing，操作时按操作 dtype 检查数值编码。`reinterpret_tile` 的合同见接口规范的[同名小节](https://linxisa.github.io/PTO-C/#CommonTypes--reinterpret_tile)。

### 容量

- 有效区域装入物理载体。Local 的单个对象分配容量为 128 B～64 KiB。
- 容量按二次幂选择：库根据 dtype、布局和物理形状计算所需存储，向上选择至少 128 B 的最小可用容量。需要 384 B 存储时选择 512 B。

## 约束

逐条检查下面的条件，每条只约束一件事。

| 编号 | 检查条件 | 检查时机 |
| --- | --- | --- |
| 1 | `dst`、`src0`、`src1` 的计算视图元素类型相同，并且都在[元素类型](#元素类型)一节的允许列表内 | 编译期 |
| 2 | 三个操作数的布局相同，并且都是普通 RowMajor、CUBE_M16 或 CUBE_M32 之一 | 编译期 |
| 3 | 三个操作数都是 Local Tile。Shared Tile 不能作为 `TADD` 的普通逐元素输入 | 编译期 |
| 4 | 三个操作数计算视图的物理形状和容量匹配 | 编译期 |
| 5 | `src0`、`src1` 在本次计算区域内的有效元素已定义 | 运行时 |
| 6 | 对本次计算区域内的每个位置，两个输入在该位置都有效 | 取决于实参是否为编译期常量 |
| 7 | `dst` 的物理容量能容纳本次结果 | 取决于实参是否为编译期常量 |
| 8 | `UserValidCol` 为 0，或为 1 到各计算视图物理列数之间的整数 | 取决于实参是否为编译期常量 |
| 9 | `UserValidRow` 为 0，或为 1 到各计算视图物理行数之间的整数 | 取决于实参是否为编译期常量 |
| 10 | `UserPhysicalCol` 为 0，或为不小于本次有效列、不超过类型 `Cols` 的整数 | 取决于实参是否为编译期常量 |
| 11 | 输入是 Reader 片段时，它借用的 Tile 在本次读取完成前保持有效 | 运行时 |
| 12 | Writer 输出描述只能放在 `dst` 位置，不能放到 `src0` 或 `src1` 位置 | 编译期 |

条件不满足时的处理分两种：

- 静态非法：类型、布局以及编译期常量实参不满足条件，属于静态非法调用，应由编译器诊断。
- 动态非法：运行时的维度、有效元素是否已定义、容量和分配在结果发布前检查，检查失败时不发布结果；动态非法绑定按架构 fault 处理。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足。原文见接口规范的[类型与调用检查](https://linxisa.github.io/PTO-C/#CommonTypes--类型与调用检查)和[逐元素公共规则](https://linxisa.github.io/PTO-C/#ElementwiseRules--readerwriter-与别名)。

## 特殊用法

### 同一个 Tile 既做输入又做目标

`TADD(x, x, y)` 合法：同一个调用可以重复使用一个已定义的源。普通目标与源同名时执行 read-old/write-new，即读取操作前的源快照。因此每个位置得到的是调用前的 `x` 值加上 `y` 值，不会因为 `x` 在计算过程中被改写而受影响。

### 整数加法的回绕

整数加法按操作位宽取模，溢出不报错。U32 输入 `UINT32_MAX` 与 `1`，结果为 0。这一结果由固定规范推导，编译和硬件运行未执行。

> 说明：同一条规则下，S8 的 `100 + 100` 得 -56。200 超出 S8 的表示范围，按 8 位取模后再按有符号数解释。

### FP16 加法

浮点加法使用操作 dtype 计算，不隐式提升为 FP32，默认舍入为 RNE（round to nearest even），状态位随结果一并发布。FP16 输入的加法全程按 FP16 计算和舍入。规则原文见接口规范的[数值参考](https://linxisa.github.io/PTO-C/#Numerics--逐元素执行合同)。

> 说明：FP16 的 `2048 + 1` 得 2048，而 FP32 的同一算式得 2049。FP16 在 2048 到 4095 之间相邻两个数的间隔是 2，2049 落在 2048 与 2050 的中点，按 RNE 取偶数，得 2048。

### padding 的选择

`Tile` 的模板参数 `Pad` 决定有效区域之外的物理元素是否有定义，默认值是 `PadValue::Null`。

| 取值 | 有效区域之外的物理元素 |
| --- | --- |
| Null（默认） | 未定义，其值不可依赖 |
| Zero、Max、Min | 按所选 dtype 定义 |

> 说明：选择方法。后续操作只读取有效区域时，保持默认的 Null 即可。后续操作会读到有效区域之外的物理元素时，需要这些元素有确定的值，应选用 Zero、Max 或 Min，并确认该操作允许读取 padding。接口规范规定，输入 padding 除非该操作明确允许，否则不可消费。

## 完整声明

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <Writable D, Readable A, Readable B>
void TADD(D &&dst, A &&src0, B &&src1,
          unsigned UserValidCol = 0, unsigned UserValidRow = 0,
          unsigned UserPhysicalCol = 0);
```

| 参数 | 协议 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| `dst` | Writable | 支持 | 不接受 | 支持 |
| `src0` | Readable | 支持 | 支持 | 不接受 |
| `src1` | Readable | 支持 | 支持 | 不接受 |

`D`、`A`、`B` 分别由三个实参推导，算子再校验三者计算视图的 dtype、布局和形状。转发引用用于接收普通 Tile 左值以及临时片段描述，以借用方式传递 Tile payload。普通 Tile 临时值不能据此作为有效借用输入。

## 分片

`TADD` 的输入可以是 Reader 从一个已定义 Tile 中选出的片段，输出可以是 Writer 的输出描述。Reader 和 Writer 的合同见接口规范的 [TileReader](https://linxisa.github.io/PTO-C/#Reader) 和 [TileWriter](https://linxisa.github.io/PTO-C/#Writer)。

### 输入片段

```cpp
using Parent = VecTileM32<float, 32, 8>;
using Part = VecTileM32<float, 32, 4>;
void read_twice(Part &dst, Parent &src) {
  TileReader<Parent> reader(src);
  TADD(dst, reader.read<Part>(0), reader.read<Part>(0));
}
```

`src` 已定义，`dst` 为独立输出。两次读取同一个起始片段合法；该片段全为 3 时，输出全为 6。Reader 不消耗或修改源。

`TileReader<Parent> reader(src)` 借用已完成的 Tile `src`。`read<Part>(0)` 选出从 CELL 偏移 0 开始、类型为 `Part` 的片段，返回的描述满足 `Readable`，可以直接放在输入位置。read 不复制数据。

### 输出描述

```cpp
using Parent = VecTileM32<float, 32, 8>;
using Large = VecTileM32<float, 32, 4>;
using Small = VecTileM32<float, 32, 2>;
// x/y 是已定义 Parent；以下使用新接口。
TileReader<Parent> xr(x), yr(y);
TileWriter<Parent> output;
TADD(output.first<Large>(4), xr.read<Large>(4), yr.read<Large>(4));
TADD(output.middle<Small>(0), xr.read<Small>(0), yr.read<Small>(0));
TADD(output.last<Small>(2), xr.read<Small>(2), yr.read<Small>(2));
auto result = output.finish();
```

三次写入覆盖 [4,8)、[0,2)、[2,4) CELL，阶段不由位置决定。FIRST 不必位于零，LAST 不必位于物理末端。范围须不重叠、在 parent 内并满足最终合法前缀覆盖；片段 dtype、布局、容量和更强对齐按架构校验。

`output.first`、`middle`、`last` 返回的描述满足 `Writable`，放在 `dst` 位置。每次 `TADD` 消费一个描述，就向 `output` 对应的 Tile 写入一个片段；`finish()` 在最后一次写入完成后交出组装好的 Tile。

### 分片的约束

- D/A/B 独立推导，允许普通 Tile 与片段混用。三者计算视图具有相同 dtype 和布局。
- 两个读取片段和写入片段须有相同 dtype、布局和计算形状。CELL 偏移可以不同，位置不决定阶段。
- 操作几何由 Part 决定，不由 Writer Parent 的总容量决定。Writer 取 Part 的几何，不取 Parent 总容量。分片重载分别推导输入和输出类型，并按 Part 校验计算形状。
- Local Writer 的 OPEN parent 只能作为组装目标。Writer 输出范围独立满足覆盖规则，finish 后才交出完成的 parent。

以上示例取自接口规范。接口规范声明：示例未经过真实库编译、ASL 执行或硬件验证。
