---
---
# TSCATTER

先将目标物理存储初始化为全零位，再执行 `dst[off[r,c],c] = src[r,c]`；不读取旧 dst。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TSCATTER](../figures/TSCATTER.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[off[r,c], c] = src[r,c]
```

先以全零 carrier 初始化本次目标计算视图，再执行 scatter。dst 为 out，**不读取旧值**；src/off 为 in，二者有效形状相同。目标列数等于源有效列数，索引必须小于目标有效行数；同一列中两个源元素不能指向同一目标行。不同列的同一个行号不构成冲突。

B.DIM 的有效行列取目标计算视图，Reader 输入各自保持其有效形状。TSCATTER 的整个物理目标包括 padding 都写全零位并定义，但 UE8M0 等无数值零编码的格式不能将全零位称为数学 0。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename S, typename I>
void TSCATTER(D &&dst, S &&src, I &&off);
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
using V = Tile<Location::Vec, uint32_t, 32, 32, BankDistribution::Contiguous>;
void example(V &dst, V &src, V &rows) {
  TSCATTER(dst, src, rows);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src[r,c]=100*r+c、rows[r,c]=31-r 时，dst[r,c]=100*(31-r)+c；每列索引为排列，无重复目标。

`V` 是[Local Tile](../terms.md#常用术语)类型。

### 不同行数与重复索引

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Source = Tile<Location::Vec, uint32_t, 2, 32, BankDistribution::Contiguous>;
using Output = Tile<Location::Vec, uint32_t, 4, 32, BankDistribution::Contiguous>;
void expand_rows(Output &dst, Source &src, Source &index) {
  TSCATTER(dst, src, index);
}
```

src[0,c]=10+c、src[1,c]=20+c，index[0,c]=2、index[1,c]=3 时，输出前两行全零，后两行分别为10+c、20+c。若同列两个index都为2，重复目标预检拒绝整次操作。两侧物理容量分别256B和512B；索引按目标Part局部行号解释。此例按固定规范推导。

`Source`、`Output` 是[Local Tile](../terms.md#常用术语)类型。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 数值元素类型（源目标同 dtype） | 索引元素类型 | 布局 |
| --- | --- | --- |
| FP64/32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、UE8M0；S/U 8、16、32、64 | S16、U16、S32、U32、S64、U64 | 源及索引使用普通非 CUBE Local 描述；TSCATTER 目标沿用普通 Local 布局 |

- [两种操作的 value 源目标同 dtype](../irregular-rules.md#local-索引操作的类型与错误)，支持非 packed 8/16/32/64 位数值载体；Shared 及 packed4 不属于该类型域。
- 选择的是原始位，不做数值转换。TSCATTER 的整个物理目标包括 padding 都写全零位并定义。
- 目标有效行数独立指定且为正，目标有效列数等于源。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `src`、`off` | 有效形状相同 |
| `off` 索引值 | 必须小于目标有效行数；同一列中两个源元素不能指向同一目标行 |
| 重复目标 | scatter 重复目标会拒绝整个对应 Tile 操作，不发布部分结果 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果；先全零初始化，不读取旧值 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Irregular 公共规则](../irregular-rules.md#tscatter)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
