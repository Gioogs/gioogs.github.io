# TCI_2D

生成序列 `dst[r,c] = s+r*row_step+c*col_step`，不读取旧 dst。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TCI_2D)）。

## 指令示意图

![TCI_2D](../../figures/TCI_2D.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = s + r*row_step + c*col_step
```

row_step/col_step 是编译期 -1、0 或 1。dst(out) 不需初始化，s(in) 是起始值，没有默认实参。整数起点按目标宽度解释，结果按目标元素位宽取模。[padding](../README.md#公共概念) 不作为有效序列。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename T, int row_step, int col_step>
void TCI_2D(D &&dst, T s);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |
| `T` | 起始标量类型，由 s 推导 | 由实参推导 |
| `row_step` | 行步长，-1/0/1 | 显式指定 |
| `col_step` | 列步长，-1/0/1 | 显式指定 |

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
using V = CubeTileM16<uint32_t, 16, 8>;
void example(V &dst) {
  TCI_2D<V &, uint32_t, 1, 1>(dst, uint32_t{10});
}
```

输出无需预先初始化。 dst[r,c]=10+r+c。

`V` 是 [M16 CUBE Tile](../README.md#公共概念)别名。

### 边界核对

U32起点0、步长(-1,1)，[1,0]=UINT32_MAX、[1,1]=0。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 目标布局 |
| --- | --- |
| S16、U16、S32、U32、S64、U64 | [Location::Left，CUBE_M16/M32（CubeTileM16/CubeTileM32）](https://linxisa.github.io/PTO-C/#IrregularRules--tcitci_2dtci_rowtci_col) |

- [TCI_2D、TCI_ROW、TCI_COL 目标角色为 Location::Left](https://linxisa.github.io/PTO-C/#IrregularRules--tcitci_2dtci_rowtci_col)，布局为 CUBE_M16/M32（CubeTileM16/CubeTileM32），同样支持上述六种 dtype。M16 有效行数≤16，M32 有效区域必须落入合法载体。
- b64 CUBE 序列使用 M32 的双 CELL 映射；M16 支持 16/32 位序列。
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

本接口同时遵守[序列合同](https://linxisa.github.io/PTO-C/#IrregularRules--tcitci_2dtci_rowtci_col)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
