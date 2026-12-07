# TMATMUL

## 简介

以零为初值，加上乘积之和，再执行 options 选定的后处理。

## 示意图

![TMATMUL](../../figures/TMATMUL.svg)

## 数学语义

以零为初值，加上乘积之和，再执行 options 选定的后处理。有效输出为当前 PE 的 M×N。

## C++ 接口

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

重载选择：

- 无 options 重载使用编译期 `Attr`，默认 `FixpAttr{}`（全零），只能选择不需额外 operand 的后处理设置。
- 需要额外后处理操作数时选择 options 重载，`options` 借用参数 Tile，须存活到调用结束。
- 带 `groupM` 的重载用于 Local-A/Shared-B 的核级行分配，`groupM` 为四个 PE 合计的有效行数（1..128），不是单 PE 行数；有 options 时位于 options 之后。Shared A 的形式从 Shared A 推导 groupM，不传该参数。

| 参数 | 角色 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| `c` / `d` | 输出 | 支持 | 不接受 | 不接受 |
| `a` | Left 输入，逻辑 M×K | 支持 | 不接受 | 不接受 |
| `b` | Right 输入，逻辑 K×N | 支持 | 不接受 | 不接受 |

常用的 options 写法（`pto::fixp`，链式方法返回新的 options）：

| 写法 | 效果与条件 |
| --- | --- |
| `fixp::keep_acc()` | 无转换，D 为派生的累加类型 FP32/S32/U32 |
| `fixp::f16()` / `fixp::bf16()` | FP32 累加结果转换为 FP16/BF16，D 须匹配 |
| `fixp::convert<Mode>()` | 按模式转换，Mode 只接受 None/F322F16/F322BF16 |
| `.relu()` | 启用 ReLU，不需要 operand |
| `.row_max(output)` | 额外输出每行最大值，有效 M×1 |
| `.row_max(input, output)` | 将已有的 row maximum 纳入结果，input/output 均为 M×1 |
| `.group_max<GroupN>(output)` | 额外输出 M×ceil(N/GroupN)，GroupN 为 8/16/32/48/64/80/96/112/128 |
| `.max_abs()` | 作用于已启用的 RowMax/GroupMax，先取绝对值；至少启用一个 |
| `.raw_acc()` | 发布真实可读的 accumulator D；禁止最终转换、激活及辅助归约 |
| `.transpose_a()` / `.transpose_b()` | 仅转置对应的 Shared primary |

## 示例

### Local 输入与逐重载调用

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_local {
using D = CubeAccumulatorM16<float, 16, 8, 16, 8>;
using Row = VecTileM16<float, 16, 2, 16, 1>;
using A16 = CubeTileM16<__half, 16, 64, 16, 35>;
using B16 = CubeTileN8<__half, 64, 8, 35, 8>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b);
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row));
}
}
```

输入的有效 K=35，物理 K=64；有效 M=16、N=8。所有 primary 的有效元素取数值 1。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。两个输出的每个有效元素均为 35。Options 调用额外输出每行最大值 row，其物理容量 128 B、有效 M×1；本例各列值相同，因此 row 等于该行任一 D 元素。`by_attr` 调用选择声明 1，`by_options` 调用选择声明 4。

### Local A 与 Shared B：显式 groupM

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_mixed {
using D = CubeAccumulatorM16<float, 16, 8, DYNAMIC, 8>;
using Row = VecTileM16<float, 16, 2, DYNAMIC, 1>;
using A16 = CubeTileM16<__half, 16, 64, DYNAMIC, 35>;
using B16 = SharedTile<SharedMatrixRight<__half, 8, 64, 8, 35>>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b, size_t{20});
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row), size_t{20});
}
}
```

四个 PE 均参加本次协作调用，groupM=20。PE0/1/2/3 的有效行数依次为 16/4/0/0，物理行块均为 16。调用者按本 PE 的有效行数构造 D 和 Row，例如 PE1 使用 `D(4, 8)`、`Row(4, 1)`；A 使用 `(validM, 35)` 构造并准备对应核级行块；Shared 输入及其 scale 均须已经发布。零行 PE 参加协作，其输出没有有效元素可读。

Shared B 按 N×K 存储，有效 8×35、物理 8×64；所有 primary 的有效元素取数值 1。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options 调用额外输出每行最大值 row，其物理容量 128 B、有效 M×1；本例各列值相同，因此 row 等于该行任一 D 元素。

两个输出的每个有效元素均为 35。`by_attr` 调用选择声明 2，`by_options` 调用选择声明 3。

