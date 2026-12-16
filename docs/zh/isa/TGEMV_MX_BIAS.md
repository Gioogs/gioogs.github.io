# TGEMV_MX_BIAS

以零为初值累加按组缩放后的乘积，在 K 累加完成后加上按列广播的 bias，再执行 options 选定的后处理。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TGEMV_MX_BIAS)）。

## 指令示意图

![TGEMV_MX_BIAS](../../figures/TGEMV_MX_BIAS.svg)

## 数学语义

TGEMV 参数先写 mtx 后写 vec，但数学运算是 **vec[1,K]×mtx[K,N]**，D 为 1×N。输入顺序按声明中的 mtx、vec 传入。以零为初值累加按组缩放后的乘积，在 K 累加完成后加上按列广播的 bias，再执行 options 选定的后处理；有效输出为 1×N，mtx 为 Right，vec 为 Left。

逻辑 K 按索引递增累加，每项执行一次融合乘加，并舍入到声明的物理累加类型。MX 先解码每侧的 scale 并缩放对应逻辑输入，再执行 FP32 融合乘加。E8M0 的 0xff 使对应乘积项及累加结果成为 canonical NaN。HiF4 使用 U32 scale 和 64 元素分组条款；GEMV 另按其类型域排除 HiF4X2。BIAS 在完整点积结束后按结果类型相加。偏置在K维乘积累加完成后通过MatrixBiasResult加入，浮点舍入顺序按这一顺序执行。点积完成后按 Options 执行逐元素后处理、最终 D 类型的辅助规约，再一起发布输出与状态。不读取旧结果；输出 [padding](../README.md#公共概念) 不属于数学结果。GEMV 仅 Local，Left 的有效行数为 1；不支持 Shared、transpose 或 CScale。浮点异常值、渐进下溢和编码规则见接口规范的[数值参考](https://linxisa.github.io/PTO-C/#Numerics--数值舍入与编码参考)。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。无 options 重载使用 Attr；需额外后处理操作数时选择 options 重载。MX 的 scale 参数按输入 dtype 选择，见接口规范的 [MX scale](https://linxisa.github.io/PTO-C/#MatrixRules--mx-scale)。

```cpp
template <FixpAttr Attr = FixpAttr{}, typename tile_shape_d,
          typename tile_shape_mtx, typename tile_shape_smtx,
          typename tile_shape_vec, typename tile_shape_svec,
          typename tile_shape_bias>
  requires(mx_scale_mask_v<tile_shape_vec, tile_shape_mtx> == 3)
void TGEMV_MX_BIAS(tile_shape_d &d, tile_shape_mtx &mtx, tile_shape_smtx &smtx,
                  tile_shape_vec &vec, tile_shape_svec &svec,
                  tile_shape_bias &bias);

template <int ScaleMask = 3, typename tile_shape_d, typename tile_shape_mtx,
          typename tile_shape_smtx, typename tile_shape_vec,
          typename tile_shape_svec, typename tile_shape_bias,
          typename Options>
  requires(mx_scale_mask_v<tile_shape_vec, tile_shape_mtx> == ScaleMask)
void TGEMV_MX_BIAS(tile_shape_d &d, tile_shape_mtx &mtx, tile_shape_smtx &smtx,
                  tile_shape_vec &vec, tile_shape_svec &svec,
                  tile_shape_bias &bias,
                   const Options &options);

template <typename D, typename Mtx, typename Vec, typename Bias,
          typename Options>
  requires(tile_role_v<Mtx> == Location::Right &&
           tile_role_v<Vec> == Location::Left &&
           mx_scale_mask_v<Vec, Mtx> == 0)
void TGEMV_MX_BIAS(D &d, Mtx &mtx, Vec &vec, Bias &bias,
                                     const Options &options);

template <typename D, typename Mtx, typename Vec, typename ScaleVec,
          typename Bias, typename Options>
  requires(tile_role_v<Mtx> == Location::Right &&
           tile_role_v<Vec> == Location::Left &&
           mx_scale_mask_v<Vec, Mtx> == 1)
void TGEMV_MX_BIAS(D &d, Mtx &mtx, Vec &vec,
                                     ScaleVec &scale_vec, Bias &bias,
                                     const Options &options);

template <typename D, typename Mtx, typename ScaleMtx, typename Vec,
          typename Bias, typename Options>
  requires(tile_role_v<Mtx> == Location::Right &&
           tile_role_v<Vec> == Location::Left &&
           mx_scale_mask_v<Vec, Mtx> == 2)
void TGEMV_MX_BIAS(D &d, Mtx &mtx, ScaleMtx &scale_mtx,
                                     Vec &vec, Bias &bias,
                                     const Options &options);

template <FixpAttr Attr = FixpAttr{}, typename D, typename Mtx,
          typename Vec, typename Bias>
  requires(tile_role_v<Mtx> == Location::Right &&
           tile_role_v<Vec> == Location::Left &&
           mx_scale_mask_v<Vec, Mtx> == 0)
void TGEMV_MX_BIAS(D &d, Mtx &mtx, Vec &vec, Bias &bias);

template <FixpAttr Attr = FixpAttr{}, typename D, typename Mtx,
          typename Vec, typename ScaleVec, typename Bias>
  requires(tile_role_v<Mtx> == Location::Right &&
           tile_role_v<Vec> == Location::Left &&
           mx_scale_mask_v<Vec, Mtx> == 1)
void TGEMV_MX_BIAS(D &d, Mtx &mtx, Vec &vec,
                                     ScaleVec &scale_vec, Bias &bias);

template <FixpAttr Attr = FixpAttr{}, typename D, typename Mtx,
          typename ScaleMtx, typename Vec, typename Bias>
  requires(tile_role_v<Mtx> == Location::Right &&
           tile_role_v<Vec> == Location::Left &&
           mx_scale_mask_v<Vec, Mtx> == 2)
void TGEMV_MX_BIAS(D &d, Mtx &mtx, ScaleMtx &scale_mtx,
                                     Vec &vec, Bias &bias);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `Attr` | 不需额外 operand 的 FixpAttr 后处理配置 | `FixpAttr{}` |
| `tile_shape_d` | `d` 的类型，Local 矩阵 Tile | 由实参推导 |
| `tile_shape_mtx` | `mtx` 的类型，Local 矩阵 Tile（Right 输入） | 由实参推导 |
| `tile_shape_smtx` | Attr 形式为完整 scale Tile；Options 形式按 ScaleMask 使用完整 scale Tile 或 NoOperand | 由实参推导 |
| `tile_shape_vec` | `vec` 的类型，Local 矩阵 Tile（Left 输入） | 由实参推导 |
| `tile_shape_svec` | Attr 形式为完整 scale Tile；Options 形式按 ScaleMask 使用完整 scale Tile 或 NoOperand | 由实参推导 |
| `tile_shape_bias` | `bias` 的类型，Local 矩阵 Tile | 由实参推导 |
| `ScaleMask` | MX scale 存在位；bit0 为 A/vec，bit1 为 B/mtx | `3` |
| `Options` | 后处理与累加选项类型 | 由实参推导 |
| `D` | `d` 的类型，Local 矩阵 Tile | 由实参推导 |
| `Mtx` | `mtx` 的类型，Local 矩阵 Tile（Right 输入） | 由实参推导 |
| `Vec` | `vec` 的类型，Local 矩阵 Tile（Left 输入） | 由实参推导 |
| `Bias` | `bias` 的类型，Local 矩阵 Tile | 由实参推导 |
| `ScaleVec` | `scale_vec` 的类型，Local scale Tile | 由实参推导 |
| `ScaleMtx` | `scale_mtx` 的类型，Local scale Tile | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `d` | out | 新结果输出 | 必填 |
| `mtx` | in | Right 矩阵输入，逻辑 K×N | 必填 |
| `smtx` | in | mtx 的分组 scale | 必填 |
| `vec` | in | Left 向量输入，逻辑 1×K | 必填 |
| `svec` | in | vec 的分组 scale | 必填 |
| `bias` | in | 按列广播的 Bias 输入 | 必填 |
| `options` | in | 后处理及累加选项，字段见 Options | 必填 |
| `scale_vec` | in | vec 的分组 scale | 必填 |
| `scale_mtx` | in | mtx 的分组 scale | 必填 |

表中“必填”适用于包含该参数的重载；按选中重载的参数列表提供实参。

Attr 完整参数形式要求两个 scale 均存在（ScaleMask=3）。Options 完整参数形式中，ScaleMask 的 bit0 对应 A/vec，bit1 对应 B/mtx；置位的槽传完整 scale Tile，清零的槽传 `NoOperand`。便利重载省略缺失的 scale 参数。实际 scale 为 Local Tile，与对应 primary 配对。具体类型、形状和掩码组合见接口规范的 [MX 重载约束](https://linxisa.github.io/PTO-C/#MatrixRules--mx-重载约束)。

`d` 是输出，不读取旧结果，dtype 由 options 决定；`bias` 为 Local CUBE_N8，逻辑 1×N，沿 M 广播，不能传完整 C 代替。K 分片使用已完成 C 输入与独立 D 输出形成累加链，对应 [TGEMV_MX_ACC](TGEMV_MX_ACC.md)；raw_acc 结果为完整可读 Tile。本页各重载按声明接受完整 Left/Right/Acc/Bias/Scale 角色对象，见接口规范的[三类参数](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数)。

## 示例

### Local 输入与逐重载调用

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace tgemv_mx_bias_local {
using D = CubeAccumulatorM16<float, 16, 8, 1, 8>;
using Row = VecTileM16<float, 16, 2, 1, 1>;
using Bias = CubeBias<float, 8>;
using A16 = CubeTileM16<__half, 16, 64, 1, 35>;
using B16 = CubeTileN8<__half, 64, 8, 35, 8>;
using A8 = CubeTileM16<__fp8_e4m3, 16, 64, 1, 35>;
using B8 = CubeTileN8<__fp8_e4m3, 64, 8, 35, 8>;
using SA = VecTileM32<__fp8_e8m0, 32, 4, 1, 2>;
using SB = VecTileM32<__fp8_e8m0, 32, 4, 8, 2>;

void scale0(D &by_attr, D &by_options, Row &row, A16 &a, B16 &b, Bias &bias) {
  TGEMV_MX_BIAS(by_attr, b, a, bias);
  TGEMV_MX_BIAS(by_options, b, a, bias, fixp::keep_acc().row_max(row));
}

void scale1(D &by_attr, D &by_options, Row &row, A8 &a, SA &sa, B16 &b, Bias &bias) {
  TGEMV_MX_BIAS(by_attr, b, a, sa, bias);
  TGEMV_MX_BIAS(by_options, b, a, sa, bias, fixp::keep_acc().row_max(row));
}

void scale2(D &by_attr, D &by_options, Row &row, A16 &a, B8 &b, SB &sb, Bias &bias) {
  TGEMV_MX_BIAS(by_attr, b, sb, a, bias);
  TGEMV_MX_BIAS(by_options, b, sb, a, bias, fixp::keep_acc().row_max(row));
}

void scale3(D &by_attr, D &by_options, Row &row, A8 &a, SA &sa, B8 &b, SB &sb, Bias &bias) {
  TGEMV_MX_BIAS(by_attr, b, sb, a, sa, bias);
  TGEMV_MX_BIAS(by_options, b, sb, a, sa, bias, fixp::keep_acc().row_max(row));
}

void explicit_slots0(D &dst, A16 &a, B16 &b, Bias &bias) {
  NoOperand absent;
  TGEMV_MX_BIAS<0>(dst, b, absent, a, absent, bias, fixp::keep_acc());
}

void explicit_slots1(D &dst, A8 &a, SA &sa, B16 &b, Bias &bias) {
  NoOperand absent;
  TGEMV_MX_BIAS<1>(dst, b, absent, a, sa, bias, fixp::keep_acc());
}

void explicit_slots2(D &dst, A16 &a, B8 &b, SB &sb, Bias &bias) {
  NoOperand absent;
  TGEMV_MX_BIAS<2>(dst, b, sb, a, absent, bias, fixp::keep_acc());
}

}
```

输入的有效 K=35，物理 K=64；有效 M=1、N=8。所有 primary 的有效元素取数值1。每侧需要 scale 时，第0组用 E8M0 `0x7f`（1），第1组用 `0x80`（2）。两组分别覆盖 k=0..31 和 k=32..34。Local SA/SB物理形状均为32×4=128B，分别有M×2和8×2元素有效。bias 的8个有效元素均为2，乘积和完成后加入。所有输入已经定义；各输出与数学输入、另一个输出分配独立对象。Options调用额外输出每行最大值row，其物理容量128B、有效M×1；本例各列值相同，因此row等于该行任一D元素。

| 函数 | scale 存在位 | 每个有效输出的数学预期 |
| --- | ---: | --- |
| `scale0` | 0 | 32 + 3 × 1 + 2 = 37 |
| `scale1` | 1 | 32 + 3 × 2 + 2 = 40 |
| `scale2` | 2 | 32 + 3 × 2 + 2 = 40 |
| `scale3` | 3 | 32 + 3 × 4 + 2 = 46 |

`explicit_slots0/1/2` 使用同一组输入，结果分别与 `scale0/1/2` 相同；完整 Options 重载显式提供 `NoOperand` 占位。结果按接口规范的[矩阵数值规则](https://linxisa.github.io/PTO-C/#MatrixRules--数值规则)计算。

| 声明序号 | 本节调用函数 |
| --- | --- |
| 6 | `scale0` 中的 `by_attr` 调用 |
| 3 | `scale0` 中的 `by_options` 调用 |
| 7 | `scale1` 中的 `by_attr` 调用 |
| 4 | `scale1` 中的 `by_options` 调用 |
| 8 | `scale2` 中的 `by_attr` 调用 |
| 5 | `scale2` 中的 `by_options` 调用 |
| 1 | `scale3` 中的 `by_attr` 调用 |
| 2 | `scale3` 中的 `by_options` 调用 |

`A16`/`A8` 为 vec（Left）、`B16`/`B8` 为 mtx（Right）、`D` 为累加结果、`SA`/`SB` 为 scale 载体，是[Local Tile](../README.md#公共概念)类型。

### 后处理与辅助输出

完整的转换、RowMax/GroupMax、CScale、raw_acc、acc_hint、量化和转置函数见接口规范的[Options 组合示例](https://linxisa.github.io/PTO-C/#Options--完整组合示例)。M32 的协作尾行和其他 scale 格式见接口规范的[矩阵边界示例](https://linxisa.github.io/PTO-C/#MatrixRules--更多形状与格式示例)。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 操作数 | 物理/有效描述 |
| --- | --- |
| `vec`（Left） | Local CUBE_M16 或 CUBE_M32，与 D 同 M 布局，有效行数为 1，逻辑 1×K |
| `mtx`（Right） | Local CUBE_N8，逻辑 K×N |
| `bias` | Local CUBE_N8，逻辑 1×N，dtype 为累加类型 |
| `d` | Local，与 `vec` 同 M 布局，逻辑 1×N |
| vec 侧 scale | Local CUBE_M32，有效形状 1×G_A |
| mtx 侧 scale | Local CUBE_M32，有效形状 N×G_B |

- MX 的 FP16/BF16 路径不带 scale；E4M3/E5M2/E2M1X2/E1M2X2 需要 E8M0 scale，每 32 个 K 元素一组。两侧独立计算 G=ceil(K/group_size)，尾组合法。
- 需要 Local scale 时，该 scale 的 M/N 主维度须不超过 32；GEMV 另按其类型域排除 HiF4X2。
- E8M0 一个 CELL 为 32×4，U32 为 32×1；先重复 K-group，再重复行/N 块。B scale 的语义索引是 [g,n]，物理索引是 [n,g]。
- 普通矩阵的浮点输入产生 FP32 累加；有符号输入产生 S32，无符号输入产生 U32。完整 dtype 配对见接口规范的 [TMATMUL_ACC dtype 配对](https://linxisa.github.io/PTO-C/#TMATMUL_ACC--dtype-配对)。
- A/B 可以取同一行内的不同类型，不能跨行混合；S8×U8 不合法。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `mtx`、`vec` 的数值类 | 可以取同一行内的不同类型，不能跨行混合 |
| `mtx`、`vec` 的元素类型 | 本接口的矩阵输入类型限于 dtype 配对集合与 MX 类型域；GEMV 排除 HiF4X2 |
| `mtx`、`vec` 的有效 K | 必须相同 |
| `mtx`、`vec` 的内容 | 所有数学输入先初始化 |
| `bias` | Local CUBE_N8，逻辑 1×N，dtype 为累加类型；沿 M 广播，不能传完整 C 代替 |
| MX 查询 | `mx_scale_mask_v<Vec, Mtx>` 为编译期类型查询；GEMV 查询顺序为 `<Vec, Mtx>`，任一侧类型不在 MX 域时返回 -1 |
| ScaleMask | 完整 Options 形式的 ScaleMask 必须与类型一致；缺省 3 仅适合两侧均需 scale 的情况 |
| scale 槽 | 置位的槽传完整 scale Tile，清零的槽传 `NoOperand`；无 scale、仅 A scale、仅 B scale 的公开重载用于符合 dtype 的组合，不能为了省参数删除必要 scale |
| 实际 scale | Local Tile，与对应 primary 配对；dtype、布局、存储配对和形状在重载匹配后继续校验 |
| 存储 | GEMV 仅 Local，Left 的有效行数为 1；不支持 Shared、transpose 或 CScale |
| `d` | 不读取旧结果；各输出与数学输入、另一个输出分配独立对象 |
| `options` 借用的对象 | 可借用参数及辅助输出，必须存活到调用结束 |
| 必须拒绝的调用 | K 不匹配、非法角色/存储组合、dtype 类冲突、缺失 scale、scale 形状错误、后处理与输出 dtype 不匹配 |
| 检查方式 | 编译期可判定的 dtype 类、K、布局和 options 冲突由模板检查拒绝；运行时有效维度按本次计算合同校验。运行时地址/Shared 发布错误不统一表现为 C++ 异常 |

本接口同时遵守[Matrix 公共规则](https://linxisa.github.io/PTO-C/#MatrixRules)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
