---
---
# TROWSUM

将输入 Tile 的每一行沿列方向求和，产生每行一个结果。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TROWSUM](../figures/TROWSUM.svg)

## 数学语义

输入[有效形状](../terms.md#常用术语)为 R×C：

```
dst[r,0] = sum(src[r,c], c = 0..C-1),  r = 0..R-1
```

逻辑输出为 R×1；S16/U16 输入分别扩宽为 S32/U32 输出，其余类型 dtype 与输入相同，不做广播、不读取旧 `dst`。归约范围由源的有效列数决定。[padding](../terms.md#常用术语) 不参与求和。

S16 先符号扩展为 S32、U16 先零扩展为 U32；每行从扩宽后类型的零开始，按列号递增逐项执行该 dtype 的加法；整数按扩宽后的位宽取模，浮点逐步舍入并汇总状态。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename tile_shape_out, typename tile_shape_in>
void TROWSUM(tile_shape_out &&dst, tile_shape_in &&src);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `tile_shape_out` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `tile_shape_in` | `src` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 能容纳 R 个归约结果；普通结果描述有效列为 1 | 必填 |
| `src` | in | 已定义的 R×C 区域；R、C 均为正且不超过物理形状 | 必填 |

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Input = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous, BLayout::RowMajor>;
using Output = Tile<Location::Vec, float, 32, 1, BankDistribution::Contiguous, BLayout::RowMajor>;
using InputGM = global_tensor<float, RowMajor<32, 32>>;
using InputGMInput = global_tensor<const float, RowMajor<32, 32>>;
using OutputGM = global_tensor<float, RowMajor<32, 1>>;

void row_sum(float *out, const float *in) {
  InputGMInput gi(in);
  OutputGM go(out);
  Input x;
  Output y;
  TLOAD(x, gi);
  TROWSUM(y, x);
  TSTORE(go, y);
}
```

`Input` 和 `Output` 是 [Tile](../terms.md#常用术语) 类型；`gi` 和 `go` 的类型是 `global_tensor<Element, RowMajor<Rows,Cols>>`，用 GM 指针建立外部矩阵视图，不分配内存。`TLOAD`/`TSTORE` 使用它的形状和步长。

输入 1024 个 float 全为 1 时，输出 32 个 float 全为 32。输出载体恰好 128 B。

沿归约轴仅有一个有效元素 2 时，结果为 2；其余物理 padding 不参与计算。行规约的逻辑结果为 R×1。目标必须能容纳每个有效行的一个结果，源的布局（RowMajor 或 CUBE M16/M32）不改变目标映射。这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 源的布局 | 元素类型 | 结果的布局 |
| --- | --- | --- |
| 普通 RowMajor | S16、U16、S32、U32、S64、U64、FP16、BF16、FP32（实现待验证）；S16 输入扩宽为 S32 输出，U16 扩宽为 U32 输出 | RowMajor；有效形状 R×1，目标须容纳每个有效行的一个结果 |
| CUBE M16 / M32 | 同上（实现待验证）；b64 的 CUBE 形式使用 M32 | 结果的数学形状仍为 R×1；目标须容纳每个有效行的一个结果，源的 CELL 布局不改变目标映射 |

- [行结果的目标须容纳每个有效行的一个结果](../reduction-rules.md#合法组合)；目标按四 Bank 分片布局分配物理行，每行至少 32 字节，源的布局不改变目标映射。目标容量按该物理形状计算。
- 逻辑 R×1 或 1×C 不要求物理载体恰好如此窄；尤其不足 128 B 的结果仍需合法分配容量。保留布局时不得将输出 padding 当成有效元素。
- 例如 `VecTileM32<float, 32, 256, BankDistribution::Contiguous,32,1>` 可以承载 32 个行结果，有效输出列数为 1。后续消费者必须按有效列数 1 使用结果，不能将整个物理载体视为有效数据。
- Local 为 128 B～64 KiB，归约按该编码容量校验。源容量没有专为归约设置的 2048B 上限。
- 源可使用等宽非 packed 解释，RCPE6M2 不作为归约 backing。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 动态 R、C | 从 `src` 读取。调用者需保证合法范围，不能认为所有动态错误都会先由 C++ wrapper 捕获 |
| `dst`、`src` 的 dtype | S16/U16 输入分别扩宽为 S32/U32 输出；其余类型输入输出相同 |
| `dst` 与 `src` | 目标与源使用不同 Tile |
| 输出 padding | 不应读取。默认 Null padding 未定义；其他 padding 按操作 dtype 确定 |
| 结果发布 | 预检完整输入 definedness、编码、形状、目标容量和分配；失败发生在发布前。完成时将有效结果、所选 padding 和累计数值状态一并发布 |

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
