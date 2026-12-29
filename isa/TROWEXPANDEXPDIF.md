---
---
# TROWEXPANDEXPDIF

计算 `dst[r,c] = exp(x-v)`；x=src0[r,c]，v=src1[r,slot]。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TROWEXPANDEXPDIF](../figures/TROWEXPANDEXPDIF.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = exp(src0[r,c] - src1[r,slot])
```

slot 由 BroadcastByteOffset 选择。ROW 广播源可含多列；仅选择 slot 列作为每行广播值，其余列不提供广播值。源仍须满足本次布局合同；无执行掩码时整个有效区域须已定义。不读取旧 `dst`。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <unsigned BroadcastByteOffset = 0, typename D, typename A, typename B>
void TROWEXPANDEXPDIF(D &&dst, A &&src0, B &&src1);
```

BroadcastByteOffset 为编译期字节偏移，默认 0。

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `BroadcastByteOffset` | ROW 广播字节偏移 | `0` |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `A` | `src0` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `B` | `src1` 的类型，Local Tile，广播源；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

D 为输出类型，A 为完整矩形源类型，B 为广播源类型。模板独立是为了容纳不同形状，dtype 配对遵守本页规则。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | in | 第一数值输入 | 必填 |
| `src1` | in | 第二数值输入，每行一个广播值 | 必填 |

所有普通函数实参必填。输出几何由 dst 的有效区域决定。有效形状：dst R×C，src0 R×C，src1 R×Cb（Cb≥1）。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using D = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous>;
using B = Tile<Location::Vec, float, 32, 1, BankDistribution::Contiguous>;
void example(D &dst, D &src0, B &src1) {
  TROWEXPANDEXPDIF(dst, src0, src1);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 广播源全为 2、src0 全为 6时，有效输出全为 exp(4)。

`D`、`B` 是[Local Tile](../terms.md#常用术语)类型。

### 边界核对

FP16 M16 使用 BroadcastByteOffset=2 选择第1列；偏移1违反元素对齐，应诊断。 FP16两源全2、FP32目标时，结果全1。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| （源操作类型，目标类型）配对 | 布局 |
| --- | --- |
| FP64→FP64、FP32→FP32、FP16→FP16、BF16→BF16、FP16→FP32、BF16→FP32 | Local 源目标布局必须一致；RowMajor 及受支持的 CUBE_M 布局使用相应广播视图 |

- [EXPDIF 广播的（源操作类型，目标类型）配对](../broadcast-rules.md#合法组合与数值)为 FP64→FP64、FP32→FP32、FP16→FP16、BF16→BF16、FP16→FP32、BF16→FP32。混合精度先精确扩展到 FP32，再做 FP32 减法和指数。其他后缀使用[逐元素执行合同](../numerics.md#逐元素执行合同)。
- [RowMajor 只允许偏移 0，slot=0；CUBE_M16/M32 的偏移编码范围为 0..7](../broadcast-rules.md#广播偏移)。令 E 为操作 dtype 的元素字节数，要求偏移是 E 的倍数，slot=offset/E，小于广播源有效列数及该类型每 CELL 的逻辑列数。M16 偏移必须小于 8；M32 非 b64 必须小于 4，b64 M32 使用双 CELL 的 8 字节组，且只允许偏移 0。M16 不支持 b64。
- 不接受 Shared handle 代替 Local 数学输入。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1` | 结果为新目标；src/src0/src1 均须已经定义 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| `BroadcastByteOffset` | 偏移非法的静态调用应诊断 |
| 同名源/目标 | 普通同名源/目标按操作前快照计算 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

合法性、容量、分配和全部源快照先于结果发布；完整结果与状态一起发布，见[广播合法组合与数值](../broadcast-rules.md#合法组合与数值)。默认 Null padding 未定义，其他 padding 按所选 dtype 填充。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
