---
---
# TGATHER

计算 `dst[r,c] = src[off[r,c],c]`；off 的单位是 Local 逻辑行号。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TGATHER](../figures/TGATHER.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = src[off[r,c], c]
```

D/S 是数值载体，I 是行索引载体。dst(out) 接收 `src[off[r,c],c]`；src(in) 持久不变；off(in) 的单位是**逻辑行号**。没有 stride、标量偏移或默认参数。dst/off 有效形状相同，src 的有效列数至少覆盖 dst；索引必须非负且小于 src.ValidRow。

TGATHER的源和索引使用普通Local描述；输出可使用普通Local或合法CUBE_M16/M32布局。布局转换只改变输出物理位置，行索引及列坐标仍按源逻辑域解释。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename S, typename I>
void TGATHER(D &&dst, S &&src, I &&off);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `S` | `src` 的类型，Local Tile，数值载体；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `I` | `off` 的类型，Local Tile，行索引载体；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |
| `off` | in | Local 逻辑行索引，非字节偏移 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 32, 32, BankDistribution::Continuous>;
void example(V &dst, V &src, V &rows) {
  TGATHER(dst, src, rows);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src[r,c]=100*r+c、rows[r,c]=31-r 时，dst[r,c]=100*(31-r)+c。

`V` 是[Local Tile](../terms.md#常用术语)类型。

### CUBE 输出与索引边界

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Input = Tile<Location::Vec, uint32_t, 32, 4, BankDistribution::Continuous>;
using Result = VecTileM32<uint32_t, 32, 4, BankDistribution::Continuous>;
void gather_cube(Result &dst, Input &src, Input &index) {
  TGATHER(dst, src, index);
}
```

src[r,c]=100*r+c，index[r,c]=31-r时，dst的逻辑结果为100*(31-r)+c，物理存储采用M32，输入及输出容量均512B。index=32或负的signed索引在输出发布前拒绝；输出padding为Null。此例按固定规范推导。

`Input` 是[Local Tile](../terms.md#常用术语)类型，`Result` 是 [M32 CUBE Tile](../terms.md#常用术语)别名。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 数值元素类型（源目标同 dtype） | 索引元素类型 | 布局 |
| --- | --- | --- |
| FP64/32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、UE8M0；S/U 8、16、32、64 | S16、U16、S32、U32、S64、U64 | 源及索引使用普通非 CUBE Local 描述；值目标路径另接受合法 CUBE_M16/M32 目标 |

- [两种操作的 value 源目标同 dtype](../irregular-rules.md#local-索引操作的类型与错误)，支持非 packed 8/16/32/64 位数值载体；Shared 及 packed4 不属于该类型域。
- 选择的是原始位，不做数值转换。TGATHER 的 padding 未定义。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst`、`off` | 有效形状相同；src 的有效列数至少覆盖 dst |
| `off` 索引值 | 必须非负且小于 src.ValidRow |
| 参与索引 | ISA 在写入前检查所有参与索引；负数、越界、未定义索引或被选中源会拒绝整个对应 Tile 操作，不发布部分结果 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Irregular 公共规则](../irregular-rules.md#tgather)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
