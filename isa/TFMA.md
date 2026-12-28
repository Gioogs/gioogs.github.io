---
---
# TFMA

逐元素计算 `dst[r,c] = src0[r,c]*src1[r,c]+src2[r,c]`，不读取旧 dst。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。标量参与融合乘加的版本见 [TFMAS](TFMAS.md)。

## 指令示意图

![TFMA](../figures/TFMA.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = src0[r,c]*src1[r,c]+src2[r,c]
```

不读取旧 `dst`。

浮点结果执行融合乘加：乘积保持中间精度，最后按目标 numeric profile 舍入一次。整数结果按目标位宽取模。例：2、3、4 产生 10；U64 的 `UINT64_MAX * 1 + 1` 产生 0。

浮点 signaling NaN、0×∞、∞×0，以及无限乘积加反号无穷，产生 quiet NaN 并记录 invalid。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename A, typename B, typename C>
void TFMA(D &&dst, A &&src0, B &&src1, C &&src2);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `A` | `src0` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `B` | `src1` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `C` | `src2` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

D/A/B/C 独立推导输出及三个输入的计算视图；dst 为 out，src0/1/2 为 in，无默认参数。四者物理形状、有效形状、dtype 和所选布局相同。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | in | 第一数值输入 | 必填 |
| `src1` | in | 第二数值输入 | 必填 |
| `src2` | in | 第三数值输入 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 32, 32, BankDistribution::Continuous>;
void example(V &dst, V &src0, V &src1, V &src2) {
  TFMA(dst, src0, src1, src2);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src0/src1/src2 分别全为 2/3/4 时，输出全为 10。

`V` 是元素为 float、形状 32×32 的 [Tile](../terms.md#常用术语)。

### 边界核对

U64 输入 UINT64_MAX、1、1，结果为 0；U32 不在本操作类型集合。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| S/U 16、32、64、FP16、BF16、FP32（实现待验证） | 普通 RowMajor 或持久 Local CUBE_M32，四个操作数必须一致 |
| S/U 16、32、FP16、BF16、FP32（实现待验证） | Local CUBE_M16，四个操作数必须一致 |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](../elementwise-rules.md#readerwriter-与别名)。
- 四者物理形状、有效形状、dtype 和所选布局相同。
- M32 的 S64/U64 使用每逻辑列两个 CELL 的映射。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1`、`src2` | 三个源的全部有效元素须已定义 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 同名或重复的源 | 重复源及源目标别名读取操作前快照；结果、padding definedness、数值状态和目标描述符共同发布 |
| 有效区域外 | PadValue 控制有效区域外的 definedness；默认 Null |
| 非法调用 | 类型、维度、源 definedness 或编码不合法时在效果产生前拒绝；分配失败也在发布前拒绝 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](../elementwise-rules.md#readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
