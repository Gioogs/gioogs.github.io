# TABS

逐元素计算 `dst[r,c] = abs(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TABS)）。

## 指令示意图

![TABS](../../figures/TABS.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = abs(src[r,c])
```

结果写入新目标，不读取旧 `dst`。

整数 ABS 按元素位宽取模，有符号最小值取绝对值后仍为原位模式；无符号 ABS 保持原值。浮点 ABS 清除符号位，仅因该变换不产生浮点 invalid。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename S>
void TABS(D &&dst, S &&src);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |
| `S` | `src` 的类型，Local Tile | 由实参推导 |

D/S 独立推导输出与输入视图类型；dst 为 out，src 为 in，均无默认实参。有效计算区域来自 src。源目标计算视图的 dtype、形状与布局须匹配。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 32, 32>;
void example(V &dst, V &src) {
  TABS(dst, src);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src 全为 -2 时，有效输出全为 2。

`V` 是元素为 float、形状 32×32 的 [Tile](../README.md#公共概念)。

### 边界核对

S32 最小值 0x80000000 的结果仍为 0x80000000。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64（实现待验证） | 普通 RowMajor 或持久 Local CUBE_M16/M32，两个操作数必须一致 |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](https://linxisa.github.io/PTO-C/#ElementwiseRules--readerwriter-与别名)。
- 源目标计算视图的 dtype、形状与布局须匹配。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 目标与源同名 | 普通目标与源同名时执行 read-old/write-new |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](https://linxisa.github.io/PTO-C/#ElementwiseRules--readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
