---
---
# TCI_2D

生成序列 `dst[r,c] = s+r*row_step+c*col_step`，不读取旧 dst。与 [TCI](TCI.md) 共用同一序列语义，本入口面向 CUBE 载体。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TCI_2D](../figures/TCI_2D.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = s + r*row_step + c*col_step
```

row_step/col_step 是编译期 -1、0 或 1。dst(out) 不需初始化，s(in) 是起始值，没有默认实参。整数起点按目标宽度解释，结果按目标元素位宽取模。[padding](../terms.md#常用术语) 不作为有效序列。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename T, int row_step, int col_step>
void TCI_2D(D &&dst, T s);
```

### 模板参数

| 模板参数 | 含义或约束 | 传入方式 |
| --- | --- | --- |
| `D` | Local 目标操作数类型，须满足 [Writable](../operand-roles.md#三类参数)。传入类型为 `V` 的普通 Tile 左值时写作 `V &` | 显式指定 |
| `T` | 起始标量类型，须与目标计算元素类型一致 | 显式指定 |
| `row_step` | 行步长，可取 −1、0、1 | 显式指定 |
| `col_step` | 列步长，可取 −1、0、1 | 显式指定 |

`row_step` 和 `col_step` 没有默认值，也无法从函数实参推导。由于它们排在 `D` 和 `T` 之后，调用时须按声明顺序写出全部四个模板实参。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `s` | in | 标量值，类型与声明中的计算元素类型匹配 | 必填 |

动态目标或 Part 须预先提供本次有效行列数。输出有效维度按目标描述绑定。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = CubeTileM16<int32_t, 16, 8, BankDistribution::Contiguous>;
void example(V &dst) {
  TCI_2D<V &, int32_t, 1, 1>(dst, int32_t{10});
}
```

`V` 是 [M16 CUBE Tile](../terms.md#常用术语) 的类型别名。示例中的 `dst` 是左值。显式指定 `D = V &` 后，`D &&` 按引用折叠规则成为 `V &`。若指定 `D = V`，形参为 `V &&`，无法绑定该左值。

输出无需预先初始化。行步长和列步长均为 1，结果为 `dst[r,c] = 10 + r + c`。

### 边界核对

S32起点INT32_MAX、步长(0,1)，第0行前两项为INT32_MAX、INT32_MIN。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 目标布局 |
| --- | --- |
| S8、S16、S32、FP16、BF16、FP32 | [Location::Left，CUBE_M16/M32（CubeTileM16/CubeTileM32）](../irregular-rules.md#tcitci_2dtci_rowtci_col) |

- [TCI_2D、TCI_ROW、TCI_COL 目标角色为 Location::Left](../irregular-rules.md#tcitci_2dtci_rowtci_col)，布局为 CUBE_M16/M32（CubeTileM16/CubeTileM32），同样支持上述六种 dtype。M16 有效行数≤16，M32 有效区域必须落入合法载体。
- M16 支持 8、16、32 位序列。
- 这些操作不访问 GM；GM 索引访问见 IndexedMemory 公共规则。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 目标有效维度 | M16 有效行数≤16；M32 有效区域必须落入合法载体；动态目标须预先提供本次有效行列 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果；不需初始化 |
| `s` | 起始标量，类型与目标计算元素类型一致 |
| `row_step`、`col_step` | 编译期 -1、0 或 1 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[序列合同](../irregular-rules.md#tcitci_2dtci_rowtci_col)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
