---
---
# TPERMUTE

按局部字节表索引，从两个 CUBE 输入选择字节组成输出。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TPERMUTE](../figures/TPERMUTE.svg)

## 数学语义

每个 CUBE 行片中的表独立：M32 的每源表宽为 4 字节，索引 0..3 选 src0、4..7 选 src1；M16 每源为 8 字节，0..7 选 src0、8..15 选 src1。索引有效列数按每个目标元素的字节数扩展；例如 M16 U32 16×32 数据对应 U8 16×128 索引。目标有效维度为正，按本次操作的维度绑定确定，越界索引在发布前拒绝。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename A, typename B, typename I>
void TPERMUTE(D &&dst, A &&src0, B &&src1, I &&indices);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `A` | `src0` 的类型，Local Tile，数值载体；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `B` | `src1` 的类型，Local Tile，数值载体；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `I` | `indices` 的类型，Local Tile，U8 字节索引；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | in | 第一数值输入 | 必填 |
| `src1` | in | 第二数值输入 | 必填 |
| `indices` | in | 逐字节局部表索引 | 必填 |

D/A/B 为同 dtype、几何和布局的数值载体，I 为 U8 字节索引。dst(out) 从 src0/src1(in) 按 indices(in) 为每个有效目标字节选值。四者必须同为 CUBE_M16 或 CUBE_M32；源可互相 alias，indices 不得与数值源 alias。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = VecTileM16<uint32_t, 16, 32, BankDistribution::Continuous>;
using I = VecTileM16<uint8_t, 16, 128, BankDistribution::Continuous>;
void example(V &dst, V &a, V &b, I &indices) {
  TPERMUTE(dst, a, b, indices);
}
```

a/b/indices 已定义，indices 与数值源不 alias，dst 独立。 indices 全为 0 时，每个输出字节取对应行片中 a 的局部表第 0 字节。

`V`、`I` 是 [M16 CUBE Tile](../terms.md#常用术语)别名。

### 边界核对

M16索引8选择src1第0字节，索引16越界；M32索引4选src1第0字节，8越界。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 载体 | 数据域 | 布局 |
| --- | --- | --- |
| 数值源与目标 | 该布局已分配的 4/8/16/32 位数值类型，M32 另含 FP64/S64/U64；packed 元素按 raw 字节/word 参与，目标 dtype 保持 | [CUBE_M16/M32](../layout-rules.md#tpermute) |
| indices | U8 字节索引 | 同上，四者必须同为 CUBE_M16 或 CUBE_M32 |

- 索引有效列数按每个目标元素的字节数扩展；例如 M16 U32 16×32 数据对应 U8 16×128 索引。
- 物理有效区域外使用 Null padding，其值保持未定义；只将本次有效输出作为已定义输入使用。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst`、`src0`、`src1`、`indices` | 四者必须同为 CUBE_M16 或 CUBE_M32；D/A/B 同 dtype、几何和布局 |
| `indices` 索引值 | 越界索引在发布前拒绝 |
| alias | 源可互相 alias，indices 不得与数值源 alias |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Layout 公共规则](../layout-rules.md#tpermute)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
