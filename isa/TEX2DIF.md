---
---
# TEX2DIF

逐元素计算 `dst[r,c] = 2^(src0[r,c]-src1[r,c])`，减法顺序固定为第一个源减第二个源，不读取旧 `dst`。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TEX2DIF](../figures/TEX2DIF.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = 2^(src0[r,c] - src1[r,c])
```

减法顺序固定为第一个源减第二个源。不读取旧 `dst`，不自动广播。

源运算类型在 BSTART 指定，目标类型在 B.DATR 指定，支持扩宽。该操作的行/列广播版本另见[广播](../broadcast-rules.md)。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename A, typename B>
void TEX2DIF(D &&dst, A &&src0, B &&src1);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数)，元素类型按配对表 | 由实参推导 |
| `A` | `src0` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `B` | `src1` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

D/A/B 分别是输出/左输入/右输入的计算视图；dst 为 out，src0/1 为 in，无默认参数。两个源使用相同的源运算类型；省略 `B.DATR` 或选 DTYPE_NONE 时目标继承源类型。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，Local Tile；有效形状与 src0 相同，可为扩宽的 FP32 | 必填 |
| `src0` | in | 第一数值输入，被减数 | 必填 |
| `src1` | in | 第二数值输入，减数，运算类型与 src0 一致 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 2, 2, BankDistribution::Contiguous>;
void example(V &dst, V &src0, V &src1) {
  TEX2DIF(dst, src0, src1);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src0 为 [5, 2]、src1 为 [2, 5] 时，dst 为 [8, 0.125]，可核对减法顺序。

`V` 是元素为 float、形状 2×2 的 [Tile](../terms.md#常用术语)。

### 边界核对

先计算差值，再计算以 2 为底的指数；两步都在目标类型中按默认模式舍入；源类型较窄时，先将两个输入精确拓宽到 FP32。FP64 拒绝。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| （源运算类型，目标类型）配对 | 布局 |
| --- | --- |
| FP16→FP16、FP16→FP32、BF16→BF16、BF16→FP32、FP32→FP32 | Local RowMajor 或 CUBE_M16/M32；输入输出布局及逻辑有效形状相同 |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](../elementwise-rules.md#readerwriter-与别名)。
- 两个输入使用相同的源运算类型；每个源可使用等位宽的非打包载体。
- 源计算视图的操作类型与 backing 类型可通过等宽 [reinterpret_tile](../types.md#reinterpret_tile) 显式关联，须满足非 packed 及架构 carrier 兼容条件。
- 物理容量按各自 dtype 推导。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1` | 两个源的分片容量、有效行数、全局起始行及列坐标逐片匹配；模式可以不同，结果继承主源的模式 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 同名源/目标 | 普通同名源/目标按操作前快照计算 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](../elementwise-rules.md#readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
