---
---
# TMATMUL

以零为初值，加上乘积之和，再执行 options 选定的后处理。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TMATMUL](../figures/TMATMUL.svg)

## 数学语义

TMATMUL 计算 A[M,K]×B[K,N]。对于逻辑形状为 M×K 的 A 和 K×N 的 B，输出 D 为 M×N，每个输出元素沿 K 维累加乘积。`TMATMUL_ACC` 的[数学语义](TMATMUL_ACC.md#数学语义)给出累加公式，未启用 CScale 时：

```
acc[r,n] = C[r,n] + sum(A[r,k] * B[k,n], k = 0..K-1)
D = selected_postprocess(acc)
```

基础操作从零开始，ACC 从显式 C 开始。逻辑 K 按索引递增累加，每项执行一次融合乘加，并舍入到声明的物理累加类型。点积完成后按 Options 执行逐元素后处理、最终 D 类型的辅助规约，再一起发布输出与状态。有效输出为 M×N。不读取旧结果；输出 [padding](../terms.md#常用术语) 不属于数学结果。浮点异常值、渐进下溢和编码规则见[数值参考](../numerics.md)。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <FixpAttr Attr = FixpAttr{}, typename tile_shape_c,
          typename tile_shape_a, typename tile_shape_b>
  requires(SameMatrixStorage<tile_shape_a, tile_shape_b>)
void TMATMUL(tile_shape_c &c, tile_shape_a &a,
                              tile_shape_b &b);

template <FixpAttr Attr = FixpAttr{}, typename tile_shape_c,
          typename tile_shape_a, typename tile_shape_b>
  requires(LocalSharedMatrix<tile_shape_a, tile_shape_b>)
void TMATMUL(tile_shape_c &c, tile_shape_a &a,
                              tile_shape_b &b, size_t groupM);

template <typename tile_shape_d,
          typename tile_shape_a, typename tile_shape_b, typename Options>
  requires(LocalSharedMatrix<tile_shape_a, tile_shape_b>)
void TMATMUL(tile_shape_d &d, tile_shape_a &a,
                               tile_shape_b &b, const Options &options,
                               size_t groupM);

template <typename tile_shape_d, typename tile_shape_a,
          typename tile_shape_b, typename Options>
  requires(SameMatrixStorage<tile_shape_a, tile_shape_b>)
void TMATMUL(tile_shape_d &d, tile_shape_a &a,
                                    tile_shape_b &b, const Options &options);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `Attr` | 不需额外 operand 的 FixpAttr 后处理配置 | `FixpAttr{}` |
| `tile_shape_c` | `c` 的类型，Local 或 Shared 矩阵 Tile | 由实参推导 |
| `tile_shape_a` | `a` 的类型，Local 或 Shared 矩阵 Tile（Left 输入） | 由实参推导 |
| `tile_shape_b` | `b` 的类型，Local 或 Shared 矩阵 Tile（Right 输入） | 由实参推导 |
| `tile_shape_d` | `d` 的类型，Local 或 Shared 矩阵 Tile | 由实参推导 |
| `Options` | 后处理与累加选项类型 | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `c` | out | 新矩阵结果输出 | 必填 |
| `a` | in | 矩阵 Left 输入，逻辑 M×K | 必填 |
| `b` | in | 矩阵 Right 输入，逻辑 K×N；Shared 物理排列见矩阵合同 | 必填 |
| `groupM` | in | 核级行数，非单 Bank 行数 | 必填 |
| `d` | out | 新结果输出 | 必填 |
| `options` | in | 后处理及累加选项，字段见 Options | 必填 |

表中“必填”适用于包含该参数的重载；按选中重载的参数列表提供实参。

无 options 重载使用 Attr；需额外后处理操作数时选择 options 重载。带 groupM 重载用于 Local-A/Shared-B 的核级行分配。同名 options 和无 options 形式是不同重载。

本页各重载按声明接受完整 Left/Right/Acc/Bias/Scale 角色对象，见[三类参数](../operand-roles.md#三类参数)。

两个 `Attr` 重载的输出参数名为 `c`，两个 options 重载的输出参数名为 `d`。`d` / `dst` / 基础 `TMATMUL` 的 `c` 是输出，不读取旧结果。`TMATMUL_ACC` 的 `c` 是输入，AccType、M×N，与 `d` 不同 Tile 索引。

| `a` 的存储 | `b` 的存储 | 选择 |
| --- | --- | --- |
| Local | Local | 一次调用用自己的 A、B 计算自己的 D |
| Local | Shared | 显式传 `groupM`；有 options 时先 options、后 `groupM` |
| Shared | Shared | 从 Shared A 推导整个核的 M；可追加 options |
| Shared | Local | 不支持 |

### Attr

`Attr` 是编译期 FixpAttr，默认全零；无 options 形式使用，只能选择不需额外 operand 的设置。FixpAttr 的默认值关闭全部功能。默认后处理保持 accumulator 类型。使用 `FixpAttr` 的例子见[转换、激活与两个辅助输出](#转换激活与两个辅助输出)中的 `compile_time_attr`。

### FixpAttr

```cpp
struct FixpAttr {
  FixpPreQuantMode PreQuant = FixpPreQuantMode::None;
  FixpReluMode Relu = FixpReluMode::None;
  uint8_t GroupNCode = 0;
  bool RowMaxEn = false, GroupMaxEn = false, RowMaxInit = false;
  bool MaxAbsEn = false, TransA = false, TransB = false, CScaleEn = false;
  CubeControl CubeCtrl = CubeCtrlNone;
  static constexpr FixpAttr keep_acc(FixpReluMode mode = FixpReluMode::None);
  static constexpr FixpAttr f16(FixpReluMode mode = FixpReluMode::None);
  static constexpr FixpAttr bf16(FixpReluMode mode = FixpReluMode::None);
  constexpr FixpAttr transpose_a(bool enable = true) const;
  constexpr FixpAttr transpose_b(bool enable = true) const;
  constexpr FixpAttr cscale_enable(bool enable = true) const;
  constexpr FixpAttr with_cube_ctrl(CubeControl control) const;
  constexpr uint32_t encoding() const;
};
```

FixpAttr 的默认值关闭全部功能。PreQuant、Relu、GroupN 和开关属于编译期属性。

### options

`options` 在一次 `TMATMUL`/`TGEMV` 调用中配置 accumulator 输出转换、激活、辅助规约以及合法的输入变换。它借用参数 Tile，不拥有其数据；相关对象须存活到调用完成。builder 返回新 options，需使用返回值。构造函数的声明：

```cpp
namespace pto::fixp {
constexpr auto keep_acc();
constexpr auto f16();
constexpr auto bf16();
template <FixpPreQuantMode Mode = FixpPreQuantMode::None>
constexpr auto convert();
template <FixpPreQuantMode Mode>
constexpr auto scalar(uint64_t descriptor);
template <FixpPreQuantMode Mode, typename T>
constexpr auto vector(T &parameter);
constexpr auto s8(uint64_t descriptor);
template <typename T> constexpr auto s8(T &parameter);
}
```

keep_acc 保留 FP32/S32/U32 accumulator；f16/bf16 要求 FP32 accumulator 并分别产生 FP16/BF16。convert 只接受 None/F322F16/F322BF16。scalar/vector 只接受对应参数类别的 mode；s8 是 QF322S8Pre/VQF322S8Pre 快捷入口。不能仅凭 D 类型选择 mode，必须同时匹配 A/B 派生的 accumulator 类。

以下是 Options 对象的成员声明，auto 返回新的具体 Options 类型：

```cpp
constexpr auto relu() const;
constexpr auto lrelu(uint64_t descriptor) const;
template <typename T> constexpr auto prelu(T &parameter) const;
template <typename T> constexpr auto row_max(T &output) const;
template <typename I, typename O>
constexpr auto row_max(I &input, O &output) const;
template <int GroupN, typename T>
constexpr auto group_max(T &output) const;
constexpr auto max_abs() const;
template <bool Enable = true> constexpr auto transpose_a() const;
template <bool Enable = true> constexpr auto transpose_b() const;
template <typename T> constexpr auto cscale(T &scale) const;
template <bool Enable = true> constexpr auto cscale_enable() const;
constexpr auto raw_acc() const;
constexpr auto acc_hint() const;
```

| 链式方法 | 参数方向、结果与限制 |
| --- | --- |
| `relu()` | 不需要 operand；启用 ReLU |
| `lrelu(descriptor)` | 输入，低 19 位 FP19 slope，高位零 |
| `prelu(parameter)` | 输入，Local U64 CUBE_N8，有效 1×N，每项低 19 位 FP19 slope，高位零 |
| `row_max(output)` | 输出，fresh reduction，有效 M×1 |
| `row_max(input, output)` | 输入/输出分离，将已有 row maximum 纳入结果，均为 M×1 |
| `group_max<GroupN>(output)` | 输出，M×ceil(N/GroupN)；GroupN 为 8/16/32/48/64/80/96/112/128 |
| `max_abs()` | 作用于已经启用的 RowMax/GroupMax；至少启用一个 |
| `transpose_a()` / `transpose_b()` | 仅对应 Shared primary，不转置 Local 或 MX scale；`transpose_b()` 仅对 Normal 区 Shared B 有效 |
| `cscale_enable()` | 只设置属性，默认 Enable=true；不会提供 scale operand，启用后仍须合法的 cscale Tile |
| `cscale(scale)` | 输入，Local U8 CUBE_M32 M×1；仅 FP32 TMATMUL_ACC/TMATMUL_MX_ACC |
| `raw_acc()` | CCTRL[0]，发布真实可读 accumulator D；禁止最终转换、激活及辅助 reduction |
| `acc_hint()` | CCTRL[1]，仅 ACC 形式；显式 C 的透明缓存提示，不改变数学结果 |

### groupM 与 Bank 的行分布

`groupM`：核级行数 1..128，仅 TMATMUL Local-A/Shared-B 形式；有 options 时位于其后。B 使用 SharedTile 时（A 可为 Local 或 Shared），groupM 指定输出 D 的核级总行数，一次调用完成整个 groupM×N 的计算。

D 为 Local CUBE，物理 M 布局随 groupM 选择：groupM≤64 时为 M16，每 Bank 物理行块为 16；否则为 M32，每 Bank 物理行块为 32。主结果和已启用的 GroupMax 继承 Local A 的分片边界：下列公式描述 Local A 已按 Contiguous 放置时的输出；使用 Shared A 时结果固定按 Contiguous 分配。第 i 个 Bank 的实际有效行数为：

```
validM(i) = clamp(groupM - i * rowsPerBank, 0, rowsPerBank)
```

| groupM | 每 Bank 物理行块 | Bank0 | Bank1 | Bank2 | Bank3 |
| --- | --- | --- | --- | --- | --- |
| [20](#local-a-与-shared-b显式-groupm) | 16 | 16 | 4 | 0 | 0 |
| [64](../programming-model.md#一次矩阵乘的-bank-行分布) | 16 | 16 | 16 | 16 | 16 |
| [70](#groupm-大于-64-的-m32-尾行) | 32 | 32 | 32 | 6 | 0 |

显式 groupM 超出 1..128 会触发运行时 trap。不能将 groupM 当作单个 Bank 的行数。

### 同族接口

| 族 | 初始累加值 | 额外数学输入 |
| --- | --- | --- |
| TMATMUL / TGEMV | 零 | 无 |
| 后缀 _ACC | 显式 C | C 与 D 同有效形状，dtype 为累加类型 |
| 后缀 _BIAS | 零；乘积和完成后再加 Bias | Local CUBE_N8，逻辑 1×N，dtype 为累加类型 |
| 名称含 _MX | 对 A/B 按 K 分组缩放后乘加 | 由各侧 dtype 决定 scale 是否存在 |

[TMATMUL_ACC dtype 配对](TMATMUL_ACC.md#类型布局与容量)写明：带 MX scale 的操作是独立 TMATMUL_MX_ACC 接口，不能给本函数随意追加 scale 参数。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_local {
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous, 16, 8>;
using Row = VecTileM16<float, 16, 2, BankDistribution::Contiguous, 16, 1>;
using A16 = CubeTileM16<__half, 16, 64, BankDistribution::Contiguous, 16, 35>;
using B16 = CubeTileN8<__half, 64, 8, BankDistribution::Contiguous, 35, 8>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b);
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row));
}
}
```

输入的有效 K=35，物理 K=64；有效 M=16、N=8。所有 primary 的有效元素取数值 1。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options 调用额外输出每行最大值 `row`，其物理容量 128 B、有效 M×1；本例各列值相同，因此 `row` 等于该行任一 D 元素。

两个输出的每个有效元素均为 35。以上为库数学合同的预期；示例的声明选择与数值执行验证分别记录。

`A16`、`B16`、`D` 分别表达矩阵左输入、矩阵右输入、累加结果，见[布局](#布局)。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

### dtype 配对

| A/B 数值类 | 各自可选 dtype | 累加类型 | 无转换 D |
| --- | --- | --- | --- |
| 浮点 | FP32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E2M1、E1M2（实现待验证） | FP32 | FP32 |
| 有符号整数 | S16、S8、S4（实现待验证） | S32 | S32 |
| 无符号整数 | U16、U8、U4（实现待验证） | U32 | U32 |

- 普通矩阵的浮点输入产生 FP32 累加；有符号输入产生 S32，无符号输入产生 U32。
- A/B 可以取同一行内的不同类型，不能跨行混合；S8×U8 不合法。
- 本接口的矩阵输入类型限于上述集合。
- packed 低精度类型不能按 C++ 的 `sizeof` 推导逻辑元素数。

### 输出的元素类型

`d` / `dst` / 基础 `TMATMUL` 的 `c`：输出；不读取旧结果；dtype 由 options 决定。默认后处理保持 accumulator 类型。

| 模式 | accumulator → 输出 | 中间计算 |
| --- | --- | --- |
| None | FP32/S32/U32 → 原类型 | 保留累加结果；启用激活时按激活路径计算 |
| F322F16 / F322BF16 | FP32 → FP16/BF16 | 按目标格式舍入 |
| REQS8 / QF322S8（含 vector） | S32 / FP32 → S8 | `S9_sat(round(y)) + signed9(offset)`，再编码 S8 |
| QF322S4（含 vector） | FP32 → S4 | `S5_sat(round(y)) + signed5(offset)`，再编码 packed S4 |
| QF322S16（含 vector） | FP32 → S16 | `S17_sat(round(y)) + signed17(offset)`，再编码 S16 |
| SHIFT 12/13 | S32 → S16 | 对 S32 算术右移 code+1 位，再钳制到 [-32768,32767] |
| DEQF16 / QS322BF16 | S32 → FP16/BF16 | 对 y 执行目标浮点编码 |
| 其他 QF322 浮点模式 | FP32 → 对应浮点格式 | 对 y 执行目标浮点编码；FP8 的目标为 E4M3 |

REQ/DEQ/SHIFT 和 QS322 类接受 S32 accumulator；QF322 类接受 FP32。U32 只支持 None。未列编码保留。输出分别为名称所示 S4/S8/S16/FP16/BF16/FP8/HiF8/FP32；FP8 模式的目标为 E4M3。处理顺序和特殊值见[后处理计算](../options.md#后处理计算)。

### 布局

| 操作数 | 物理/有效描述 |
| --- | --- |
| Local A | CUBE_M16 或 CUBE_M32，与 D 同 M 布局，逻辑 M×K |
| Local B | CUBE_N8，逻辑 K×N，不允许 TransB |
| Shared A | 非 boxed RowMajor；TransA=0 为 groupM×K，TransA=1 为 K×groupM |
| Shared B | 非 boxed RowMajor；Normal 区（S1–S23）TransB=0 存 [N,K]、TransB=1 存 [K,N]；Right 区（S24–S31）存 [N,K] 且 K 连续，不支持 TransB |
| D | Local CUBE_M16/M32 |

下列别名模板参数均为 `<Element, Rows, Cols, BankDistribution Distribution, ValidRows=Rows, ValidCols=Cols>`，定义见[公共类型页](../types.md#常用-cube-别名)：

| 别名 | 角色 | 布局 |
| --- | --- | --- |
| `VecTileM16` / `VecTileM32` | Vec | CubeM16 / CubeM32 |
| `CubeTileM16` / `CubeTileM32` | Left | CubeM16 / CubeM32 |
| `CubeTileN8` | Right | CubeN8 |
| `CubeAccumulatorM16` / `CubeAccumulatorM32` | Acc | CubeM16 / CubeM32 |

这些类型分别表达向量运算、矩阵左输入、矩阵右输入、累加结果，不能只因 float 相同就互换角色。

`SharedMatrixLeft`/`SharedMatrixRight` 表达矩阵角色，Shared primary 物理形状与 Local CUBE 不同。这些别名定义带 Left/Right 角色的 RowMajor 形状；Shared 存储对象写为 `SharedTile<SharedMatrixLeft<...>>` 或 `SharedTile<SharedMatrixRight<...>>`。Rows/Cols 描述存储轴。A 的未转置有效形状为 groupM×K；B 的未转置有效形状为 N×K。转置时分别按 K×groupM 和 K×N 准备存储。

### 容量

| 存储 | 单对象分配容量 | 编码 |
| --- | --- | --- |
| Local | 128 B～64 KiB | B.IOT SizeCode 1..10 |
| Shared | 128 B～256 KiB | B.IOS SizeCode 1..12 |

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `a`、`b` 的数值类 | 可以取同一行内的不同类型，不能跨行混合 |
| `a`、`b` 的元素类型 | 本接口的矩阵输入类型限于[上述集合](#dtype-配对) |
| `a`、`b` 的有效 K | 必须相同 |
| `a`、`b` 的内容 | 所有数学输入先初始化 |
| Local `a` | CUBE_M16 或 CUBE_M32，与 D 同 M 布局；M16 最多 16 行，M32 最多 32 行 |
| Local `b` | CUBE_N8，逻辑 K×N，不允许 TransB |
| Shared `a`、`b` | 非 boxed RowMajor；Shared 输入必须已经完成 generation 发布 |
| `a`、`b` 的存储组合 | Shared TMATMUL 只接受 Local-A/Shared-B 或 Shared-A/Shared-B；Shared A + Local B 不支持 |
| `groupM` | 核级行数 1..128，仅 TMATMUL Local-A/Shared-B 形式；显式 groupM 超出 1..128 会触发运行时 trap。不能将 groupM 当作单个 Bank 的行数 |
| 行分布 | D 的有效行按 Bank 行块分布；零行 Bank 没有可读的有效元素 |
| N、K | 须可由所选 dtype 的 CELL 物理存储承载 |
| Shared Matrix 有任一 4 位 primary | K 及该 packed parent 的物理列距均为偶数；TransA 保持此条件。此条件作用于 Shared packed primary，Local packed A 搭配非 packed Shared B 按原 Local 几何校验 |
| 容量 | A/D 的容量及输入有效区域须覆盖各 Bank 实际参与的计算区域 |
| 输出 | 不读取旧结果；各输出与数学输入、另一个输出分配独立对象 |
| `Attr` | 只能选择不需额外 operand 的设置 |
| `options` 借用的对象 | 可借用参数及辅助输出，必须存活到调用结束 |
| RowMax/GroupMax | 基于最终编码后的 D，输入/输出 dtype 必须等于 D，且 D 只允许 FP32/FP16/BF16。RowMax carrier 使用与 primary 相同的 M16/M32 布局及输出 dtype，有效形状 M×1；物理列数和 CELL 容量按该 dtype 的合法 CUBE 几何推导。辅助输出也须满足最小 CELL 容量，不可只按有效元素字节数分配。禁止与数学输入或 D 非法 alias |
| options 的非法组合 | 重复配置同类 operand、max_abs 缺少规约、raw_acc 与后处理并用、acc_hint 用于非 ACC |
| 必须拒绝的调用 | K 不匹配、非法角色/存储组合、dtype 类冲突、后处理与输出 dtype 不匹配 |
| 检查方式 | 编译期可判定的 dtype 类、K、布局和 options 冲突由模板检查拒绝；运行时有效维度按本次计算合同校验。运行时地址/Shared 发布错误不统一表现为 C++ 异常 |

## 特殊用法

### Local A 与 Shared B：显式 groupM

一次调用完成核级 groupM=20 的输出。Bank0/1/2/3 的有效行数依次为 16/4/0/0，物理行块均为 16。调用者构造核级的 D 和 Row，有效形状分别为 20×8 与 20×1，有效行按 Bank 分布；A 使用 `(20, 35)` 构造并覆盖核级行块；Shared 输入及其 scale 均须已经发布。Bank2/3 无有效行，D 的对应行号没有可读的有效元素。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_mixed {
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous, DYNAMIC, 8>;
using Row = VecTileM16<float, 16, 2, BankDistribution::Contiguous, DYNAMIC, 1>;
using A16 = CubeTileM16<__half, 16, 64, BankDistribution::Contiguous, DYNAMIC, 35>;
using B16 = SharedTile<SharedMatrixRight<__half, 8, 64, BankDistribution::Contiguous, 8, 35>>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b, size_t{20});
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row), size_t{20});
}
}
```

Shared B 按 N×K 存储，有效 8×35、物理 8×64；所有 primary 的有效元素取数值 1。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options 调用额外输出每行最大值 `row`，其物理容量 128 B、有效 M×1；本例各列值相同，因此 `row` 等于该行任一 D 元素。

两个输出的每个有效元素均为 35。以上为库数学合同的预期；示例的声明选择与数值执行验证分别记录。

### Shared A 与 Shared B：推导 groupM

一次调用完成核级 groupM=20 的输出。Bank0/1/2/3 的有效行数依次为 16/4/0/0，物理行块均为 16。调用者构造核级的 D 和 Row，有效形状分别为 20×8 与 20×1，有效行按 Bank 分布；Shared 输入及其 scale 均须已经发布。Bank2/3 无有效行，D 的对应行号没有可读的有效元素。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_shared {
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous, DYNAMIC, 8>;
using Row = VecTileM16<float, 16, 2, BankDistribution::Contiguous, DYNAMIC, 1>;
using A16 = SharedTile<SharedMatrixLeft<__half, 32, 64, BankDistribution::Contiguous, 20, 35>>;
using B16 = SharedTile<SharedMatrixRight<__half, 8, 64, BankDistribution::Contiguous, 8, 35>>;

void product(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b) {
  TMATMUL(by_attr, a, b);
  TMATMUL(by_options, a, b, fixp::keep_acc().row_max(row));
}
}
```

Shared B 按 N×K 存储，有效 8×35、物理 8×64；Shared A 有效 20×35、物理 32×64；所有 primary 的有效元素取数值 1。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options 调用额外输出每行最大值 `row`，其物理容量 128 B、有效 M×1；本例各列值相同，因此 `row` 等于该行任一 D 元素。

两个输出的每个有效元素均为 35。以上为库数学合同的预期；示例的声明选择与数值执行验证分别记录。

### groupM 大于 64 的 M32 尾行

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace matrix_group70 {
using A = CubeTileM32<__half, 32, 64, BankDistribution::Contiguous, DYNAMIC, 35>;
using B = SharedTile<SharedMatrixRight<__half, 8, 64, BankDistribution::Contiguous, 8, 35>>;
using D = CubeAccumulatorM32<float, 32, 8, BankDistribution::Contiguous, DYNAMIC, 8>;
using Row = VecTileM32<float, 32, 1, BankDistribution::Contiguous, DYNAMIC, 1>;
void product(D &dst, Row &row, A &a, B &b) {
  TMATMUL(dst, a, b, fixp::keep_acc().row_max(row), size_t{70});
}
}
```

每 Bank 物理行块为 32，实际有效行为 32/32/6/0；D 为 M32 CUBE，A/D/Row 的有效形状分别为 70×35、70×8、70×1，有效行按 Bank 分布。B 已发布。Row 的物理容量 128 B，D 为 1024 B；Bank3 没有有效输出元素。primary 有效元素均为 1；`product` 的 D 及 Row 均为 35。

### K 分块累加

下面的函数接收已经加载的四个输入块，将 K=32 分成两次 K=16 的计算。每块 A 有 16 行 16 列，每块 B 有 16 行 8 列，两次调用都计算结果中的同一组 16×8 个位置。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Left  = CubeTileM16<float, 16, 16, BankDistribution::Contiguous>;
using Right = CubeTileN8<float, 16, 8, BankDistribution::Contiguous>;
using Acc   = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous>;

void multiply(Acc &result, Left &a0, Right &b0, Left &a1, Right &b1) {
    Acc partial;
    TMATMUL(partial, a0, b0, fixp::keep_acc().raw_acc());
    TMATMUL_ACC(result, partial, a1, b1, fixp::keep_acc().acc_hint());
}
```

第一笔计算得到 FP32 累加结果 `partial = a0 × b0`，`raw_acc()` 使它作为原始累加器输出。第二笔显式读取 partial，得到 `result = partial + a1 × b1`。`acc_hint()` 提示硬件可重用缓存中的累加值。若四块输入全为 1，每个输出位置先得到 16，最终得到 32。最后一笔可按目标类型选择 FIXP 转换或激活。

### 转换、激活与两个辅助输出

以下函数使用已经初始化的输入 Tile；所有输出对象彼此独立，并与输入分离。引用参数由调用者准备，options 借用的参数和辅助输出存活到调用结束。数值结果按有效元素给出，padding 不参与计算。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace options_reductions {
using A = CubeTileM16<float, 16, 16, BankDistribution::Contiguous>;
using B = CubeTileN8<float, 16, 16, BankDistribution::Contiguous>;
using F16 = CubeAccumulatorM16<__half, 16, 16, BankDistribution::Contiguous>;
using HalfRow = VecTileM16<__half, 16, 4, BankDistribution::Contiguous, 16, 1>;
using HalfGroups = VecTileM16<__half, 16, 4, BankDistribution::Contiguous, 16, 2>;
using F32 = CubeAccumulatorM16<float, 16, 16, BankDistribution::Contiguous>;
using FloatRow = VecTileM16<float, 16, 2, BankDistribution::Contiguous, 16, 1>;
using FloatGroups = VecTileM16<float, 16, 2, BankDistribution::Contiguous>;
void fresh(F16 &dst, HalfRow &row, HalfGroups &groups, A &a, B &b) {
  auto options = fixp::f16().relu().row_max(row).group_max<8>(groups).max_abs();
  TMATMUL(dst, a, b, options);
}
void merge(F32 &dst, FloatRow &previous, FloatRow &row,
           FloatGroups &groups, A &a, B &b) {
  auto options = fixp::keep_acc().row_max(previous, row)
                                .group_max<8>(groups).max_abs();
  TMATMUL(dst, a, b, options);
}
void compile_time_attr(F16 &dst, A &a, B &b) {
  TMATMUL<FixpAttr::f16(FixpReluMode::Relu)>(dst, a, b);
}
}
```

取 A 偶数行全部为 +1、奇数行全部为 −1；B 前 8 列全部为 1、后 8 列全部为 2。乘积结果偶数行为 `[16×8,32×8]`，奇数行为 `[−16×8,−32×8]`，其中 `v×8` 表示连续 8 个值 v。

`fresh` 在 FP16 转换与 ReLU 后，偶数行保持 16/32，奇数行变为 0；RowMax 分别为 32/0，GroupMax 分别为 `[16,32]` / `[0,0]`。`compile_time_attr` 的 D 与 `fresh` 相同。`merge` 保留 FP32 的有符号 D；若 previous 每行为 40，max_abs 下新的 RowMax 每行为 40，GroupMax 每行均为 `[16,32]`。previous 为输入，row 为新输出。

主输出 F16/F32 容量分别为 512 B/1024 B。四种辅助载体均为 128 B：HalfRow/FloatRow 仅 1 列有效，HalfGroups/FloatGroups 有 2 列有效，与 GroupN=8、N=16 对应。输出绑定顺序为 D、row、groups。

### 无参数转换 builder

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace options_conversion {
using A = CubeTileM16<__half, 16, 16, BankDistribution::Contiguous>;
using B = CubeTileN8<__half, 16, 8, BankDistribution::Contiguous>;
using F32 = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous>;
using BF16 = CubeAccumulatorM16<__bf16, 16, 8, BankDistribution::Contiguous>;
void preserve(F32 &dst, A &a, B &b) {
  TMATMUL(dst, a, b, fixp::convert());
}
void to_bf16(BF16 &dst, A &a, B &b) {
  TMATMUL(dst, a, b, fixp::bf16());
}
}
```

A/B 有效元素全部为 1 时，两种结果均为精确的 16；F32 容量 512 B，BF16 容量 256 B。`convert()` 的默认 Mode 为 None，保持 FP32 累加类型；`bf16()` 选择 BF16 目标编码。FP16 转换的完整调用见上面的 `fresh`，显式 `convert<F322F16>()` 见[两步累加](../options.md#cscaleraw_acc-与-acc_hint-的两步累加)。

### 标量与向量量化参数

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace options_quantization {
using A = CubeTileM16<float, 16, 16, BankDistribution::Contiguous>;
using B = CubeTileN8<float, 16, 8, BankDistribution::Contiguous>;
using S8 = CubeAccumulatorM16<int8_t, 16, 8, BankDistribution::Contiguous>;
using Params = CubeTileN8<uint64_t, 2, 8, BankDistribution::Contiguous, 1, 8>;
constexpr uint64_t descriptor = (uint64_t{128 << 10} << 13) |
                                 (uint64_t{3} << 37);
void scalar_quant(S8 &dst, A &a, B &b) {
  auto options = fixp::scalar<FixpPreQuantMode::QF322S8Pre>(descriptor);
  TMATMUL(dst, a, b, options);
}
void vector_quant(S8 &dst, A &a, B &b, Params &parameter) {
  auto options = fixp::vector<FixpPreQuantMode::VQF322S8Pre>(parameter);
  TMATMUL(dst, a, b, options);
}
void short_scalar(S8 &dst, A &a, B &b) {
  TMATMUL(dst, a, b, fixp::s8(descriptor));
}
void short_vector(S8 &dst, A &a, B &b, Params &parameter) {
  TMATMUL(dst, a, b, fixp::s8(parameter));
}
}
```

A/B 全部为 1 时 acc=16。descriptor 的 scale=2、offset=3；parameter 的 8 个有效 U64 元素均存该 descriptor。四个函数均得到 S8 的 35。Params 物理 2×8=128 B，有效 1×8；S8 输出 16×8=128 B。量化参数由调用者按 U64 载体准备，保留位为零。

### LReLU 与 PReLU

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace options_slopes {
using A = CubeTileM16<float, 16, 16, BankDistribution::Contiguous>;
using B = CubeTileN8<float, 16, 8, BankDistribution::Contiguous>;
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous>;
using Slopes = CubeTileN8<uint64_t, 2, 8, BankDistribution::Contiguous, 1, 8>;
void scalar_slope(D &dst, A &a, B &b) {
  TMATMUL(dst, a, b, fixp::keep_acc().lrelu(uint64_t{126 << 10}));
}
void vector_slope(D &dst, A &a, B &b, Slopes &slopes) {
  TMATMUL(dst, a, b, fixp::keep_acc().prelu(slopes));
}
}
```

A 全为 −1、B 全为 1，累加值为 −16；FP19 的 `126<<10` 表示 0.5。slopes 的每个有效 U64 元素低 19 位存该编码，高位为零。两个函数的 D 均为 −8；Slopes 使用 N8 的 128 B 参数载体。

### Shared 输入的转置

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace options_shared_transpose {
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous, DYNAMIC, 8>;
using A = SharedTile<SharedMatrixLeft<__half, 64, 32, BankDistribution::Contiguous, 35, 20>>;
using B = SharedTile<SharedMatrixRight<__half, 64, 8, BankDistribution::Contiguous, 35, 8>>;
void ordinary(D &dst, A &a, B &b) {
  auto options = fixp::keep_acc().transpose_a().transpose_b();
  TMATMUL(dst, a, b, options);
}
}
```

两侧 primary 均按转置后的存储轴准备：A 有效 K×groupM=35×20，B 有效 K×N=35×8；运算仍为 20×35 乘 35×8。所有 Shared 输入已经发布；D 的 20 个有效行按 Bank 分布为 16/4/0/0，零行 Bank 无结果可读。primary 全部为 1；`ordinary` 每个有效结果为 35。

完整的转换、RowMax/GroupMax、CScale、raw_acc、acc_hint、量化和转置函数见 [Options 组合示例](../options.md#完整组合示例)。
