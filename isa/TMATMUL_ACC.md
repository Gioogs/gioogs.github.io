---
---
# TMATMUL_ACC

计算显式累加输入 C 与 A×B 之和，经所选后处理产生独立输出 D。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TMATMUL_ACC](../figures/TMATMUL_ACC.svg)

## 数学语义

TMATMUL 计算 A[M,K]×B[K,N]。对于逻辑形状为 M×K 的 A 和 K×N 的 B，输出 D 为 M×N，每个输出元素沿 K 维累加乘积。计算显式累加输入 C 与 A×B 之和，经所选后处理产生独立输出 D。未启用 CScale 时：

```text
acc[r,n] = C[r,n] + sum(A[r,k] * B[k,n], k = 0..K-1)
D = selected_postprocess(acc)
```

默认后处理保持 accumulator 类型。不读取旧 D；C 是显式输入 Tile。函数返回 void，D 是新结果；options 还可能指定 RowMax/GroupMax 辅助输出。有效输出为 M×N。

逻辑 K 按索引递增累加，每项执行一次融合乘加，并舍入到声明的物理累加类型。普通浮点输入使用 FP32 累加，有符号和无符号整数分别使用 S32、U32。基础操作从零开始，ACC 从显式 C 开始；点积完成后按 Options 执行逐元素后处理、最终 D 类型的辅助规约，再一起发布输出与状态。不读取旧结果；输出 [padding](../terms.md#常用术语) 不属于数学结果。浮点异常值、渐进下溢和编码规则见[数值参考](../numerics.md)。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。无 options 重载使用 Attr；需额外后处理操作数时选择 options 重载。带 groupM 重载用于 Local-A/Shared-B 的核级行分配。

```cpp
template <FixpAttr Attr = FixpAttr{}, typename tile_shape_d,
          typename tile_shape_c, typename tile_shape_a,
          typename tile_shape_b>
  requires(SameMatrixStorage<tile_shape_a, tile_shape_b>)
void TMATMUL_ACC(tile_shape_d &d, tile_shape_c &c,
                 tile_shape_a &a, tile_shape_b &b);

template <FixpAttr Attr = FixpAttr{}, typename tile_shape_d,
          typename tile_shape_c, typename tile_shape_a,
          typename tile_shape_b>
  requires(LocalSharedMatrix<tile_shape_a, tile_shape_b>)
void TMATMUL_ACC(tile_shape_d &d, tile_shape_c &c,
                 tile_shape_a &a, tile_shape_b &b, size_t groupM);

template <typename tile_shape_d, typename tile_shape_c,
          typename tile_shape_a, typename tile_shape_b, typename Options>
  requires(SameMatrixStorage<tile_shape_a, tile_shape_b>)
void TMATMUL_ACC(tile_shape_d &d, tile_shape_c &c,
                 tile_shape_a &a, tile_shape_b &b, const Options &options);

template <typename tile_shape_d, typename tile_shape_c,
          typename tile_shape_a, typename tile_shape_b, typename Options>
  requires(LocalSharedMatrix<tile_shape_a, tile_shape_b>)
void TMATMUL_ACC(tile_shape_d &d, tile_shape_c &c,
                 tile_shape_a &a, tile_shape_b &b, const Options &options,
                 size_t groupM);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `Attr` | 不需额外 operand 的 FixpAttr 后处理配置 | `FixpAttr{}` |
| `tile_shape_d` | `d` 的类型，Local 或 Shared 矩阵 Tile | 由实参推导 |
| `tile_shape_c` | `c` 的类型，Local 或 Shared 矩阵 Tile | 由实参推导 |
| `tile_shape_a` | `a` 的类型，Local 或 Shared 矩阵 Tile（Left 输入） | 由实参推导 |
| `tile_shape_b` | `b` 的类型，Local 或 Shared 矩阵 Tile（Right 输入） | 由实参推导 |
| `Options` | 后处理与累加选项类型 | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `d` | out | M×N 结果；后处理决定 dtype | 必填 |
| `c` | in | M×N 累加值，dtype 必须为 AccType | 必填 |
| `a` | in | Left 矩阵；Local 为 M×K，Shared 为核级矩阵 | 必填 |
| `b` | in | Right 矩阵；Local 逻辑 K×N，Shared 形状见[布局表](#类型布局与容量) | 必填 |
| `groupM` | in | 核级总有效行数，单位为行，范围 1..128；无 | 必填 |
| `options` | in | 本次计算的转换、激活、CScale、cache hint 和 reduction 配置；参数没有默认值 | 必填 |

表中“必填”适用于包含该参数的重载；按选中重载的参数列表提供实参。

`d` 是输出，不读取旧结果，dtype 由 options 决定；`c` 是输入，AccType、M×N，与 `d` 不同 Tile 索引。K 分片使用已完成 C 输入与独立 D 输出形成累加链；raw_acc 结果为完整可读 Tile。本页各重载按声明接受完整 Left/Right/Acc/Bias/Scale 角色对象，见[三类参数](../operand-roles.md#三类参数)。

| 场景 | 选择 |
| --- | --- |
| Local A + Local B | 四参数形式，或追加 options |
| Shared A + Shared B | 从 Shared A 推导整个核的 M；可追加 options |
| Local A 分片 + Shared B | 显式传 groupM；有 options 时先 options、后 groupM |
| Shared A + Local B | 不支持 |

A/B 可以取同一行内的不同类型，不能跨行混合。

### Options

| 写法 | 效果与条件 |
| --- | --- |
| `fixp::keep_acc()` | 无转换，D 为派生 AccType；不自动设置 raw/cache 控制位 |
| `fixp::keep_acc().raw_acc()` | 请求 raw accumulator D；禁止最终转换、激活和辅助 reduction |
| `fixp::keep_acc().raw_acc().acc_hint()` | 在上项基础上，对显式 C 添加透明缓存提示 |
| `fixp::f16()` / `fixp::bf16()` | 浮点 accumulator 转换到 FP16/BF16，D 必须匹配 |
| `fixp::f16().relu().acc_hint()` | 转换/激活并对 C 给缓存提示；不设置 raw_acc |
| `fixp::keep_acc().cscale(scale)` | 在累加前对 C 做 ISA 定义的逐行指数缩放；需要 FP32 C |

CScale 是 Local U8、CUBE_M32、有效形状 M×1。raw_acc 允许合法 CScale，因为它作用于累加输入；仍禁止最终后处理。编码 q 对应乘数 `2^-q`，0 表示保持 C，1 表示减半，完整参数参考见 [Options](../options.md)。

`raw_acc` 对应 CCTRL[0]；`acc_hint` 对应 CCTRL[1]，后者仅用于 ACC 形式。InternalAcc 是透明缓存：命中与否不能改变结果、D 的分配/发布或生命周期。**raw D 仍是可读的真实 Tile**，可以作为下一次 C，也可以用于合法的其他计算；不存在由调用者另传的“溢出指针”参数。

Options 还支持标量/向量量化、PReLU/LReLU、RowMax/GroupMax。量化模式必须匹配浮点或 S32 accumulator 类；RowMax/GroupMax 归约最终后处理后的 D，结果载体只支持 FP32/FP16/BF16，并按各 Bank 行数分配。完整模式枚举、描述符位域和额外 operand 表见 [Options](../options.md)。

### groupM 与 Bank 的行分布

D 为 Local CUBE，物理 M 布局随 groupM 选择：groupM≤64 时为 M16，每 Bank 物理行块为 16；否则为 M32，每 Bank 物理行块为 32。主结果和已启用的 GroupMax 继承 Local A 的分片边界：下列公式描述 Local A 已按 Contiguous 放置时的输出；使用 Shared A 时结果固定按 Contiguous 分配。第 i 个 Bank 的实际有效行数为：

```text
validM(i) = clamp(groupM - i * rowsPerBank, 0, rowsPerBank)
```

| groupM | 每 Bank 物理行块 | Bank0 | Bank1 | Bank2 | Bank3 |
| --- | --- | --- | --- | --- | --- |
| 20 | 16 | 16 | 4 | 0 | 0 |
| 64 | 16 | 16 | 16 | 16 | 16 |
| 70 | 32 | 32 | 32 | 6 | 0 |

Shared-A 形式的 groupM 从 Shared A 的有效行数推导，C/D 的有效形状按核级总行数描述。Local-A/Shared-B 由显式 groupM 决定 D 的有效行数及其在各 Bank 的分布；物理块大小不要求 C++ 有效维度必须使用静态类型。A/C/D 的容量及输入有效区域须覆盖各 Bank 实际参与的计算区域。显式 groupM 超出 1..128 会触发运行时 trap。不能将 groupM 当作单个 Bank 的行数。

C 与 D 必须绑定不同 Tile 索引；不要写 `TMATMUL_ACC(c,c,a,b)`。后续 K 分片可将上一次真实 D 作为下一次 C。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Left = CubeTileM16<float, 16, 16, BankDistribution::Contiguous>;
using Right = CubeTileN8<float, 16, 8, BankDistribution::Contiguous>;
using Acc = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous>;
using AGM = global_tensor<const float, RowMajor<16, 16>>;
using BGM = global_tensor<const float, RowMajor<16, 8>>;
using CGM = global_tensor<const float, RowMajor<16, 8>>;
using OutputGM = global_tensor<float, RowMajor<16, 8>>;

void two_k_parts(float *out, const float *initial_c,
                 const float *a0, const float *b0,
                 const float *a1, const float *b1) {
  AGM ga0(a0), ga1(a1);
  BGM gb0(b0), gb1(b1);
  CGM gc(initial_c);
  OutputGM gd(out);
  Left x0, x1;
  Right y0, y1;
  Acc c, partial, result;
  TLOAD(c, gc);
  TLOAD(x0, ga0); TLOAD(y0, gb0);
  TMATMUL_ACC(partial, c, x0, y0, fixp::keep_acc().raw_acc());
  TLOAD(x1, ga1); TLOAD(y1, gb1);
  TMATMUL_ACC(result, partial, x1, y1, fixp::keep_acc().acc_hint());
  TSTORE(gd, result);
}
```

初始 C 全为 0、两组 A/B 全为 1 时，16×8 个输出均为 32。C 的 GM 描述为 16×8，不能错误复用 A 的 16×16 描述。`Left`/`Right`/`Acc` 是[Local Tile](../terms.md#常用术语)类型；[TLOAD](TLOAD.md) 与 [TSTORE](TSTORE.md) 用于准备输入与写回结果。

### Local 输入与逐重载调用

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_acc_local {
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous, 16, 8>;
using Row = VecTileM16<float, 16, 2, BankDistribution::Contiguous, 16, 1>;
using A16 = CubeTileM16<__half, 16, 64, BankDistribution::Contiguous, 16, 35>;
using B16 = CubeTileN8<__half, 64, 8, BankDistribution::Contiguous, 35, 8>;

void product(D &by_attr, D &by_options, Row &row, D &c, A16 &a, B16 &b) {
  TMATMUL_ACC(by_attr, c, a, b);
  TMATMUL_ACC(by_options, c, a, b, fixp::keep_acc().row_max(row));
}

}
```

输入的有效 K=35，物理 K=64；有效 M=16、N=8。所有 primary 的有效元素取数值1。C 的有效元素均为2。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options调用额外输出每行最大值row，其物理容量128B、有效M×1；本例各列值相同，因此row等于该行任一D元素。

两个输出的每个有效元素均为35 + 2 = 37。以上为库数学合同的预期；示例的声明选择与数值执行验证分别记录。

| 声明序号 | 本节调用函数 |
| --- | --- |
| 1 | `product` 中的 `by_attr` 调用 |
| 3 | `product` 中的 `by_options` 调用 |

`A16`、`B16`、`D` 分别表达矩阵左输入、矩阵右输入、累加结果，是[Local Tile](../terms.md#常用术语)类型。

### Local A 与 Shared B：显式 groupM

一次调用完成核级 groupM=20 的输出。Bank0/1/2/3 的有效行数依次为 16/4/0/0，物理行块均为 16。调用者构造核级的 D 和 Row，有效形状分别为 20×8 与 20×1，有效行按 Bank 分布；A 使用 `(20, 35)` 构造并覆盖核级行块；C 使用 `(20, 8)` 构造，参与行的初值为2；Shared 输入及其 scale 均须已经发布。Bank2/3 无有效行，D 的对应行号没有可读的有效元素。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_acc_mixed {
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous, DYNAMIC, 8>;
using Row = VecTileM16<float, 16, 2, BankDistribution::Contiguous, DYNAMIC, 1>;
using A16 = CubeTileM16<__half, 16, 64, BankDistribution::Contiguous, DYNAMIC, 35>;
using B16 = SharedTile<SharedMatrixRight<__half, 8, 64, BankDistribution::Contiguous, 8, 35>>;

void product(D &by_attr, D &by_options, Row &row, D &c, A16 &a, B16 &b) {
  TMATMUL_ACC(by_attr, c, a, b, size_t{20});
  TMATMUL_ACC(by_options, c, a, b, fixp::keep_acc().row_max(row), size_t{20});
}

}
```

Shared B 按 N×K 存储，有效8×35、物理8×64；所有 primary 的有效元素取数值1。C 的有效元素均为2。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options调用额外输出每行最大值row，其物理容量128B、有效M×1；本例各列值相同，因此row等于该行任一D元素。

两个输出的每个有效元素均为35 + 2 = 37。以上为库数学合同的预期；示例的声明选择与数值执行验证分别记录。

| 声明序号 | 本节调用函数 |
| --- | --- |
| 2 | `product` 中的 `by_attr` 调用 |
| 4 | `product` 中的 `by_options` 调用 |

### Shared A 与 Shared B：推导 groupM

一次调用完成核级 groupM=20 的输出。Bank0/1/2/3 的有效行数依次为 16/4/0/0，物理行块均为 16。调用者构造核级的 D 和 Row，有效形状分别为 20×8 与 20×1，有效行按 Bank 分布；C 使用 `(20, 8)` 构造，参与行的初值为2；Shared 输入及其 scale 均须已经发布。Bank2/3 无有效行，D 的对应行号没有可读的有效元素。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tmatmul_acc_shared {
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous, DYNAMIC, 8>;
using Row = VecTileM16<float, 16, 2, BankDistribution::Contiguous, DYNAMIC, 1>;
using A16 = SharedTile<SharedMatrixLeft<__half, 32, 64, BankDistribution::Contiguous, 20, 35>>;
using B16 = SharedTile<SharedMatrixRight<__half, 8, 64, BankDistribution::Contiguous, 8, 35>>;

void product(D &by_attr, D &by_options, Row &row, D &c, A16 &a, B16 &b) {
  TMATMUL_ACC(by_attr, c, a, b);
  TMATMUL_ACC(by_options, c, a, b, fixp::keep_acc().row_max(row));
}

}
```

Shared B 按 N×K 存储，有效8×35、物理8×64；Shared A 有效20×35、物理32×64；所有 primary 的有效元素取数值1。C 的有效元素均为2。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options调用额外输出每行最大值row，其物理容量128B、有效M×1；本例各列值相同，因此row等于该行任一D元素。

两个输出的每个有效元素均为35 + 2 = 37。以上为库数学合同的预期；示例的声明选择与数值执行验证分别记录。

| 声明序号 | 本节调用函数 |
| --- | --- |
| 1 | `product` 中的 `by_attr` 调用 |
| 3 | `product` 中的 `by_options` 调用 |

`B16` 为 `SharedTile<SharedMatrixRight<...>>`、`A16` 为 `SharedTile<SharedMatrixLeft<...>>`，表达矩阵角色，见[公共类型与单位](../types.md)。

### 后处理与辅助输出

完整的转换、RowMax/GroupMax、CScale、raw_acc、acc_hint、量化和转置函数见[Options 组合示例](../options.md#完整组合示例)。M32 的尾行和其他 scale 格式见[矩阵边界示例](../matrix-rules.md#更多形状与格式示例)。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

### dtype 配对

| A/B 数值类 | 各自可选 dtype | C 的 AccType | 无转换 D |
| --- | --- | --- | --- |
| 浮点 | FP32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E2M1、E1M2 | FP32 | FP32 |
| 有符号整数 | S16、S8、S4 | S32 | S32 |
| 无符号整数 | U16、U8、U4 | U32 | U32 |

例如 FP16×BF16 配 FP32 C 属于浮点类；S8×U8 不合法。本接口的矩阵输入类型限于上述集合。带 MX scale 的操作是独立 [TMATMUL_MX_ACC](TMATMUL_MX_ACC.md) 接口，不能给本函数随意追加 scale 参数。

| 操作数 | 物理/有效描述 |
| --- | --- |
| Local A | CUBE_M16 或 CUBE_M32，与 D 同 M 布局，逻辑 M×K |
| Local B | CUBE_N8，逻辑 K×N，不允许 TransB |
| Shared A | 非 boxed RowMajor；TransA=0 为 groupM×K，TransA=1 为 K×groupM |
| Shared B | 非 boxed RowMajor；Normal 区（S1–S23）TransB=0 存 [N,K]、TransB=1 存 [K,N]；Right 区（S24–S31）存 [N,K] 且 K 连续，不支持 TransB |
| C/D | Local CUBE_M16/M32，布局相同，有效行列相同；无转换时容量相同 |

A/B 有效 K 必须相同。Local M16 最多 16 行，M32 最多 32 行；N/K 还须可由所选 dtype 的 CELL 物理存储承载。Shared 输入必须已经完成 generation 发布。

- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB；Shared 单对象 128 B～256 KiB。
- packed 低精度类型不能按 C++ 的 `sizeof` 推导逻辑元素数。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `a`、`b` 的数值类 | 可以取同一行内的不同类型，不能跨行混合 |
| `a`、`b` 的元素类型 | 本接口的矩阵输入类型限于[上述集合](#dtype-配对) |
| `a`、`b` 的有效 K | 必须相同 |
| `a`、`b` 的内容 | 所有数学输入先初始化 |
| `c` | M×N 累加值，dtype 必须为 AccType；与 `d` 不同 Tile 索引，不要写 `TMATMUL_ACC(c,c,a,b)` |
| K 分片 | 使用已完成 C 输入与独立 D 输出形成累加链；后续 K 分片可将上一次真实 D 作为下一次 C |
| Local `a` | CUBE_M16 或 CUBE_M32，与 D 同 M 布局；M16 最多 16 行，M32 最多 32 行 |
| Local `b` | CUBE_N8，逻辑 K×N，不允许 TransB |
| Shared `a`、`b` | 非 boxed RowMajor；Shared 输入必须已经完成 generation 发布 |
| `a`、`b` 的存储组合 | Shared TMATMUL 只接受 Local-A/Shared-B 或 Shared-A/Shared-B；Shared A + Local B 不支持 |
| `groupM` | 核级总有效行数 1..128，仅 Local-A/Shared-B 形式；显式 groupM 超出 1..128 会触发运行时 trap。不能将 groupM 当作单个 Bank 的行数 |
| 行分布 | D 的有效行按 Bank 行块分布；零行 Bank 没有可读的有效元素 |
| 容量 | A/C/D 的容量及输入有效区域须覆盖各 Bank 实际参与的计算区域 |
| `d` | 不读取旧结果；各输出与数学输入、另一个输出分配独立对象 |
| `options` 借用的对象 | 可借用参数及辅助输出，必须存活到调用结束 |
| 必须拒绝的调用 | K 不匹配、非法角色/存储组合、dtype 类冲突、后处理与输出 dtype 不匹配 |
| 检查方式 | 编译期可判定的 dtype 类、K、布局和 options 冲突由模板检查拒绝；运行时有效维度按本次计算合同校验。运行时地址/Shared 发布错误不统一表现为 C++ 异常 |

本接口同时遵守[Matrix 公共规则](../matrix-rules.md)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