### Shared A 与 Shared B：推导 groupM

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_shared {
using D = CubeAccumulatorM16<float, 16, 8, DYNAMIC, 8>;
using Row = VecTileM16<float, 16, 2, DYNAMIC, 1>;
using A16 = SharedTile<SharedMatrixLeft<__half, 32, 64, 20, 35>>;
using B16 = SharedTile<SharedMatrixRight<__half, 8, 64, 8, 35>>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b);
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row));
}
}
```

四个 PE 均参加本次协作调用，groupM=20。PE0/1/2/3 的有效行数依次为 16/4/0/0，物理行块均为 16。调用者按本 PE 的有效行数构造 D 和 Row，例如 PE1 使用 `D(4, 8)`、`Row(4, 1)`；Shared 输入及其 scale 均须已经发布。零行 PE 参加协作，其输出没有有效元素可读。

Shared B 按 N×K 存储，有效 8×35、物理 8×64；Shared A 有效 20×35、物理 32×64；所有 primary 的有效元素取数值 1。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options 调用额外输出每行最大值 row，其物理容量 128 B、有效 M×1；本例各列值相同，因此 row 等于该行任一 D 元素。

两个输出的每个有效元素均为 35。`by_attr` 调用选择声明 1，`by_options` 调用选择声明 4。

以上结果为库数学合同的预期，示例未编译或运行硬件。

## 约束

| 项目 | 规则 |
| --- | --- |
| 存储组合 | Local A + Local B：三参数形式，或追加 options。Shared A + Shared B：从 Shared A 推导整个核的 M，可追加 options。Local A + Shared B：显式传 groupM，有 options 时先 options、后 groupM。Shared A + Local B：不支持 |
| 操作数布局 | 各重载只接受完整矩阵角色 Tile。Local A 为 CUBE_M16 或 CUBE_M32，与 D 同 M 布局，逻辑 M×K；Local B 为 CUBE_N8，逻辑 K×N，不允许 TransB。Shared A 为非 boxed RowMajor，TransA=0 时存 groupM×K，TransA=1 时存 K×groupM；Shared B 为非 boxed RowMajor，TransB=0 时存 N×K，TransB=1 时存 K×N。D 为 Local CUBE_M16/M32 |
| 维度 | A/B 有效 K 必须相同。Local M16 最多 16 行，M32 最多 32 行；N/K 须可由所选 dtype 的 CELL 物理存储承载。Shared 输入必须已完成 generation 发布。输出 padding 不属于数学结果 |
| 四 PE 行分配 | groupM 为核级总行数，范围 1..128，超出触发运行时 trap。groupM≤64 时每 PE 物理行块为 16，否则为 32；第 i 个 PE 的有效行数为 `clamp(groupM - i * rowsPerPE, 0, rowsPerPE)`。物理块大小不要求 C++ 有效维度必须使用静态类型。A/D 的容量及输入有效区域须覆盖本 PE 实际参与的计算区域；零行 PE 参加协作，其输出没有有效元素可读。不能将 groupM 当作每 PE 的 M |
| 别名 | 各输出与数学输入、另一个输出分配独立对象；RowMax/GroupMax 辅助输出不得与数学输入或 D 别名 |
| 数值 | 逻辑 K 按索引递增累加，每项执行一次融合乘加，并舍入到声明的累加类型；基础操作从零开始 |
| K 分片 | 通过完整 C→D 累加链表达：前一调用的 D 作为下一调用的 C；D 始终为新输出，ACC 形式的 C 为显式已定义输入。每次调用独立遵守 Shared 发布和 scale 配对规则 |
| Options | 需要额外 operand 的后处理只能通过 options 重载。RowMax/GroupMax 基于最终编码后的 D，输入/输出 dtype 必须等于 D，D 只允许 FP32/FP16/BF16；RowMax 载体使用与 primary 相同的 M16/M32 布局，有效 M×1；物理列数和 CELL 容量按该 dtype 的合法 CUBE 几何推导。辅助输出也须满足最小 CELL 容量，不可只按有效元素字节数分配。`acc_hint` 仅用于 ACC 形式；`transpose_a`/`transpose_b` 仅作用于 Shared primary |
| 诊断 | K 不匹配、非法角色/存储组合、dtype 类冲突、后处理与输出 dtype 不匹配必须拒绝。编译期可判定的冲突由模板检查拒绝；运行时有效维度按本次计算合同校验，运行时地址/Shared 发布错误不统一表现为 C++ 异常 |

dtype 配对由矩阵公共规则规定。A/B 可以取同一行内的不同类型，不能跨行混合。

| A/B 数值类 | 各自可选 dtype | 累加类型 | 无转换时的 D |
| --- | --- | --- | --- |
| 浮点 | FP32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E2M1X2、E1M2X2 | FP32 | FP32 |
| 有符号整数 | S16、S8、S4X2 | S32 | S32 |
| 无符号整数 | U16、U8、U4X2 | U32 | U32 |

例如 FP16×BF16 属于浮点类；S8×U8 不合法。本接口的矩阵输入类型限于上述集合。

## Bundle 对照

ISA 操作 `TMATMUL`：`BSTART.TMATMUL`，引擎 `CUBE`、Function `0`。

| 重载（按声明顺序） | 参数及指令绑定 |
| --- | --- |
| 1 | 本重载 Attr 默认全零，启用项须无需额外 operand。LB0=M（Shared A 时推导 groupM），LB1=N，LB2=K；GEMV 固定 M=1。B.FPATR 位域、27 个模式、descriptor 保留位、CCTRL raw/acc_hint 及输入绑定次序按 Options 表核对；默认 RMode=NONE、Sat=0 |
| 2 | 本重载 Attr 默认全零，启用项须无需额外 operand。groupM 是核级行数，绑定 LB0；LB1=N，LB2=K。B.FPATR 位域、27 个模式、descriptor 保留位、CCTRL raw/acc_hint 及输入绑定次序按 Options 表核对；默认 RMode=NONE、Sat=0 |
| 3 | 本重载使用 Options，按其类型带入 quant、PReLU、RowMax、GroupMax、CScale 槽。groupM 是核级行数，绑定 LB0；LB1=N，LB2=K。B.FPATR 位域、27 个模式、descriptor 保留位、CCTRL raw/acc_hint 及输入绑定次序按 Options 表核对；默认 RMode=NONE、Sat=0 |
| 4 | 本重载使用 Options，按其类型带入 quant、PReLU、RowMax、GroupMax、CScale 槽。LB0=M（Shared A 时推导 groupM），LB1=N，LB2=K；GEMV 固定 M=1。B.FPATR 位域、27 个模式、descriptor 保留位、CCTRL raw/acc_hint 及输入绑定次序按 Options 表核对；默认 RMode=NONE、Sat=0 |
