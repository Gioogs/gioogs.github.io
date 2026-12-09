# TMATMUL

以零为初值，加上乘积之和，再执行 options 选定的后处理。

> 本页的接口和示例取自待实现的规范，不是已发布 SDK 的接口。照本页示例编译失败时，先看[项目总览](../../../README.md)开头的规范状态说明。标有“说明”的内容是本站按[接口规范](https://linxisa.github.io/PTO-C/#TMATMUL)的规则推导的，不是规范原文。

## 最小例子

下面的函数计算两个 Local 矩阵的乘积 A×B，把结果写入 `plain`。`a`、`b`、`plain` 由调用者准备，`a` 和 `b` 的有效元素已经定义。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using A = CubeTileM16<float, 16, 16>;
using B = CubeTileN8<float, 16, 8>;
using D = CubeAccumulatorM16<float, 16, 8>;
void product(D &plain, A &a, B &b) {
  TMATMUL(plain, a, b);
}
```

| 项目 | 内容 |
| --- | --- |
| 输入 | Local Tile `a`：16 行 16 列的 FP32，即 A，形状 M×K = 16×16。Local Tile `b`：逻辑上 16 行 8 列的 FP32，即 B，形状 K×N = 16×8 |
| 输出 | Local Tile `plain`：16 行 8 列的 FP32，即 D，形状 M×N = 16×8 |
| 数据怎么变 | `plain` 第 `r` 行、第 `n` 列的元素，等于 `a` 第 `r` 行的 16 个元素与 `b` 第 `n` 列的 16 个元素对应相乘后的和。`a`、`b` 只读，`plain` 的旧值不被读取 |
| 结果 | `a`、`b` 的有效元素全为 1 时，`plain` 的 128 个有效元素全为 16 |

例子里的几个术语：

- Local Tile：存放在当前 PE（处理单元）的 Local 存储中的 Tile。
- 角色：矩阵操作数在乘法中的身份。A 是 Left，B 是 Right，D 是 Acc。类型别名 `CubeTileM16`、`CubeTileN8`、`CubeAccumulatorM16` 分别带有这三种角色，不能只因元素类型相同就互换。别名的模板参数依次是元素类型、行数、列数、有效行数、有效列数，后两个可以省略。
- CUBE 布局：矩阵乘引擎 CUBE 使用的存储排列，M16、M32、N8 是三种 CUBE 布局的名字。本例的 A 和 D 用 M16，B 用 N8。
- 有效形状：Tile 中有效行数和有效列数围成的区域，只有这个区域内的元素参与计算。

其他公共概念（Tile、GM、PE、Shared、CELL、`Readable` / `Writable` 等）在[文档导航](../README.md#公共概念)中定义。

`TMATMUL` 的参数不使用 `Readable` / `Writable` 协议，三个位置都要求完整的矩阵角色 Tile。普通 Tile 直接传入即可；Reader 片段和 Writer 输出描述都不接受。接口规范把这类参数归为“完整 Tile”，见[操作数协议](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数)。

> 说明：接口规范没有给出从 GM 加载 A、B 再把 D 写回 GM 的 `TMATMUL` 完整函数。下面的函数由本站拼出：Tile 类型和 GM 视图取自接口规范 `TMATMUL_ACC` 页的示例，加载和写回遵循 `TLOAD`、`TSTORE` 各自的规则。
>
> ```cpp
> #include <common/pto_tileop.hpp>
> using namespace pto;
> using A = CubeTileM16<float, 16, 16>;
> using B = CubeTileN8<float, 16, 8>;
> using D = CubeAccumulatorM16<float, 16, 8>;
> using AGM = global_tensor<const float, RowMajor<16, 16>>;
> using BGM = global_tensor<const float, RowMajor<16, 8>>;
> using OutputGM = global_tensor<float, RowMajor<16, 8>>;
>
> void product(float *out, const float *a, const float *b) {
>   AGM ga(a);
>   BGM gb(b);
>   OutputGM gd(out);
>   A x;
>   B y;
>   D result;
>   TLOAD(x, ga);
>   TLOAD(y, gb);
>   TMATMUL(result, x, y);
>   TSTORE(gd, result);
> }
> ```
>
> `a` 指向按行列排列的 16×16 FP32 矩阵，`b` 指向按行列排列的 16×8 FP32 矩阵，`out` 是可写的 128 个 float。`gb` 的形状是 K×N 即 16×8，与 `ga` 的 16×16 不同。`TLOAD(x, ga)` 把 A 转成 M16 布局，`TLOAD(y, gb)` 把 B 转成 N8 布局，逻辑元素的坐标不变。`TSTORE(gd, result)` 把 `result` 的有效矩形写回 `out`。加载到 CUBE 布局的规则见 [TLOAD](TLOAD.md#加载到-local-cube)。

## 数学语义

![TMATMUL](../../figures/TMATMUL.svg)

对于逻辑形状为 M×K 的 A 和 K×N 的 B，输出 D 为 M×N，每个输出元素沿 K 维累加乘积。

接口规范在 `TMATMUL_ACC` 页给出了带累加输入 C 的公式（[原文](https://linxisa.github.io/PTO-C/#TMATMUL_ACC--数学语义)）：

```
acc[r,n] = C[r,n] + sum(A[r,k] * B[k,n], k = 0..K-1)
D = selected_postprocess(acc)
```

`TMATMUL` 以零为初值，相当于上式中 C 的每个元素都是 0：

```
acc[r,n] = sum(A[r,k] * B[k,n], k = 0..K-1)
D = selected_postprocess(acc)
```

- `M`、`K` 是 A 的有效行数和有效列数。`K`、`N` 是 B 的逻辑形状 K×N 中的两个维度，N 也是 D 的有效列数。A 和 B 在 K 上必须相等。
- 有效输出为当前 PE 的 M×N。
- 逻辑 K 按索引递增累加，每项执行一次融合乘加，并舍入到声明的累加类型。
- 累加类型由输入的数值类决定：浮点输入累加为 FP32，有符号整数输入累加为 S32，无符号整数输入累加为 U32。
- `selected_postprocess` 是 options 选定的后处理。默认的后处理保持累加类型，D 的元素类型就是累加类型。
- D 是新输出，不读取旧值。输出 padding 不属于数学结果。

### B 的形状与存储顺序

B 的数学形状是 K×N，第 `k` 行、第 `n` 列的元素记为 `B[k,n]`。B 存放在不同的位置时，描述和存放的方式不同：

| `b` 的存储 | 布局 | 描述或存放方式 | 转置 |
| --- | --- | --- | --- |
| Local | CUBE_N8 | 始终按逻辑 K×N 描述 | 不允许 TransB |
| Shared，TransB=0（默认） | 非 boxed RowMajor | 按 N×K 存放，第 `n` 行是 B 第 `n` 列的 K 个元素 | 用 `.transpose_b()` 改为 TransB=1 |
| Shared，TransB=1 | 非 boxed RowMajor | 按 K×N 存放 | |

Shared A 的存放方式与此对应：TransA=0（默认）时存 groupM×K，TransA=1 时存 K×groupM。`.transpose_a()`、`.transpose_b()` 只作用于 Shared 输入。

接口规范编程模型页的例子取 K=32、N=8，B 是已发布的 Shared Tile。“B 的数学形状为 K×N，在默认转置设置下，SharedMatrixRight 按 N×K 存储，因此其类型写为 8×32”：

```cpp
using B = SharedTile<SharedMatrixRight<__half, 8, 32, 8, 32>>;
```

> 说明：接口规范的示例都把输入元素设为 1，看不出存储顺序的影响。下面的数值例子由本站按矩阵乘的定义算出。
>
> 设 M、K、N 都是 2：
>
> ```
> A = [[1, 2],      B = [[5, 6],      D = A×B = [[1*5 + 2*7, 1*6 + 2*8],
>      [3, 4]]           [7, 8]]                  [3*5 + 4*7, 3*6 + 4*8]]
>                                        = [[19, 22],
>                                           [43, 50]]
> ```
>
> 正确的结果是 `[[19,22],[43,50]]`。
>
> - 默认设置下，Shared B 的每一行是 B 的一列，存储内容应是 `[[5,7],[6,8]]`。
> - 如果准备了默认设置的 Shared B，却按 K×N 的顺序写入 `[[5,6],[7,8]]`，接口会把每一行当作 B 的一列。实际参与的 B 是 `[[5,7],[6,8]]`，结果是 `[[17,23],[39,53]]`。
> - 使用 `.transpose_b()` 时，Shared B 按 K×N 存放，直接写入 `[[5,6],[7,8]]`，结果仍是 `[[19,22],[43,50]]`。

## 参数与默认值

基础调用 `TMATMUL(c, a, b)` 有三个参数：

| 参数 | 方向 | 含义 | 单位 | 默认值 |
| --- | --- | --- | --- | --- |
| `c` | 输出 | 新矩阵结果输出 | 无 | 必填 |
| `a` | 输入 | 矩阵 Left 输入，逻辑 M×K | 无 | 必填 |
| `b` | 输入 | 矩阵 Right 输入，逻辑 K×N；是 Shared 时的存放方式见[B 的形状与存储顺序](#b-的形状与存储顺序) | 无 | 必填 |

其他重载多出的参数：

| 参数 | 方向 | 含义 | 单位 | 默认值 |
| --- | --- | --- | --- | --- |
| `d` | 输出 | 新结果输出 | 无 | 必填 |
| `options` | 输入 | 后处理及累加选项 | 无 | 必填 |
| `groupM` | 输入 | 四个 PE 合计的核级行数，不是单个 PE 的行数 | 行 | 必填 |

“必填”适用于包含该参数的重载，按选中重载的参数列表提供实参。

输出参数在两个使用 `Attr` 的重载中名为 `c`，在两个使用 `options` 的重载中名为 `d`。两者都是本次调用的新结果输出，不读取旧值。本页正文把输出统称为 D。

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `Attr` | 不需额外 operand 的 FixpAttr 后处理配置 | `FixpAttr{}` |
| `tile_shape_c` | 由对应实参推导的类型，满足 `is_tile_data_v` 约束 | 由实参推导 |
| `tile_shape_a` | 由对应实参推导的类型，满足 `is_local_or_shared_left` 约束 | 由实参推导 |
| `tile_shape_b` | 由对应实参推导的类型，满足 `is_local_or_shared_right` 约束 | 由实参推导 |
| `tile_shape_d` | 由对应实参推导的类型，满足 `is_tile_data_v` 约束 | 由实参推导 |
| `Options` | 后处理与累加选项类型 | 由实参推导 |

### 重载选择

实参列表和 `a`、`b` 的存储共同决定重载。四个重载的完整声明见[完整声明](#完整声明)。

| `a` 的存储 | `b` 的存储 | 不使用 options | 使用 options |
| --- | --- | --- | --- |
| Local | Local | 声明 1：`TMATMUL(c, a, b)` | 声明 4：`TMATMUL(d, a, b, options)` |
| Local | Shared | 声明 2：`TMATMUL(c, a, b, groupM)` | 声明 3：`TMATMUL(d, a, b, options, groupM)` |
| Shared | Shared | 声明 1 | 声明 4 |
| Shared | Local | 不支持 | 不支持 |

- 两个输入都是 Local 时，每个执行调用的 PE 用自己的 A、B 计算自己的 D。
- B 是 Shared Tile 时（A 可以是 Local 或 Shared），选中的是四个 PE 协作的矩阵乘，行分配见[groupM 与四个 PE 的行分配](#groupm-与四个-pe-的行分配)。
- 有 `options` 又有 `groupM` 时，`groupM` 位于 `options` 之后。

### Attr 的默认值

`Attr` 是编译期的后处理配置。默认值 `FixpAttr{}` 的所有字段都处于关闭状态，接口规范称之为默认全零：不做输出转换，不启用激活，不输出 RowMax 或 GroupMax，不转置 Shared 输入。因此 `TMATMUL(c, a, b)` 得到的就是累加值，`c` 的元素类型是累加类型。

使用 `Attr` 的重载只能选择不需要额外操作数的设置。接口规范的例子：

```cpp
TMATMUL<FixpAttr::f16(FixpReluMode::Relu)>(dst, a, b);
```

这次调用把 FP32 累加结果转换为 FP16 并启用 ReLU，`dst` 的元素类型是 FP16。

### 何时使用 options 重载

后处理需要额外的 Tile 时，必须使用带 `options` 的重载。`options` 借用它引用的参数 Tile，不拥有其数据，这些 Tile 和辅助输出须存活到调用结束。链式方法返回新的 options 对象，要使用返回值。

| 写法 | 效果与条件 | 需要的额外 Tile |
| --- | --- | --- |
| `fixp::keep_acc()` | 无转换，D 为派生的累加类型 FP32/S32/U32 | 无 |
| `fixp::f16()` / `fixp::bf16()` | FP32 累加结果转换为 FP16/BF16，D 须匹配 | 无 |
| `fixp::convert<Mode>()` | 按模式转换，Mode 只接受 None/F322F16/F322BF16 | 无 |
| `.relu()` | 启用 ReLU，不需要 operand | 无 |
| `.lrelu(descriptor)` / `.prelu(parameter)` | 启用 LReLU / PReLU，负值乘以 slope。`.prelu` 的参数 Tile 是 Local 的 CUBE_N8，有效形状 1×N，每个元素的低 19 位是 FP19 slope | `.lrelu` 无；`.prelu` 一个输入 Tile |
| `.row_max(output)` | 额外输出每行最大值，有效 M×1 | 一个输出 Tile |
| `.row_max(input, output)` | 将已有的 row maximum 纳入结果，input/output 均为 M×1 | 一个输入 Tile 和一个输出 Tile |
| `.group_max<GroupN>(output)` | 额外输出 M×ceil(N/GroupN)，GroupN 为 8/16/32/48/64/80/96/112/128 | 一个输出 Tile |
| `.max_abs()` | 作用于已启用的 RowMax/GroupMax，先取绝对值；至少启用一个 | 本身不需要，但要求已经启用 RowMax 或 GroupMax |
| `.raw_acc()` | 发布真实可读的 accumulator D；禁止最终转换、激活及辅助归约 | 无 |
| `.transpose_a()` / `.transpose_b()` | 仅转置对应的 Shared primary | 无 |

表中的 primary 指矩阵输入 A、B 本身。RowMax 和 GroupMax 归约的是最终编码后的 D，即经过输出转换和激活之后的结果。它们的使用条件：

- 输入、输出的元素类型必须等于 D 的元素类型，D 只允许 FP32、FP16、BF16。
- RowMax 的载体使用 M16/M32 布局，与 A、D 的 M 布局相同，元素类型与 D 相同，有效形状 M×1。物理列数和 CELL 容量按该元素类型的合法 CUBE 几何推导。
- 辅助输出也须满足最小 CELL 容量，不能只按有效元素的字节数分配。
- RowMax、GroupMax 的输出不得与数学输入或 D 是同一个对象。

完整的方法列表见接口规范的[矩阵 Options 参考](https://linxisa.github.io/PTO-C/#Options--链式方法)。

### groupM 与四个 PE 的行分配

`groupM` 只在 Local A 配 Shared B 时作为实参传入，单位是行，范围是 1 到 128。A 是 Shared 时不传 `groupM`，由 Shared A 推导。

协作计算时，四个 PE 分担 M 方向的行。接口规范给出的分配规则：

```
rowsPerPE = 16    (groupM ≤ 64)
rowsPerPE = 32    (groupM > 64)
validM(i) = clamp(groupM - i * rowsPerPE, 0, rowsPerPE)    i = 0..3
```

`i` 是 PE 的编号。每个 PE 的物理行块是 `rowsPerPE` 行，其中实际有效的行数是 `validM(i)`。

| groupM | rowsPerPE | PE0 | PE1 | PE2 | PE3 | 出处 |
| --- | --- | --- | --- | --- | --- | --- |
| 20 | 16 | 16 | 4 | 0 | 0 | 接口规范 TMATMUL 页的示例 |
| 64 | 16 | 16 | 16 | 16 | 16 | 接口规范编程模型页的示例 |
| 65 | 32 | 32 | 32 | 1 | 0 | 本站按公式计算 |
| 70 | 32 | 32 | 32 | 6 | 0 | 接口规范矩阵规则页的示例 |

以 groupM=20 为例。四个 PE 均参加本次协作调用，PE0、PE1、PE2、PE3 的有效行数依次为 16、4、0、0，物理行块均为 16。调用者按本 PE 的有效行数构造 D，例如 PE1 使用 `D(4, 8)`；A 使用 `(validM, 35)` 构造并准备对应的核级行块。零行 PE 同样参加协作，它的输出没有有效元素可读。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using D = CubeAccumulatorM16<float, 16, 8, DYNAMIC, 8>;
using Row = VecTileM16<float, 16, 2, DYNAMIC, 1>;
using A16 = CubeTileM16<__half, 16, 64, DYNAMIC, 35>;
using B16 = SharedTile<SharedMatrixRight<__half, 8, 64, 8, 35>>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b, size_t{20});
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row), size_t{20});
}
```

A 是 Local，B 是已发布的 Shared Tile，所以显式传入 `size_t{20}`。Shared B 按 N×K 存储，有效 8×35、物理 8×64。所有 primary 的有效元素取数值 1，两个输出的每个有效元素均为 35。`by_attr` 调用选择声明 2，`by_options` 调用选择声明 3。

A 和 B 都是 Shared Tile 时，不传 `groupM`：

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using D = CubeAccumulatorM16<float, 16, 8, DYNAMIC, 8>;
using Row = VecTileM16<float, 16, 2, DYNAMIC, 1>;
using A16 = SharedTile<SharedMatrixLeft<__half, 32, 64, 20, 35>>;
using B16 = SharedTile<SharedMatrixRight<__half, 8, 64, 8, 35>>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b);
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row));
}
```

Shared A 有效 20×35、物理 32×64，接口规范由此推导 groupM=20，四个 PE 的有效行数同样是 16/4/0/0。两个输出的每个有效元素均为 35。`by_attr` 调用选择声明 1，`by_options` 调用选择声明 4。

四个 PE 协作的要求：

- 调用者须让同一 core 的四个 PE 到达同一协作调用位置。
- 有效行数为 0 的 PE 继续执行这次调用，参加协作，它的输出没有有效元素可读。
- 不能把 `groupM` 当作每个 PE 的行数。

## 类型、布局与容量

### dtype 配对

下表区分两件事：“设计允许”指接口规范允许 `TMATMUL` 使用这种组合；“当前实现可用”指某个 SDK 已经实现并能运行。接口规范不标注实现版本，“当前实现可用”一栏没有可查证的依据，全部标为待验证。

| A/B 数值类 | 各自可选 dtype | 累加类型 | 无转换时的 D | 设计允许 | 当前实现可用 |
| --- | --- | --- | --- | --- | --- |
| 浮点 | FP32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E2M1X2、E1M2X2 | FP32 | FP32 | 允许 | 待验证 |
| 有符号整数 | S16、S8、S4X2 | S32 | S32 | 允许 | 待验证 |
| 无符号整数 | U16、U8、U4X2 | U32 | U32 | 允许 | 待验证 |

- A 和 B 可以取同一行内的不同类型，不能跨行混合。FP16×BF16 同属浮点类，合法；S8×U8 分属两个数值类，不合法。
- 本接口的矩阵输入类型限于上表所列的集合。
- FP64、S64、U64 不在集合内，累加类型也没有 64 位。
- FP4 类型中，E2M1X2 和 E1M2X2 属于浮点类，可以作为 A 或 B，每个逻辑元素占 4 位。HiF4X2 不在普通矩阵接口的输入类型集合内。S4X2、U4X2 是 4 位的 packed 整数类型。

接口规范示例中出现过的 C++ 类型写法：FP32 是 `float`，FP16 是 `__half`，BF16 是 `__bf16`，E4M3 是 `__fp8_e4m3`，E2M1X2 是 `__fp4_e2m1x2`，S8 是 `int8_t`，U8 是 `uint8_t`，U32 是 `uint32_t`。其余 dtype 在接口规范的示例中没有给出 C++ 写法。

### 布局

| 操作数 | 存储与布局 |
| --- | --- |
| Local `a` | CUBE_M16 或 CUBE_M32，与 D 同 M 布局，逻辑 M×K |
| Shared `a` | 非 boxed RowMajor；TransA=0 为 groupM×K，TransA=1 为 K×groupM |
| Local `b` | CUBE_N8，逻辑 K×N，不允许 TransB |
| Shared `b` | 非 boxed RowMajor；TransB=0 为 N×K，TransB=1 为 K×N |
| `c` / `d` | Local CUBE_M16 或 CUBE_M32 |

Local 矩阵 Tile 用带角色的类型别名声明：

| 别名 | 角色 | 布局 |
| --- | --- | --- |
| CubeTileM16 / CubeTileM32 | Left | CubeM16 / CubeM32 |
| CubeTileN8 | Right | CubeN8 |
| CubeAccumulatorM16 / CubeAccumulatorM32 | Acc | CubeM16 / CubeM32 |

Shared 矩阵 Tile 写成 `SharedTile<SharedMatrixLeft<...>>` 或 `SharedTile<SharedMatrixRight<...>>`，类型参数的顺序与上表的别名相同。Rows 和 Cols 描述的是存储轴，不是逻辑形状。别名的完整规则见接口规范的[常用 CUBE 别名](https://linxisa.github.io/PTO-C/#CommonTypes--常用-cube-别名)和[Shared 矩阵形状别名](https://linxisa.github.io/PTO-C/#CommonTypes--shared-矩阵形状别名)。

### 容量

- Local 的单个对象分配容量为 128 B～64 KiB，Shared 为 128 B～256 KiB。
- 输出的分配容量须装得下它的物理形状。

接口规范示例中出现的容量：

| 类型 | 物理形状 | 容量 |
| --- | --- | --- |
| `CubeAccumulatorM16<float, 16, 8>` | 16×8 | 512 B |
| `CubeAccumulatorM16<float, 16, 16>` | 16×16 | 1024 B |
| `CubeAccumulatorM16<__half, 16, 16>` | 16×16 | 512 B |
| `VecTileM16<float, 16, 2, 16, 1>`（RowMax 载体） | 16×2，有效 16×1 | 128 B |
| `SharedMatrixLeft<__half, 32, 16, 20, 16>` | 32×16，有效 20×16 | 1024 B |
| `SharedMatrixRight<__half, 8, 16>` | 8×16 | 256 B |

## 约束

逐条检查下面的条件，每条只约束一件事。

| 编号 | 检查条件 | 检查时机 |
| --- | --- | --- |
| 1 | `a`、`b` 属于同一个数值类，即[dtype 配对](#dtype-配对)表中同一行的类型 | 编译期 |
| 2 | `a`、`b` 的元素类型都在 dtype 配对表所列的集合内 | 编译期 |
| 3 | `a`、`b` 的有效 K 相同 | 取决于有效 K 是否为运行时维度 |
| 4 | Local `a` 的布局是 CUBE_M16 或 CUBE_M32 | 编译期 |
| 5 | Local `a` 与 D 使用同一种 M 布局，都是 M16 或都是 M32 | 编译期 |
| 6 | Local `b` 的布局是 CUBE_N8 | 编译期 |
| 7 | `c` / `d` 是 Local 的 CUBE_M16 或 CUBE_M32 布局 | 编译期 |
| 8 | Shared 输入是非 boxed 的 RowMajor 布局 | 编译期 |
| 9 | `a`、`b` 的存储组合是 Local 配 Local、Local 配 Shared 或 Shared 配 Shared | 编译期 |
| 10 | Local A 配 Shared B 时显式传入 `groupM` | 编译期 |
| 11 | `groupM` 的取值在 1 到 128 之间，单位是行 | 运行时 |
| 12 | `a` 是 Shared 时没有传入 `groupM` | 编译期 |
| 13 | 使用 M16 时，每个 PE 的 A 有效行数不超过 16；使用 M32 时不超过 32 | 取决于有效行数是否为运行时维度 |
| 14 | A、D 的容量和输入的有效区域覆盖本 PE 实际参与的计算区域 | 取决于有效行数是否为运行时维度 |
| 15 | N、K 可由所选元素类型的 CELL 物理存储承载 | 编译期 |
| 16 | 任一 Shared 输入是 4 位 packed 类型时，K 和该 Shared 输入的物理列距都是偶数；启用转置时仍须满足 | 编译期 |
| 17 | Shared 输入已完成发布 | 运行时 |
| 18 | `a`、`b` 有效区域内的元素已定义 | 运行时 |
| 19 | 输出与数学输入不是同一个对象；有多个输出时，输出之间也不是同一个对象 | 由调用者保证 |
| 20 | 输出的分配容量装得下输出的物理形状 | 编译期 |
| 21 | RowMax、GroupMax 的输入和输出元素类型等于 D 的元素类型，D 的元素类型是 FP32、FP16、BF16 之一 | 编译期 |
| 22 | `options` 借用的参数 Tile 和辅助输出在调用结束前保持有效 | 由调用者保证 |
| 23 | `Attr` 中只启用不需要额外操作数的设置 | 编译期 |
| 24 | `.raw_acc()` 不与最终转换、激活或辅助归约同时启用 | 编译期 |
| 25 | Reader 片段和 Writer 输出描述不放在任何参数位置 | 编译期 |

第 16 条只约束 Shared 输入。Local 的 packed A 搭配非 packed 的 Shared B 时，A 按 Local 的几何校验。

> 说明：下表的合法性按接口规范的规则判断。
>
> | 写法 | 合法性 | 原因 |
> | --- | --- | --- |
> | Local A 为 FP16，Local B 为 BF16，`TMATMUL(c, a, b)` | 合法 | 两者同属浮点类 |
> | Local A 为 S8，Local B 为 U8 | 不合法 | 有符号整数类与无符号整数类不能混合 |
> | Local A 配 Shared B，`TMATMUL(c, a, b)` | 不合法 | 这种存储组合须显式传入 `groupM` |
> | Local A 配 Shared B，`TMATMUL(c, a, b, size_t{20})` | 合法 | 20 在 1 到 128 之间 |
> | Local A 配 Shared B，`TMATMUL(c, a, b, size_t{129})` | 不合法 | 超出 1 到 128 的范围，触发运行时 trap |
> | Shared A 配 Local B | 不合法 | 不支持这种存储组合 |
> | 整数输入，`fixp::keep_acc().row_max(row)` | 不合法 | 整数输入的 D 是 S32 或 U32，RowMax 的载体只支持 FP32、FP16、BF16 |

条件不满足时的处理：

- K 不匹配、非法的存储组合、dtype 类冲突、后处理与输出 dtype 不匹配，接口规范要求必须拒绝。
- 编译期可判定的 dtype 类、K、布局和 options 冲突由模板检查拒绝。
- 运行时的有效维度按本次计算的合同校验。运行时的地址错误和 Shared 发布错误不统一表现为 C++ 异常。
- `groupM` 超出 1 到 128 时触发运行时 trap。

## 特殊用法

### 有效 K 小于物理 K

输入的物理列数大于有效列数时，只有有效部分参与计算。接口规范的例子：

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using D = CubeAccumulatorM16<float, 16, 8, 16, 8>;
using Row = VecTileM16<float, 16, 2, 16, 1>;
using A16 = CubeTileM16<__half, 16, 64, 16, 35>;
using B16 = CubeTileN8<__half, 64, 8, 35, 8>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b);
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row));
}
```

