---
---
# TCI

生成序列 `dst[r,c] = s + r*RowStep + c*ColStep`，支持多行，不读取旧 dst。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TCI](../figures/TCI.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = s + r*RowStep + c*ColStep
```

dst(out) 不需初始化，s(in) 是起始值，没有默认实参。RowStep/ColStep 是编译期 −1、0 或 1，省略时为 {0,1}。整数起点按目标宽度解释，结果按目标元素位宽截断回绕。[padding](../terms.md#常用术语) 不作为有效序列。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename T, int RowStep = 0, int ColStep = 1>
void TCI(D &&dst, T s);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `T` | 起始标量类型，由 s 推导 | 由实参推导 |
| `RowStep` | 行步长，可取 −1、0、1 | `0` |
| `ColStep` | 列步长，可取 −1、0、1 | `1` |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `s` | in | 标量值，类型与声明中的计算元素类型匹配 | 必填 |

动态目标/Part须预先提供本次有效行列；起点标量T与目标计算元素类型一致。输出有效维度按目标描述绑定。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, int32_t, 1, 32, BankDistribution::Continuous>;
void example(V &dst) {
  TCI(dst, int32_t{10});
}
```

输出无需预先初始化。 输出为 10..41。

`V` 是[Local Tile](../terms.md#常用术语)类型。

### 边界核对

S32起点INT32_MAX、默认步长{0,1}时前两项为INT32_MAX、INT32_MIN；步长{0,0}时整个有效区域均为起始值。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 目标布局 |
| --- | --- |
| S8、S16、S32、FP16、BF16、FP32 | [Local RowMajor，有效行列均为正，支持多行](../irregular-rules.md#tcitci_2dtci_rowtci_col) |

- 这些操作不访问 GM；GM 索引访问见 IndexedMemory 公共规则。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 目标有效维度 | 有效行列均为正，支持多行；动态目标须预先提供本次有效行列 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果；不需初始化 |
| `s` | 起始标量，类型与目标计算元素类型一致 |
| `RowStep`、`ColStep` | 编译期 −1、0 或 1；省略时为 {0,1} |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[序列合同](../irregular-rules.md#tcitci_2dtci_rowtci_col)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
