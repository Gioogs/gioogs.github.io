# TREMS

计算 `dst[r,c] = mod(x, s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TREMS)）。

## 指令示意图

![TREMS](../../figures/TREMS.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = mod(src[r,c], s)
```

标量 s 作用于每一个有效元素，不需要先创建同形状 Tile；不读取旧 `dst`。

有符号整数模运算的非零结果与除数同号：先求向零截断除法的余数，若余数与除数异号则加上除数。例如 `mod(-5, 3)=1`、`mod(5, -3)=-1`。无符号整数使用非负余数；整数除数须非零。浮点模运算遵守[数值规则](https://linxisa.github.io/PTO-C/#Numerics--逐元素执行合同)中的浮点 modulo 合同。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename S>
void TREMS(D &&dst, S &&src, element_type_t<S> s);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |
| `S` | `src` 的类型，Local Tile | 由实参推导 |

D/S 独立推导目标与源计算视图；dst 为 out，src 为 in，s 为 in，标量类型为 `element_type_t<S>`，无独立的「标量类型提升」模板参数。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |
| `s` | in | 标量值，类型与声明中的计算元素类型匹配 | 必填 |

操作的有效维度来自 src。维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 32, 32>;
void example(V &dst, V &src) {
  TREMS(dst, src, uint32_t{2});
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src 全为 6 时，有效输出全为 0。

`V` 是元素为 uint32_t、形状 32×32 的 [Tile](../README.md#公共概念)。

### 边界核对

S32 输入 -5 与 3，结果为 1；整数除数 0 在效果前拒绝。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| FP64/32/16、BF16；S/U 16、32、64（实现待验证） | 一致的 RowMajor 或已支持的 Local CUBE_M16/M32 |

- [M16 排除 b64，M32 的 b64 使用双 CELL](https://linxisa.github.io/PTO-C/#ScalarRules--编码发布与边界)。
- 输出 dtype 等于操作 dtype；标量按计算 dtype 解释，源可使用合法的等宽非 packed reinterpret 输入。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 目标与源同名 | 普通源/目标同名按操作前源值计算，输入快照先于输出发布 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

完整 Tile 的合法性和分配检查在发布前完成，payload、definedness、描述符和适用数值状态一起发布；预检失败无本次输出效果，见[Scalar 编码、发布与边界](https://linxisa.github.io/PTO-C/#ScalarRules--编码发布与边界)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
