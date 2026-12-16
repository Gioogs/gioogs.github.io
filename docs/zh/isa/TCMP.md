# TCMP

对每个有效位置按 Mode 比较 src0 与 src1，将布尔结果写入 Predicate 输出。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TCMP)）。

## 指令示意图

![TCMP](../../figures/TCMP.svg)

## 数学语义

对每个有效位置按 Mode 比较 src0 与 src1，将布尔结果写入 Predicate 输出。Mode 是必填编译期枚举：EQ(==)、NE(!=)、LT(<)、GT(>)、LE(≤)、GE(≥)。输出每个逻辑位置表示对应的比较结果。

浮点 NaN 比较仅 NE 为 true；signaling NaN 记录 invalid，正负零比较相等。Mode 编码 EQ/NE/LT/GT/LE/GE 为 0..5，6/7 保留。输入快照先于谓词、padding 和状态的原子发布，默认 Null padding 未定义。

两个数值源的计算几何须匹配；谓词输出与数值源匹配逻辑有效行列、布局和比较 basis。谓词自身的物理列数、容量及 packing 按 [Predicate 布局](https://linxisa.github.io/PTO-C/#Predicate--predicate-类型与分片)独立推导。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <CmpMode Mode, typename D, typename A, typename B>
void TCMP(D &&dst, A &&src0, B &&src1);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `Mode` | 比较枚举 EQ/NE/LT/GT/LE/GE | 显式指定 |
| `D` | `dst` 的类型，谓词计算视图 | 由实参推导 |
| `A` | `src0` 的类型，Local Tile，数值输入 | 由实参推导 |
| `B` | `src1` 的类型，Local Tile，数值输入 | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | in | 第一数值输入 | 必填 |
| `src1` | in | 第二数值输入 | 必填 |

dst 为 out，src0/src1 为 in，无普通参数默认值。A/B 为数值输入载体，D 为合法谓词载体。src0、src1 使用 Readable 数值计算视图，dst 使用 PredicateWritable 谓词计算视图。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = VecTileM32<float, 32, 8>;
using P = PredicateTile<V>;
void example(P &dst, V &a, V &b) {
  TCMP<CmpMode::LT>(dst, a, b);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 a 全为 1、b 全为 2 时，各有效谓词为 true。

`V` 是 M32 CUBE 布局的 [Tile](../README.md#公共概念)别名，`P` 是以 `V` 为 basis 的[谓词类型](https://linxisa.github.io/PTO-C/#Predicate--predicate-类型与分片)。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 输入元素类型 | 结果载体 |
| --- | --- |
| FP64/32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64 | [谓词 Tile](https://linxisa.github.io/PTO-C/#Predicate--predicate-类型与分片)，物理存储按 Predicate 布局 |

- 谓词载体使用 [PredicateTile](https://linxisa.github.io/PTO-C/#Predicate--predicate-类型与分片)，不以普通 U8 Tile 代替。
- 数值源允许等位宽非 packed backing 重解释；比较的操作数值类型由源合同确定。packed 4-bit 不参与等位宽重解释规则。
- 两个数值源的计算几何须匹配；谓词输出与数值源匹配逻辑有效行列、布局和比较 basis。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst` | 比较的 dst 需 Predicate 输出合同；Reader 的数值片段与 Writer 的谓词片段不能仅凭元素宽度匹配 |
| `src0`、`src1` | 提供已定义的数值输入，须满足本次布局合同 |
| 同名或重复的源 | 输出不得与尚需读取的源任意 alias |
| `Mode` | 静态 Mode 检查可拒绝部分错误 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[比较与类型转换公共规则](https://linxisa.github.io/PTO-C/#CompareConvertRules--tcmp)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
