---
---
# TCOLSUM

沿行归约 src[0..R−1,c]；目标为 Contiguous 时输出有效形状为 1×C，目标为 Split 时保留 K×C（K 为非空源 Bank 数）；dst 保存对应结果。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TCOLSUM](../figures/TCOLSUM.svg)

## 数学语义

输入[有效形状](../terms.md#常用术语)为 R×C，输出有效行数由目标分布决定：

```
目标为 Contiguous（输出 1×C）：
dst[0,c] = sum(src[r,c], r = 0..R-1),  c = 0..C-1

目标为 Split（输出 K×C，K 为非空源 Bank 数）：
dst[k,c] = sum(src[r,c], r 取第 k 个非空源 Bank 的有效行),  c = 0..C-1,  k = 0..K-1
```

逻辑输出在目标为 Contiguous 时为 1×C，在目标为 Split 时为 K×C；S16/U16 输入分别扩宽为 S32/U32 输出，其余类型源目标 dtype 相同，不做广播、不读取旧 `dst`。归约范围由源的有效行数决定。[padding](../terms.md#常用术语) 不参与计算。

列归约在每个非空 [Bank](../terms.md#常用术语) 内按局部行号递增进行左折叠，SUM 从同类型零开始，每个非空 Bank 产生一行局部结果，空 Bank 不产生结果。目标为 Contiguous 时，各局部结果行经收集后二次规约合并为 1×C；目标为 Split 时保留 K×C，不做收集合并。行数推导与收集路径见[列规约的分片执行](../reduction-rules.md#列规约的分片执行)。S16 先符号扩展为 S32、U16 先零扩展为 U32，整数求和按扩宽后的位宽取模，浮点每步产生的状态按位或汇总；分组固定时折叠顺序不变，改变[行分布](../types.md#local-tile-的-bank-行分布)可能同时改变和与标志。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename tile_shape_out, typename tile_shape_in>
void TCOLSUM(tile_shape_out &&dst, tile_shape_in &&src);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `tile_shape_out` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `tile_shape_in` | `src` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 能容纳 C 个归约结果；目标为 Contiguous 时结果描述有效行为 1，目标为 Split 时有效行为 K（非空源 Bank 数） | 必填 |
| `src` | in | 已定义的 R×C 区域；R、C 均为正且不超过物理形状 | 必填 |

参数均无默认值，输入有效行列须为正。有效维度来自 src，物理容量不扩大归约范围。维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Input = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous>;
using Output = Tile<Location::Vec, float, 16, 32, BankDistribution::Contiguous, BLayout::RowMajor, 1, 32>;
void example(Output &dst, Input &src) {
  TCOLSUM(dst, src);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 输入 src[r,c]=1 时，每个结果为 32。

`Input`、`Output` 是[Local Tile](../terms.md#常用术语)类型。

### 目标为 Split 时保留 K×C

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Input = Tile<Location::Vec, float, 128, 64, BankDistribution::Contiguous, BLayout::RowMajor, 65, 64>;
using Output = Tile<Location::Vec, float, 16, 64, BankDistribution::Split, BLayout::RowMajor, 3, 64>;
void example_split(Output &dst, Input &src) {
  TCOLSUM(dst, src);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。源为 Contiguous 分布，各 Bank 的有效行数依次为 32 / 32 / 1 / 0，非空源 Bank 数 K = 3；第 0 列自上而下为 1 至 65 时，每个非空源 Bank 保留一行局部结果，结果为 dst[0,0]=528、dst[1,0]=1552、dst[2,0]=65，Bank3 为空不产生结果行。同一源以 Contiguous 为目标时，各局部结果行收集后二次规约，dst[0,0]=2145。数值取[列规约的分片执行](../reduction-rules.md#列规约的分片执行)的手册原例。

### 边界核对

沿归约轴仅有一个有效元素2时，结果为2；其余物理padding不参与计算。 列规约的逻辑结果在目标为 Contiguous 时为 1×C，在目标为 Split 时为 K×C（K 为非空源 Bank 数）。目标为本代 TCore 线程 0 的四 Bank 规约目标：共 16 物理行，每片 4 行；物理列数由目标容量和结果 dtype 推导，按结果类型和目标物理列数校验目标 TSize，源的布局（RowMajor 或 CUBE M16/M32）不改变目标映射。本页 FP32/U32 的 32 列结果的目标载体为 2048 B，一行有效数据仅为 128 B。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 源的布局 | 元素类型 | 结果的布局 |
| --- | --- | --- |
| 普通 RowMajor | S16、U16、S32、U32、S64、U64、FP16、BF16、FP32（实现待验证）；S16 输入扩宽为 S32 输出，U16 扩宽为 U32 输出；S64/U64 仅小 Tile 路径支持 | RowMajor；四 Bank 路径目标为四 Bank 规约目标（共 16 物理行，每片 4 行），小 Tile 路径目标沿用源布局类且须为 Contiguous；物理列数由目标容量和目标 dtype 推导。目标为 Contiguous 时有效形状为 1×C，目标为 Split 时为 K×C |
| CUBE M16 / M32 | 同上（实现待验证）；b64 的 CUBE 形式使用 M32 | 四 Bank 路径目标同为四 Bank 规约目标（共 16 物理行，每片 4 行），小 Tile 路径目标沿用源布局类且须为 Contiguous；物理列数由目标容量和 dtype 推导，源的 CELL 布局不改变目标映射。目标为 Contiguous 时有效形状为 1×C，目标为 Split 时为 K×C |

| 路径 | 支持的元素类型 | 目标与布局限制 |
| --- | --- | --- |
| 四 Bank 路径 | S16、U16、S32、U32、FP16、BF16、FP32 | 目标分配四 Bank 规约目标；目标为 Contiguous 时输出 1×C，目标为 Split 时保留 K×C |
| 小 Tile 路径 | 在四 Bank 路径类型之外另支持 S64、U64 | 源与目标均须为 Contiguous，且布局类一致；不保留 Split 目标 |

- K 为非空源 Bank 数；按路径的类型支持范围见上表。
- [列结果的目标为四 Bank 规约目标](../reduction-rules.md#合法组合)：共 16 物理行，每片 4 行；物理列数由目标容量和 dtype 推导。目标容量按该物理形状计算。
- 逻辑 R×1 或 1×C 不要求物理载体恰好如此窄；尤其不足 128 B 的结果仍需合法分配容量。保留布局时不得将输出 padding 当成有效元素。
- 目标使用本代 TCore 线程 0 的四 Bank 规约目标：共 16 物理行，每片 4 行；FP32、32 列的目标容量为 16×32×4 = 2048 B。
- 输入为 Local Tile，输出使用可承载相应列结果的 Local 布局。目标使用与源不同的 Tile。
- 源可使用等宽非 packed 解释，RCPE6M2 不作为归约 backing。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 动态 R、C | 从 `src` 读取。调用者需保证合法范围，不能认为所有动态错误都会先由 C++ wrapper 捕获 |
| `dst`、`src` 的 dtype | S16/U16 输入分别扩宽为 S32/U32 输出；其余类型值归约的源目标 dtype 相同 |
| `dst` 与 `src` | 目标与源使用不同 Tile |
| 输出 padding | 不应读取。默认 Null padding 未定义；其他 padding 按操作 dtype 确定 |
| 结果发布 | 预检完整输入 definedness、编码、形状、目标容量和分配；失败发生在发布前。完成时将有效结果、所选 padding 和累计数值状态一并发布 |

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
