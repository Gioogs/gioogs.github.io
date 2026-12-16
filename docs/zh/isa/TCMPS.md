# TCMPS

对每个有效位置按 Mode 比较 src 与标量 s；Tile 重载产生 Predicate 输出，GPR 重载返回编码后的 uint64_t 掩码。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TCMPS)）。

## 指令示意图

![TCMPS](../../figures/TCMPS.svg)

## 数学语义

全部有效元素分别与标量 s 按 Mode 比较。Mode 是必填编译期枚举：EQ(==)、NE(!=)、LT(<)、GT(>)、LE(≤)、GE(≥)。浮点 NaN 比较仅 NE 为 true，signaling NaN 记录 invalid；正负零比较相等。谓词 Tile 重载将逐元素结果写入 dst；GPR 重载将结果编码为 uint64_t 返回。

### GPR 返回值编码

`row`、`column` 为输入计算视图内从零开始的逻辑坐标。M16 的 `row_bits=16`，M32 的 `row_bits=32`。令 `columns_per_word = 64 / row_bits`，返回值中的位号为：

```text
bit_index = row + (column % columns_per_word) * row_bits
```

比较成立时对应位为 1，否则为 0。8 位操作类型的 High 选择下表中的逻辑列范围；实际参与比较的位置受输入有效行列限制。

| 布局 | High=false | High=true |
| --- | --- | --- |
| M16 8 位 | 第 0..3 列 | 第 4..7 列 |
| M32 8 位 | 第 0..1 列 | 第 2..3 列 |

其他操作类型使用 High=false，有效列范围见[类型、布局与容量](#类型布局与容量)节。例如 M16 U8 的 `(row=0, column=4)` 编码到 High=true 返回值的第 0 位。两次 8 位比较返回的低、高 word 分别对应 [TSEL 的 GPRMask.low/high](TSEL.md#数学语义)。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

| 重载 | 调用形式 | 结果 |
| --- | --- | --- |
| 谓词 Tile | `TCMPS<Mode>(dst, src, s)` | 写入 dst |
| GPR | `TCMPS<Mode, High>(src, s)` | 返回 uint64_t 掩码 |

```cpp
template <CmpMode Mode, typename D, typename S>
void TCMPS(D &&dst, S &&src, element_type_t<S> s);
```

```cpp
template <CmpMode Mode, bool High = false, typename S>
uint64_t TCMPS(S &&src, element_type_t<S> s);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `Mode` | 比较枚举 EQ/NE/LT/GT/LE/GE | 显式指定 |
| `D` | 谓词 Tile 重载的目标计算视图类型 | 由实参推导 |
| `S` | 数值源 src 的计算视图类型，Local Tile | 由实参推导 |
| `High` | GPR 重载中选择 8 位比较结果的高半部 | `false` |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 接收逐元素比较结果的谓词计算视图 | 必填 |
| `src` | in | 已定义的数值输入计算视图 | 必填 |
| `s` | in | 与全部有效元素比较的标量，类型为 element_type_t\<S\> | 必填 |

数值源 src 使用 Readable；谓词 Tile 重载的 dst 使用 PredicateWritable。s 为标量值，Mode 与 High 为编译期控制参数。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = VecTileM32<float, 32, 8>;
using P = PredicateTile<V>;
void example(P &dst, V &src) {
  TCMPS<CmpMode::LT>(dst, src, 2.0f);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src 全为 1 时，各有效谓词为 true。

`V` 是 M32 CUBE 布局的 [Tile](../README.md#公共概念)别名，`P` 是以 `V` 为 basis 的[谓词类型](https://linxisa.github.io/PTO-C/#Predicate--predicate-类型与分片)。

### U8 双 word 掩码与选择

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using U8 = VecTileM16<uint8_t, 16, 8>;
void select_below(U8 &dst, U8 &src, U8 &fallback) {
  predicate::GPRMask mask{
      TCMPS<CmpMode::LT, false>(src, uint8_t{128}),
      TCMPS<CmpMode::LT, true>(src, uint8_t{128})};
  TSEL(dst, mask, src, fallback);
}
```

src 与 fallback 的全部有效元素已初始化，dst 为独立输出对象。每个位置在 src 小于 128 时保留 src，否则选择 fallback；low 覆盖第 0..3 列，high 覆盖第 4..7 列。

`U8` 是 M16 CUBE 布局的 [Tile](../README.md#公共概念)别名；`TSEL` 的 `GPRMask` 双 word 重载见 [TSEL](TSEL.md#数学语义)。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 输出形式 | 操作类型 | 布局 |
| --- | --- | --- |
| RowMajor packed Predicate | FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2、S/U8、S/U16、S/U32、S/U64 | RowMajor |
| CUBE PredicateTile | FP32、TF32、HF32、FP16、BF16、E4M3、E5M2、S32、S16、S8、U32、U16、U8；CUBE_M32 另支持 FP64、S64、U64 | CUBE_M16/M32，basis 为操作 dtype，存储为规范 U8 PredicateCell |
| GPR 返回值 | FP32/TF32/HF32/FP16/BF16/S32/S16/U32/U16/U8/S8/E4M3/E5M2；M32 另支持 FP64/S64/U64 | Vec 位置、CUBE_M16/M32，正有效区域 |

- GPR 形式的有效形状按下表限定。有效列数从 1 起，每次调用返回一个 64 位 word。表中的位宽适用于受支持的操作类型；“—”表示该组合不可用。

| 布局 | 有效行数 | 8 位最大有效列数 | 16 位最大有效列数 | 32 位最大有效列数 | 64 位最大有效列数 |
| --- | --- | --- | --- | --- | --- |
| M16 | 1..16 | 8 | 4 | 2 | — |
| M32 | 1..32 | 4 | 2 | 2 | 2 |

- 操作 dtype 与 backing 分别校验；通过 reinterpret_tile 选择跨类型解释时须等位宽且为非四位 carrier。M32 的 b64 backing 使用每逻辑列两个 CELL。
- High=true 适用于 U8/S8/E4M3/E5M2；其他操作类型使用 High=false。操作类型由 src 的计算 dtype 决定。
- 谓词载体使用 [PredicateTile](https://linxisa.github.io/PTO-C/#Predicate--predicate-类型与分片)，不以普通 U8 Tile 代替。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst`（谓词 Tile 重载） | 比较的 dst 需 Predicate 输出合同；Reader 的数值片段与 Writer 的谓词片段不能仅凭元素宽度匹配 |
| `src` | 提供已定义的数值输入，须满足本次布局合同 |
| `s` | 与全部有效元素比较的标量，类型为 element_type_t\<S\> |
| 同名或重复的源 | 输出不得与尚需读取的源任意 alias |
| `Mode`、`High` | 静态 Mode/类型/形状检查可拒绝部分错误 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[比较与类型转换公共规则](https://linxisa.github.io/PTO-C/#CompareConvertRules--tcmps)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
