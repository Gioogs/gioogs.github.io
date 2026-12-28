---
---
# TROWEXPANDEX2DIF

计算 `dst[r,c] = 2^(x-v)`；x=src0[r,c]，v=src1[r,slot]。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TROWEXPANDEX2DIF](../figures/TROWEXPANDEX2DIF.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = 2^(src0[r,c] - src1[r,slot])
```

行广播：同一行复用同一个减数。slot 由 BroadcastByteOffset 选择，默认第 0 列。ROW 广播源可含多列；仅选择 slot 列作为每行广播值，其余列不提供广播值。先求差再取以 2 为底的指数。不读取旧 `dst`。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <unsigned BroadcastByteOffset = 0, typename D, typename S, typename B>
void TROWEXPANDEX2DIF(D &&dst, S &&src0, B &&src1);
```

BroadcastByteOffset 为编译期字节偏移，默认 0。

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `BroadcastByteOffset` | ROW 广播字节偏移 | `0` |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数)，元素类型按配对表 | 由实参推导 |
| `S` | `src0` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `B` | `src1` 的类型，Local Tile，广播源；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

D 为输出类型，S 为完整矩形源类型，B 为广播源类型。模板独立是为了容纳不同形状，dtype 配对遵守本页规则。源运算类型在 BSTART 统一指定，广播源与数据源使用同一源运算类型；省略 `B.DATR` 或选 DTYPE_NONE 时目标继承源类型。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，Local Tile；有效形状与 src0 相同，可为扩宽的 FP32 | 必填 |
| `src0` | in | 第一数值输入，被减数 | 必填 |
| `src1` | in | 第二数值输入，广播源 M×1；有效行数等于目标有效行数 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using D = Tile<Location::Vec, float, 2, 3, BankDistribution::Continuous>;
using B = Tile<Location::Vec, float, 2, 1, BankDistribution::Continuous>;
void example(D &dst, D &src0, B &src1) {
  TROWEXPANDEX2DIF(dst, src0, src1);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src0 为 2×3 全 4、广播源为 [1, 2]^T 时，dst 为 [[8, 8, 8], [4, 4, 4]]，每行 2^(4 − bcast[r])；广播长度错配应拒绝。

`D`、`B` 是[Local Tile](../terms.md#常用术语)类型。

### 边界核对

先计算差值，再计算以 2 为底的指数；两步都在目标类型中按默认模式舍入；源类型较窄时，先将两个输入精确拓宽到 FP32。FP64 拒绝。某行没有活动位置时，不读取该行的广播值。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| （源运算类型，目标类型）配对 | 布局 |
| --- | --- |
| FP16→FP16、FP16→FP32、BF16→BF16、BF16→FP32、FP32→FP32 | Local 源目标布局必须一致；RowMajor 及受支持的 CUBE_M 布局使用相应广播视图 |

- 每个源可使用等位宽的非打包载体；物理容量按各自 dtype 推导。
- [广播偏移规则与 ROW 广播源形状合同见广播规则](../broadcast-rules.md#广播偏移)：偏移须为元素字节数的倍数，slot 落在广播源有效列数及每 CELL 逻辑列数内。
- 不接受 Shared handle 代替 Local 数学输入。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| 广播源形状 | 广播源的有效行数必须等于目标的有效行数 |
| 广播列选择 | BroadcastByteOffset 须按元素对齐、小于每行的可用字节，且所选列同时落在本 CELL 与有效列范围内 |
| 掩码读取 | 某行没有活动位置时，不读取该行的广播值 |
| `src0`、`src1` | 结果为新目标；src0 及被选中的广播值须已定义；未选中的广播值不做数值编码检查 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 同名源/目标 | 普通同名源/目标按操作前快照计算 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

合法性、容量、分配和全部源快照先于结果发布；完整结果与状态一起发布，见[广播合法组合与数值](../broadcast-rules.md#合法组合与数值)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
