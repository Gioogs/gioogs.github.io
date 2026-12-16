# TTRI

生成下三角矩阵 `dst[r,c] = (c <= r ? 1 : 0)`，对角线偏移为 0。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TTRI)）。

## 指令示意图

![TTRI](../../figures/TTRI.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = (c <= r ? 1 : 0)
```

该公开入口采用默认 lower、对角线偏移 0。dst 为 out，无其他参数，不读取旧 dst。第 0 行为 1,0,…，第 1 行为 1,1,0,…。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D>
void TTRI(D &&dst);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Triangle = Tile<Location::Vec, float, 32, 32>;
void triangle(Triangle &dst) { TTRI(dst); }
```

`Triangle` 是[Local Tile](../README.md#公共概念)类型。

### 边界核对

有效2×3结果两行为[1,0,0]、[1,1,0]，物理容量独立满足最小128B。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 目标布局 |
| --- | --- |
| FP64、FP32、FP16；S64、S32、S16；U64、U32、U16 | [Local RowMajor 输出，有效 R/C 均为正](https://linxisa.github.io/PTO-C/#IrregularRules--ttri) |

- 这些操作不访问 GM；GM 索引访问见 IndexedMemory 公共规则。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 目标有效维度 | 有效 R/C 均为正 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果；dst 为 out，无其他参数 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Irregular 公共规则](https://linxisa.github.io/PTO-C/#IrregularRules--ttri)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
