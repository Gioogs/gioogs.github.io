---
---
# TEXPDIF

逐元素计算 `dst[r,c] = exp(src0[r,c]-src1[r,c])`，不读取旧 `dst`。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TEXPDIF](../figures/TEXPDIF.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = exp(src0[r,c]-src1[r,c])
```

不读取旧 `dst`，不自动广播。

该操作可用于 softmax 的减最大值步骤，行广播版本另见[广播](../broadcast-rules.md)。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename A, typename B>
void TEXPDIF(D &&dst, A &&src0, B &&src1);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `A` | `src0` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `B` | `src1` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

D/A/B 分别是输出/左输入/右输入的计算视图；dst 为 out，src0/1 为 in，无默认参数。输入输出布局及逻辑有效形状相同。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | in | 第一数值输入 | 必填 |
| `src1` | in | 第二数值输入 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous>;
void example(V &dst, V &src0, V &src1) {
  TEXPDIF(dst, src0, src1);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 两输入均全为 2 时，输出全为 1。

`V` 是元素为 float、形状 32×32 的 [Tile](../terms.md#常用术语)。

### 边界核对

FP16 两源均为2，FP32目标得到1；两源布局和有效形状一致，各自按dtype分配容量。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 源操作类型 → 目标类型 | 布局 |
| --- | --- |
| FP64→FP64、FP32→FP32、FP16→FP16、BF16→BF16；FP16→FP32、BF16→FP32（实现待验证） | Local RowMajor、CUBE_M16 或 CUBE_M32；FP64 使用 RowMajor 或 M32；输入输出布局及逻辑有效形状相同 |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](../elementwise-rules.md#readerwriter-与别名)。
- 两个输入使用相同的操作类型。
- 混合精度形式先将两个输入精确扩展到 FP32，再执行 FP32 减法和指数。
- 物理容量按各自 dtype 推导。
- 源计算视图的操作类型与 backing 类型可通过等宽 [reinterpret_tile](../types.md#reinterpret_tile) 显式关联，须满足非 packed 及架构 carrier 兼容条件。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 同名或重复的源 | 同一调用重复使用一个已定义源合法。普通目标与源同名时执行 read-old/write-new |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](../elementwise-rules.md#readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
