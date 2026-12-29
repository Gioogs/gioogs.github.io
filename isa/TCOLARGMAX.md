---
---
# TCOLARGMAX

沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最大值的索引。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TCOLARGMAX](../figures/TCOLARGMAX.svg)

## 数学语义

输入[有效形状](../terms.md#常用术语)为 R×C：

```
dst[0,c] = argmax(src[r,c], r = 0..R-1),  c = 0..C-1
```

dst[0,c] 为每列最大值的最小行索引。索引从 0 开始，单位为元素位置。索引归约只输出索引，既不额外输出极值，也不将其编码进输入 dtype；输出为 U16，不读取旧 `dst`。[padding](../terms.md#常用术语) 不参与计算。

列归约按行号递增进行左折叠，ARG 从首个元素开始；ARG 使用该极值选择规则，保留最早获胜位置；NaN 及符号零由同一 MIN/MAX profile 处理。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename tile_shape_out, typename tile_shape_in>
void TCOLARGMAX(tile_shape_out &&dst, tile_shape_in &&src);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `tile_shape_out` | `dst` 的类型，Local Tile，元素为 uint16_t；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `tile_shape_in` | `src` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 能容纳 C 个归约结果；普通结果描述有效行为 1 | 必填 |
| `src` | in | 已定义的 R×C 区域；R、C 均为正且不超过物理形状 | 必填 |

参数均无默认值，输入有效行列须为正。有效维度来自 src，物理容量不扩大归约范围。维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Input = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous>;
using Output = Tile<Location::Vec, uint16_t, 16, 32, BankDistribution::Contiguous, BLayout::RowMajor, 1, 32>;
void example(Output &dst, Input &src) {
  TCOLARGMAX(dst, src);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 输入 src[r,c]=r+c 时，所有结果索引为 31。

`Input`、`Output` 是[Local Tile](../terms.md#常用术语)类型。

### 边界核对

输入的整行/列均为同一有限值2时，ARG结果为0。 列规约的逻辑结果为1×C。目标为本代 TCore 线程 0 的四 Bank 规约目标：共 16 物理行，每片 4 行；物理列数由目标容量和结果 dtype 推导，按结果类型和目标物理列数校验目标 TSize，源的布局（RowMajor 或 CUBE M16/M32）不改变目标映射。本页 U16 的 32 列结果的目标载体为 1024 B，一行有效数据仅为 64 B。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 源的布局 | 输入元素类型（输出固定 uint16_t） | 结果的布局 |
| --- | --- | --- |
| 普通 RowMajor | S/U 8、16、32、64、FP16、BF16、FP32（实现待验证） | RowMajor；目标为四 Bank 规约目标（共 16 物理行，每片 4 行），物理列数由目标容量和目标 dtype 推导 |
| CUBE M16 / M32 | 同上（实现待验证）；b64 的 CUBE 形式使用 M32 | 结果的数学形状仍为 1×C；目标同为四 Bank 规约目标（共 16 物理行，每片 4 行），物理列数由目标容量和 dtype 推导，源的 CELL 布局不改变目标映射 |

- [列结果的目标为四 Bank 规约目标](../reduction-rules.md#合法组合)：共 16 物理行，每片 4 行；物理列数由目标容量和 dtype 推导。
- 目标容量按该物理形状计算，ARG 的 U16 结果容量可大于窄类型输入。
- 逻辑 R×1 或 1×C 不要求物理载体恰好如此窄；尤其不足 128 B 的结果仍需合法分配容量。保留布局时不得将输出 padding 当成有效元素。
- 目标使用本代 TCore 线程 0 的四 Bank 规约目标：共 16 物理行，每片 4 行；U16、32 列的目标容量为 16×32×2 = 1024 B。本页不按分片执行，有效结果仅第 0 行。
- 输入为 Local Tile，输出使用可承载相应列结果的 Local 布局。目标使用与源不同的 Tile。
- 源可使用等宽非 packed 解释，RCPE6M2 不作为归约 backing。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 动态 R、C | 从 `src` 读取。调用者需保证合法范围，不能认为所有动态错误都会先由 C++ wrapper 捕获 |
| `dst`、`src` 的 dtype | ARG 输入为 S/U8、16、32、64、FP16、BF16、FP32，输出固定 uint16_t |
| `dst` 与 `src` | 目标与源使用不同 Tile |
| 输出 padding | 不应读取。默认 Null padding 未定义；其他 padding 按操作 dtype 确定 |
| 结果发布 | 预检完整输入 definedness、编码、形状、目标容量和分配；失败发生在发布前。完成时将有效结果、所选 padding 和累计数值状态一并发布 |

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