输入的有效 K=35，物理 K=64；有效 M=16、N=8。所有 primary 的有效元素取数值 1，所有输入已经定义，各输出与数学输入、另一个输出是不同的对象。两个输出的每个有效元素均为 35。`by_attr` 调用选择声明 1，`by_options` 调用选择声明 4。

Options 调用额外输出每行最大值 row，其物理容量 128 B、有效 M×1。本例各列的值相同，因此 row 等于该行任一 D 元素。

### 后处理的执行顺序

令 x 为矩阵累加结果。标量参数用于所有列，vector 参数按逻辑列 `n` 取值。对有限数，后处理依次执行三步：

1. 根据 x 的符号选择乘数 m。未启用激活或 x 非负时，取 quant scale，无参数模式取 1；负值遇 ReLU 取 0；负值遇 LReLU、PReLU 取该列的 slope。
2. 计算 y=x*m。带 offset 的模式先对 y 舍入并饱和到指定的中间有符号位宽，再加 offset。
3. 按目标 dtype 编码结果。RowMax、GroupMax 按列递增的顺序读取最终编码的 D，D、辅助结果和 sticky flags 一起提交。

接口规范的数值例子：`fixp::s8((uint64_t{128 << 10} << 13) | (uint64_t{3} << 37))` 表示 scale=2、offset=3。

