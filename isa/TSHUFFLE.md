---
---
# TSHUFFLE

按 controls 和 control 在每个行 segment 内选择来源行，列及 word 位置不变；越界按 SELF 或 ZERO 处理。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TSHUFFLE](../figures/TSHUFFLE.svg)

## 数学语义

lane 为当前行在 M16/M32 CELL 中的行号，segment_base 为该 lane 所在分段的起始行号，local_lane=lane−segment_base。

在每个 segment 内，UP 读取 lane−b，DOWN 读取 lane+b，BFLY 读取 segment_base+(local_lane XOR b)，IDX 读取 segment_base+(b mod width)。越出 segment 或源有效行时，SELF 读取自己的行，ZERO 写零。列/word 位置不变。

同一 raw word 内多个小元素一起移动。FP64/S64/U64 的低、高 32-bit word 分别读取各自控制元素并选择源行，然后共同发布结果。源和控制值在输出发布前读取。

controls 的每个 U32 元素低 5 bit 为 b，高位忽略。

| 标量 control 位 | 含义 |
| --- | --- |
| [7:0] | mode：0 UP，1 DOWN，2 BFLY，3 IDX |
| [15:8] | segment code：0..4 对应宽度 2、4、8、16、32；M16 不允许 32 |
| [23:16] | boundary：0 SELF，1 ZERO |
| [63:32] | 必须为 0；[31:24] 不参与字段选择 |

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename S, typename C>
void TSHUFFLE(D &&dst, S &&src, C &&controls, uint64_t control);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `S` | `src` 的类型，Local Tile，数值载体；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `C` | `controls` 的类型，Local Tile，U32 控制视图；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |
| `controls` | in | 逐 word 控制输入 | 必填 |
| `control` | in | 控制字；字段见本节 | 必填 |

D/S 为同 dtype、几何和布局的 Local CUBE_M16/M32 数值视图。C 为同布局、同有效行数、同 CELL 数的 U32 控制视图，每个有效源行的 32-bit word 对应一个控制元素。目标与两个输入分别使用独立存储；实际读取的源元素及控制 word 须已定义。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = VecTileM16<uint32_t, 16, 32, BankDistribution::Continuous>;
void example(V &dst, V &src, V &controls) {
  TSHUFFLE(dst, src, controls, uint64_t{0x0302});
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 controls 全为 1 时，宽度 16 的段内相邻两行互换。

`V` 是 [M16 CUBE Tile](../terms.md#常用术语)别名。

### 边界核对

control0x0302为M16宽16 BFLY SELF，b=1交换相邻行；UP在lane0、b1、ZERO输出零。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 载体 | 数据域 | 布局 |
| --- | --- | --- |
| 数值源与目标 | 该布局已分配的 4/8/16/32 位数值类型，M32 另含 FP64/S64/U64；packed 元素按 raw 字节/word 参与，目标 dtype 保持 | [CUBE_M16/M32](../layout-rules.md#tshuffle)；FP64/S64/U64 使用 M32 双 CELL 映射，M16 接受其合法的非 64 位数值载体 |
| controls | U32 控制视图 | 同布局、同有效行数、同 CELL 数；每个有效源行的 32-bit word 对应一个控制元素 |

- 64 位形式的 controls 有效列数为 src 有效列数的两倍。
- 物理有效区域外使用 Null padding，其值保持未定义；只将本次有效输出作为已定义输入使用。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `control` | mode/segment/boundary 合法；[63:32] 必须为 0；M16 不允许 segment 宽度 32 |
| `controls` | 每个元素低 5 bit 为 b，高位忽略；实际读取的控制 word 须已定义 |
| alias | 目标与两个输入分别使用独立存储 |
| 发布 | 非法 mode、segment、boundary 和目标 alias 由目标合法性检查拒绝 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Layout 公共规则](../layout-rules.md#tshuffle)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
