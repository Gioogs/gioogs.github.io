# TPREFETCH

请求 GM 矩形预取，不产生 Tile，不代替加载或同步。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TPREFETCH)）。

## 指令示意图

![TPREFETCH](../../figures/TPREFETCH.svg)

## 数学语义

为四个 PE 请求 GM 矩形预取，没有 Tile 输出，也不更新有效区元数据。新库接受可读 RowMajor GlobalMemoryView，包括 global_tensor 的动态视图及 subview；按视图绑定基址、物理列数和元素行距。物理列数须为非零二次幂且覆盖 valid_col，行距须覆盖所访问列。valid_col、valid_row 均为元素数量，无默认值，正值且不超过源形状。调用不替代 TLOAD 或同步；不能把预取完成当作数据已装入 Tile。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename G>
void TPREFETCH(const G &src, uint32_t valid_col, uint32_t valid_row);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `G` | GlobalMemoryView 的元素类型、基址和访问属性 | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `src` | in | 可读 GlobalMemoryView；提供 GM 基址和元素类型 | 必填 |
| `valid_col` | in | 有效列数，元素单位 | 必填 |
| `valid_row` | in | 有效行数，元素单位 | 必填 |

`G` 满足 GlobalMemoryView。源 GM 必须可读；预取不产生 Tile 值。GM 形状和步长约束仍按本页传输规则检查，不能仅凭满足类型协议省略地址、范围和权限要求。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using G = global_tensor<const float, RowMajor<32, 32>>;
void example(const float *input) {
  G src(input);
  TPREFETCH(src, 32, 16);
}
```

input 指向可读的 32×32 连续 float 区域。 请求前 16 行、每行 32 个 float 的预取；不产生 Tile。

`G` 是 `global_tensor` 视图类型，编写方式见[公共类型与单位](../types.md)。

### 边界核对

物理列数32、有效列数17合法，物理列数24不满足二次幂要求。四PE各有自己的基址与元素行距；任一PE的地址或权限预检失败时，本次四PE预取不产生访问事件。缓存驻留与保留时间由实现决定。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 载体 | 约束 |
| --- | --- |
| `src` | [可读 RowMajor GlobalMemoryView，包括 global_tensor 的动态视图及 subview](https://linxisa.github.io/PTO-C/#TransportRules--tprefetch) |
| 数值 dtype | 已分配的非 packed 数值载体，含 64 位；packed4 不属于本路径 |

- 物理列数须为非零二次幂且覆盖 valid_col，行距须覆盖所访问列。
- 按视图绑定基址、物理列数和元素行距；四 PE 各有自己的基址与元素行距。
- 没有 Tile 输出，也不更新有效区元数据。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `valid_col`、`valid_row` | 均为元素数量，无默认值，正值且不超过源形状 |
| 物理列数 | 须为非零二次幂且覆盖 valid_col |
| 行距 | 须覆盖所访问列 |
| 四 PE | 任一 PE 的地址或权限预检失败时，本次四 PE 预取不产生访问事件 |
| 调用时机 | 不替代 TLOAD 或同步；不能把预取完成当作数据已装入 Tile |

本接口同时遵守[Transport 公共规则](https://linxisa.github.io/PTO-C/#TransportRules--tprefetch)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
