# TROWSUM

将输入 Tile 的每一行沿列方向求和，产生每行一个结果。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TROWSUM)）。

## 指令示意图

![TROWSUM](../../figures/TROWSUM.svg)

## 数学语义

输入[有效形状](../README.md#公共概念)为 R×C：

```
dst[r,0] = sum(src[r,c], c = 0..C-1),  r = 0..R-1
```

逻辑输出为 R×1，dtype 与输入相同，不做广播、不读取旧 `dst`。归约范围由源的有效列数决定。[padding](../README.md#公共概念) 不参与求和。

每行从同类型零开始，按列号递增逐项执行该 dtype 的加法；整数按位宽取模，浮点逐步舍入并汇总状态。

## C++ 接口

```cpp
using Input = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
using Output = Tile<Location::Vec, float, 32, 1, BLayout::RowMajor>;
Input x;
Output y;
TROWSUM(y, x);
```

`x` 是输入，`y` 是输出。普通 [Tile](../README.md#公共概念) 可以直接传给 `TROWSUM`：[`Readable`](../README.md#公共概念) 接受已定义普通 Tile，[`Writable`](../README.md#公共概念) 接受普通目标 Tile。普通 Tile 可在不同调用中扮演输入或输出。

| 参数 | 实参 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- | --- |
| `dst` | `y` | 输出 | 能容纳 R 个归约结果；普通结果描述有效列为 1 | 必填 |
| `src` | `x` | 输入 | 已定义的 R×C 区域；R、C 均为正且不超过物理形状 | 必填 |

| 参数 | 协议或存储角色 | 普通 Tile | [Reader 片段](../README.md#公共概念) | [Writer 输出描述](../README.md#公共概念) |
| --- | --- | --- | --- | --- |
| `dst` | `Writable` | 支持 | 不接受 | 支持 |
| `src` | `Readable` | 支持 | 支持 | 不接受 |

普通 Tile 输出与 Writer 输出描述统一使用 `TROWSUM`。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Input = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
using Output = Tile<Location::Vec, float, 32, 1, BLayout::RowMajor>;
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

`Input` 和 `Output` 是 [Tile](../README.md#公共概念) 类型；`gi` 和 `go` 的类型是 `global_tensor<Element, RowMajor<Rows,Cols>>`，用 GM 指针建立外部矩阵视图，不分配内存。`TLOAD`/`TSTORE` 使用它的形状和步长。

输入 1024 个 float 全为 1 时，输出 32 个 float 全为 32。输出载体恰好 128 B。

沿归约轴仅有一个有效元素 2 时，结果为 2；其余物理 padding 不参与计算。RowMajor 行结果物理列为 1；M16/M32 行结果物理列保持源物理列。这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

| 源的布局 | 元素类型（输入输出相同） | 结果的布局 |
| --- | --- | --- |
| 普通 RowMajor | FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64（实现待验证） | RowMajor，物理列数为 1 |
| CUBE M16 / M32 | 同上（实现待验证）；b64 的 CUBE 形式使用 M32 | 保持 M16/M32 CELL 布局；结果的数学形状仍为 R×1，物理列数保持源物理列数 |

- [RowMajor 行结果的物理列数为 1](https://linxisa.github.io/PTO-C/#ReductionRules--合法组合)，物理行数由目标容量和目标 dtype 推导。CUBE 行结果的物理列数保持源物理列数，物理行为 M16 的 16 或 M32 的 32。目标容量按这些物理形状计算。
- 逻辑 R×1 或 1×C 不要求物理载体恰好如此窄；尤其不足 128 B 的结果仍需合法分配容量。保留布局时不得将输出 padding 当成有效元素。
- 例如 `VecTileM32<float,32,256,32,1>` 可以承载 32 个行结果，有效输出列数为 1。后续消费者必须按有效列数 1 使用结果，不能将整个物理载体视为有效数据。
- Local 为 128 B～64 KiB，归约按该编码容量校验。源容量没有专为归约设置的 2048B 上限。
- 源可使用等宽非 packed 解释，RCPE6M2 不作为归约 backing。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 动态 R、C | 从 `src` 读取。调用者需保证合法范围，不能认为所有动态错误都会先由 C++ wrapper 捕获 |
| `dst`、`src` 的 dtype | 输入输出相同 |
| `dst` 与 `src` | 目标与源使用不同 Tile |
| 输出 padding | 不应读取。默认 Null padding 未定义；其他 padding 按操作 dtype 确定 |
| 结果发布 | 预检完整输入 definedness、编码、形状、目标容量和分配；失败发生在发布前。完成时将有效结果、所选 padding 和累计数值状态一并发布 |

## 分片

Part 表示输出结果几何，不能复用输入的大小。Reader 选择范围会改变归约域；部分列的行归约、部分行的列归约不会自动合并为完整结果。完整接口见接口规范中的 [TileReader](https://linxisa.github.io/PTO-C/#Reader) 和 [TileWriter](https://linxisa.github.io/PTO-C/#Writer)。

以 2 行 4 列的输入为例：

```
输入：[[1, 2, 3, 4], [5, 6, 7, 8]]
整行求和：[10, 26]
只取前两列求和：[3, 11]
只取后两列求和：[7, 15]
按行切分且每段保留完整有效列：两段分别得到 [10] 和 [26]
```

- Reader 输入以选中 Part 作为完整归约域。使用 Reader 输入时，选中列范围会改变求和范围：两段分别归约不会自动合并为整行结果。仅按行切分且每段保留完整有效列，才保持原来每行的完整归约。
- 按列切分的两组结果是局部和；接口规范没有给出把局部和合并为整行结果的方式。合并局部和会改变逐项加法的顺序，浮点逐步舍入的结果可能不同。
- 不能将逐元素 `TADD` 的分片等价性直接套在归约上。
- 使用 Reader 选取归约结果时，还需满足消费算子对片段布局和有效形状的要求。
- Writer 的输出 Part 可以有比逻辑 R×1 更宽的物理形状。写入范围由 Part 的物理大小决定，不能用 Parent 总容量代替；`first` 分配 Parent，`middle` / `last` 复用同一 Parent。
- Local Writer 只改变输出范围和发布阶段，归约域仍是所选输入 Part。
