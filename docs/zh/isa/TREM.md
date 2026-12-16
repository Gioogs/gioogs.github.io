# TREM

对有效区域逐元素计算 `dst[r,c] = mod(x, y)`，其中 x=src0[r,c]、y=src1[r,c]。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TREM)）。

## 指令示意图

![TREM](../../figures/TREM.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = mod(src0[r,c], src1[r,c])
```

不读取旧 `dst`，不广播。

有符号整数模运算的非零结果与除数同号：先求向零截断除法的余数，若余数与除数异号则加上除数。例如 `mod(-5, 3)=1`、`mod(5, -3)=-1`。无符号整数使用非负余数；整数除数须非零。浮点模运算遵守[数值规则](https://linxisa.github.io/PTO-C/#Numerics--逐元素执行合同)中的浮点 modulo 合同。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename A, typename B>
void TREM(D &&dst, A &&src0, B &&src1);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |
| `A` | `src0` 的类型，Local Tile | 由实参推导 |
| `B` | `src1` 的类型，Local Tile | 由实参推导 |

三者计算视图的物理形状、布局和 dtype 匹配。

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
using V = Tile<Location::Vec, uint32_t, 32, 32>;
void example(V &dst, V &src0, V &src1) {
  TREM(dst, src0, src1);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src0 全为 6、src1 全为 2 时，有效输出全为 0。

`V` 为 Vec 角色、普通 RowMajor 的 [Local Tile](../README.md#公共概念)，元素为 U32。

### 边界核对

S32 输入 -5 与 3，结果为 1；整数除数 0 在效果前拒绝。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| FP64、FP32、FP16、BF16；S/U 16、32、64（实现待验证） | 普通 RowMajor 或持久 Local CUBE_M16/M32，三个操作数必须一致 |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](https://linxisa.github.io/PTO-C/#ElementwiseRules--readerwriter-与别名)。
- 三者计算视图的物理形状、布局和 dtype 匹配。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 同名或重复的源 | 同一调用重复使用一个已定义源合法。普通目标与源同名时执行 read-old/write-new |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](https://linxisa.github.io/PTO-C/#ElementwiseRules--readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