| 累加结果 x | 乘数 m | y = x×m | 中间 S9 | 加 offset 3 | S8 结果 |
| --- | --- | --- | --- | --- | --- |
| 10 | 2 | 20 | 20 | 23 | 23 |
| 200 | 2 | 400 | 饱和为 255 | 258 | 低 8 位，`0x02` |

### 输出转换

| 模式与 options 写法 | 要求的累加类型 | D 的元素类型 |
| --- | --- | --- |
| None：`fixp::keep_acc()`、`fixp::convert()` | FP32、S32 或 U32 | 与累加类型相同 |
| F322F16、F322BF16：`fixp::f16()`、`fixp::bf16()`、`fixp::convert<F322F16>()`、`fixp::convert<F322BF16>()` | FP32 | FP16、BF16 |
| REQS8 与 QF322 类，例如 `fixp::s8` | REQS8 接受 S32 或 FP32；QF322 类只接受 FP32 | 模式名所示的类型：S4X2、S8、S16、FP16、BF16、E4M3、HiF8 或 FP32 |
| DEQF16、SHIFT、QS322 类 | S32 | 模式名所示的类型：S16、FP16 或 BF16 |

其中 FP8 模式的目标固定为 E4M3。U32 累加结果只支持无转换的模式。全部模式和中间计算见接口规范的[后处理计算](https://linxisa.github.io/PTO-C/#Options--后处理计算)。

### RowMax 与 GroupMax

下面的例子同时使用输出转换、激活和两个辅助输出：

```cpp
using A = CubeTileM16<float, 16, 16>;
using B = CubeTileN8<float, 16, 16>;
using F16 = CubeAccumulatorM16<__half, 16, 16>;
using HalfRow = VecTileM16<__half, 16, 4, 16, 1>;
using HalfGroups = VecTileM16<__half, 16, 4, 16, 2>;
void fresh(F16 &dst, HalfRow &row, HalfGroups &groups, A &a, B &b) {
  auto options = fixp::f16().relu().row_max(row).group_max<8>(groups).max_abs();
  TMATMUL(dst, a, b, options);
}
```

取 A 的偶数行全部为 +1、奇数行全部为 -1；B 的前 8 列全部为 1、后 8 列全部为 2。每个输出元素累加 16 项乘积，结果如下：

| 行 | 乘积结果，前 8 列、后 8 列 | 转为 FP16 并执行 ReLU 之后的 D | RowMax | GroupMax，GroupN=8 |
| --- | --- | --- | --- | --- |
| 偶数行 | 16、32 | 16、32 | 32 | [16, 32] |
| 奇数行 | -16、-32 | 0、0 | 0 | [0, 0] |

奇数行的 RowMax 是 0 而不是 -16，因为 RowMax 读取的是后处理之后的 D，见[何时使用 options 重载](#何时使用-options-重载)。`row` 和 `groups` 的物理容量都是 128 B：`row` 只有 1 列有效，`groups` 有 2 列有效，与 GroupN=8、N=16 对应。

### Shared 输入的转置

Shared 的 A、B 按转置后的存储轴准备时，用 `.transpose_a()`、`.transpose_b()` 说明存放方式。接口规范的例子：

```cpp
using D = CubeAccumulatorM16<float, 16, 8, DYNAMIC, 8>;
using A = SharedTile<SharedMatrixLeft<__half, 64, 32, 35, 20>>;
using B = SharedTile<SharedMatrixRight<__half, 64, 8, 35, 8>>;
void ordinary(D &dst, A &a, B &b) {
  auto options = fixp::keep_acc().transpose_a().transpose_b();
  TMATMUL(dst, a, b, options);
}
```

两侧的 primary 均按转置后的存储轴准备：A 有效 K×groupM=35×20，B 有效 K×N=35×8。运算仍是 20×35 乘 35×8。primary 全部为 1 时，每个有效结果为 35。四个 PE 协作，D 按本 PE 的 16/4/0/0 有效行构造，零行 PE 没有结果可读。

### K 分块累加

K 方向分块时，每一块调用一次，各次调用计算结果中的同一组位置。首块用 `TMATMUL`，它从零开始累加；后续各块用 `TMATMUL_ACC`，把前一次的结果作为累加输入 C。接口规范编程模型页的例子把 K=32 分成两次 K=16 的计算：

```cpp
using Left  = CubeTileM16<float, 16, 16>;
using Right = CubeTileN8<float, 16, 8>;
using Acc   = CubeAccumulatorM16<float, 16, 8>;

void multiply(Acc &result, Left &a0, Right &b0, Left &a1, Right &b1) {
    Acc partial;
    TMATMUL(partial, a0, b0, fixp::keep_acc().raw_acc());
    TMATMUL_ACC(result, partial, a1, b1, fixp::keep_acc().acc_hint());
}
```

每块 A 有 16 行 16 列，每块 B 有 16 行 8 列。第一笔计算得到 FP32 累加结果 `partial = a0 × b0`，`raw_acc()` 使它作为原始累加器输出。第二笔显式读取 `partial`，得到 `result = partial + a1 × b1`。`acc_hint()` 提示硬件可以重用缓存中的累加值。四块输入全为 1 时，每个输出位置先得到 16，最终得到 32。最后一笔可以按目标类型选择 FIXP 转换或激活。

累加链的规则：

- 前一次调用的 D 作为下一次调用的 C。D 始终是新输出，`TMATMUL_ACC` 的 C 是显式的已定义输入。
- raw D 仍是可读的真实 Tile，可以作为下一次的 C。
- 不能把未完成的 Writer 输出当作 C。
- 使用 `TMATMUL_ACC` 时，C 与 D 须是不同的 Tile，不能写 `TMATMUL_ACC(c, c, a, b)`。

`TMATMUL_ACC` 的声明见接口规范的 [TMATMUL_ACC](https://linxisa.github.io/PTO-C/#TMATMUL_ACC--c-接口)。

## 完整声明

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <FixpAttr Attr = FixpAttr{}, is_tile_data_v tile_shape_c,
          is_local_or_shared_left tile_shape_a,
          is_local_or_shared_right tile_shape_b>
void TMATMUL(tile_shape_c &c, tile_shape_a &a,
                              tile_shape_b &b);

template <FixpAttr Attr = FixpAttr{}, is_tile_data_v tile_shape_c,
          is_local_or_shared_left tile_shape_a,
          is_local_or_shared_right tile_shape_b>
void TMATMUL(tile_shape_c &c, tile_shape_a &a,
                              tile_shape_b &b, size_t groupM);

template <is_tile_data_v tile_shape_d,
          is_local_or_shared_left tile_shape_a,
          is_local_or_shared_right tile_shape_b, fixp::is_options_v Options>
void TMATMUL(tile_shape_d &d, tile_shape_a &a,
                               tile_shape_b &b, const Options &options,
                               size_t groupM);

template <is_tile_data_v tile_shape_d, is_local_or_shared_left tile_shape_a,
          is_local_or_shared_right tile_shape_b, fixp::is_options_v Options>
void TMATMUL(tile_shape_d &d, tile_shape_a &a,
                                    tile_shape_b &b, const Options &options);
```

| 参数 | 协议或存储角色 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| `c` | 完整矩阵角色 Tile | 支持，按重载角色 | 不接受 | 不接受 |
| `a` | 完整矩阵角色 Tile | 支持，按重载角色 | 不接受 | 不接受 |
| `b` | 完整矩阵角色 Tile | 支持，按重载角色 | 不接受 | 不接受 |
| `d` | 完整矩阵角色 Tile | 支持，按重载角色 | 不接受 | 不接受 |

同名 options 形式和无 options 形式是不同的重载。

## 分片

本接口的参数位置不接受 Reader 片段和 Writer 输出描述，不能用分片的方式选取输入或输出的子区域。

- K 方向的分块用 `TMATMUL` 接 `TMATMUL_ACC` 的累加链表达，见[K 分块累加](#k-分块累加)。K 累加使用真实的 C 到 D 的传递，不等同于用 Writer 组装。
- 源 A、B 的各个 K 分块通过分别加载产生，也可以由受支持的 Shared 转换产生。
- 接口规范对矩阵操作数的分片说明见[存储边界](https://linxisa.github.io/PTO-C/#StorageBoundaries--矩阵角色)。

以上示例取自接口规范。接口规范声明：示例未经过真实库编译、ASL 执行或硬件验证。
