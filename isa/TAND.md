---
---
# TAND

对有效区域逐元素计算 `dst[r,c] = x & y`，其中 x=src0[r,c]、y=src1[r,c]。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TAND](../figures/TAND.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = src0[r,c] & src1[r,c]
```

不读取旧 `dst`，不广播。按元素位模式计算；逻辑运算保留低位且不产生数值状态，见[逐元素执行合同](../numerics.md#逐元素执行合同)。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

| 输入组合 | 输出种类 | UserValidCol/Row 为零时的来源 |
| --- | --- | --- |
| Numeric、Numeric | Numeric | src0 |
| Predicate、Predicate | U8-basis Predicate | src0 的 U8 存储视图 |
| Predicate、Numeric U8 | Numeric U8 | src1 |
| Numeric U8、Predicate | Numeric U8 | src0 |

非零维度参数逐轴覆盖表中默认值。Numeric/Numeric 重载按数值 dtype 校验几何；包含 Predicate 的重载按本页 PredicateCell 的 U8 存储几何合同校验。

本页按下列顺序列出全部重载；实参类型与参数列表共同决定选择。

```cpp
// Numeric、Numeric：输出 Numeric
template <Writable D, Readable A, Readable B>
void TAND(D &&dst, A &&src0, B &&src1,
          unsigned UserValidCol = 0, unsigned UserValidRow = 0,
          unsigned UserPhysicalCol = 0);
```

```cpp
// Predicate、Predicate：输出 U8-basis Predicate
template <PredicateWritable D, PredicateReadable A, PredicateReadable B>
void TAND(D &&dst, A &&src0, B &&src1,
          unsigned UserValidCol = 0, unsigned UserValidRow = 0,
          unsigned UserPhysicalCol = 0);

// Predicate、Numeric U8：输出 Numeric U8
template <Writable D, PredicateReadable A, Readable B>
void TAND(D &&dst, A &&src0, B &&src1,
          unsigned UserValidCol = 0, unsigned UserValidRow = 0,
          unsigned UserPhysicalCol = 0);

// Numeric U8、Predicate：输出 Numeric U8
template <Writable D, Readable A, PredicateReadable B>
void TAND(D &&dst, A &&src0, B &&src1,
          unsigned UserValidCol = 0, unsigned UserValidRow = 0,
          unsigned UserPhysicalCol = 0);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型；数值与混合重载为 Local Tile，Predicate/Predicate 重载为 PredicateTile；[Writable](../operand-roles.md#三类参数) 或 [PredicateWritable](../predicate.md) | 由实参推导 |
| `A` | `src0` 的类型；数值重载为 Local Tile，谓词输入为 PredicateTile；[Readable](../operand-roles.md#三类参数) 或 [PredicateReadable](../predicate.md) | 由实参推导 |
| `B` | `src1` 的类型；数值重载为 Local Tile，谓词输入为 PredicateTile；[Readable](../operand-roles.md#三类参数) 或 [PredicateReadable](../predicate.md) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | in | 第一个输入，种类由重载确定 | 必填 |
| `src1` | in | 第二个输入，种类由重载确定 | 必填 |
| `UserValidCol` | in | 本次计算列数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserValidRow` | in | 本次计算行数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserPhysicalCol` | in | 本次物理列数，元素单位；0 保留计算视图物理列 | 0 |

`UserValidCol`、`UserValidRow` 为本次计算的列数、行数（元素单位），`0` 使用重载表所列的默认维度来源。`UserPhysicalCol` 为本次物理列数（元素单位），`0` 保留计算视图的物理列描述。三个参数按轴独立选择。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 32, 32, BankDistribution::Contiguous>;
void example(V &dst, V &src0, V &src1) {
  TAND(dst, src0, src1);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src0 全为 6、src1 全为 2 时，有效输出全为 2。

`V` 是元素为 uint32_t、形状 32×32 的 [Tile](../terms.md#常用术语)。

### PredicateCell 与混合重载

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using N = VecTileM32<uint8_t, 32, 4, BankDistribution::Contiguous>;
using F = VecTileM32<float, 32, 4, BankDistribution::Contiguous>;
using InputPredicate = PredicateTile<F>;
using OutputPredicate = PredicateTile<N>;
void predicates(OutputPredicate &dst, InputPredicate &p, InputPredicate &q) {
  TAND(dst, p, q);
}
void predicate_numeric(N &dst, InputPredicate &p, N &x) {
  TAND(dst, p, x);
}
void numeric_predicate(N &dst, N &x, InputPredicate &p) {
  TAND(dst, x, p);
}
```

p由合法比较产生且全true，q全false，x全为U8的2；每个函数的输出独立。predicates的结果全false，basis为U8；两个混合函数结果全为0。谓词布局与逻辑有效形状保持32×4，按各自存储几何校验。RowMajor packed谓词不满足这些专用重载。

`N`、`F` 是 M32 CUBE 布局的 [Tile](../terms.md#常用术语)别名，`InputPredicate`、`OutputPredicate` 是以对应数值类型为 basis 的[谓词类型](../predicate.md)。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 重载 | 元素类型 | 布局 |
| --- | --- | --- |
| 数值重载 | 8、16、32、64 位非 packed 类型（实现待验证） | 普通 RowMajor 或持久 Local CUBE_M16/M32，三个操作数必须一致 |
| PredicateCell 重载 | U8 操作类型（实现待验证） | 仅 Local CUBE_M16/M32，不接受 RowMajor packed Predicate |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](../elementwise-rules.md#readerwriter-与别名)。
- 数值重载三者计算视图的物理形状、布局和 dtype 匹配。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `UserValidCol`、`UserValidRow` | 按每一轴独立选择有效维度：非零参数为本次覆写，零参数取重载表所列的默认维度来源 |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| `UserPhysicalCol` | 非零值以元素为单位，须覆盖本次有效列且不超过类型 `Cols`，并满足布局及容量规则。它改变本次操作的[寻址几何](../types.md#物理列覆写)，不执行裁剪或布局转换 |
| 同名或重复的源 | 同一调用重复使用一个已定义源合法。普通目标与源同名时执行 read-old/write-new |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](../elementwise-rules.md#readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。

### PredicateCell 重载

以下限制仅适用于 PredicateCell 重载。仅用于 Local CUBE_M16/M32、U8 操作类型，不接受 RowMajor packed Predicate。两个 PredicateCell 输入产生 PredicateCell 输出，输出 basis 必须为 U8；不继承输入的比较 basis。一个 PredicateCell 与一个 Numeric U8 输入产生 Numeric U8 输出，两种输入顺序都支持。输入谓词必须已定义且字节为规范 0/1，输入原比较 basis 不决定本次位运算类型。

各计算视图须符合 U8 位运算的物理/有效几何与布局要求；谓词按自身 U8 存储几何校验，不能用其原数值 basis 的容量代替。有效维度按「C++ 接口」中的重载表选择，物理列覆写沿用本页数值重载的规则。Predicate 输出使用谓词 padding 合同，混合输出使用 Numeric U8 合同。

谓词输出类型示例为 `PredicateTile<VecTileM32<uint8_t, 32, 4, BankDistribution::Contiguous>>`；由 FP32 比较得到的谓词输入不会使输出变为 FP32 basis。
