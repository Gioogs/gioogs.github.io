---
---
# TSHR

对有效区域逐元素计算 `dst[r,c] = x >> y`，其中 x=src0[r,c]、y=src1[r,c]。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TSHR](../figures/TSHR.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = src0[r,c] >> src1[r,c]
```

不读取旧 `dst`，不广播。src0 提供被移位值，src1 的每个元素提供对应移位量。src1 使用独立无符号类型：src0 元素位宽 8、16、32、64 分别配 U8、U16、U32、U32，不接受有符号移位量与 U64。对元素位宽 W，实际移位量取 src1 的无符号低 log2(W) 位。有符号右移补符号位，无符号右移补零。例如 U32 的移位量 32 等效于 0，33 等效于 1；S32 的 -4 右移 1 得到 -2。源 backing 可经等宽 [reinterpret_tile](../types.md#reinterpret_tile) 提供原始位，操作 dtype 决定右移规则。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename A, typename B>
void TSHR(D &&dst, A &&src0, B &&src1,
          unsigned UserValidCol = 0, unsigned UserValidRow = 0,
          unsigned UserPhysicalCol = 0);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `A` | `src0` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `B` | `src1` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

三者计算视图的物理形状与布局匹配；src0 与 dst 的 dtype 相同，src1 使用按 src0 位宽指定的无符号移位量类型。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | in | 第一数值输入 | 必填 |
| `src1` | in | 第二数值输入 | 必填 |
| `UserValidCol` | in | 本次计算列数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserValidRow` | in | 本次计算行数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserPhysicalCol` | in | 本次物理列数，元素单位；0 保留计算视图物理列 | 0 |

`UserValidCol`、`UserValidRow` 为本次计算的列数、行数（元素单位），`0` 取第一数值输入 `src0` 计算视图的有效维度。`UserPhysicalCol` 为本次物理列数（元素单位），`0` 保留计算视图的物理列描述。三个参数按轴独立选择。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 32, 32, BankDistribution::Continuous>;
void example(V &dst, V &src0, V &src1) {
  TSHR(dst, src0, src1);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src0 全为 6、src1 全为 2 时，有效输出全为 1。

`V` 是元素为 uint32_t、形状 32×32 的 [Tile](../terms.md#常用术语)。

### 边界核对

U32 值6、移位量33，结果为3；S32 值-4、移位量1，结果为-2。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| src0 与 dst：S/U 8、16、32、64；src1：位宽 8/16/32/64 分别配 U8/U16/U32/U32（实现待验证） | 普通 RowMajor 或持久 Local CUBE_M16/M32，三个操作数必须一致 |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](../elementwise-rules.md#readerwriter-与别名)。
- 三者计算视图的物理形状与布局匹配；src0 与 dst 的 dtype 相同，src1 使用按 src0 位宽指定的无符号移位量类型。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `UserValidCol`、`UserValidRow` | 按每一轴独立选择有效维度：非零参数为本次覆写，零参数取第一数值输入计算视图的有效维度 |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| 移位量 `src1` 的 dtype | 无符号：src0 元素位宽 8、16、32、64 分别配 U8、U16、U32、U32；有符号类型与 U64 非法 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| `UserPhysicalCol` | 非零值以元素为单位，须覆盖本次有效列且不超过类型 `Cols`，并满足布局及容量规则。它改变本次操作的[寻址几何](../types.md#物理列覆写)，不执行裁剪或布局转换 |
| 同名或重复的源 | 同一调用重复使用一个已定义源合法。普通目标与源同名时执行 read-old/write-new |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](../elementwise-rules.md#readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
