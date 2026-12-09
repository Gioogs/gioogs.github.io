# TROWSUM

将输入 Tile 的每一行沿列方向求和，产生每行一个结果。

> 本页的接口和示例取自待实现的规范，不是已发布 SDK 的接口。照本页示例编译失败时，先看[项目总览](../../../README.md)开头的规范状态说明。标有“说明”的内容是本站按[接口规范](https://linxisa.github.io/PTO-C/#TROWSUM)的规则推导的，不是规范原文。

## 最小例子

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

| 项目 | 内容 |
| --- | --- |
| 输入 | GM 中 32 行 32 列的 FP32 矩阵，共 1024 个 float |
| 输出 | GM 中从 `out` 起的 32 个 float，排成 32 行 1 列 |
| 数据怎么变 | `TLOAD` 把矩阵装入 Local Tile `x`。`TROWSUM(y, x)` 把 `x` 每一行的 32 个元素相加，每行得到一个数，共 32 个，写入 `y` 的第 0 列。`TSTORE` 把 `y` 写回 `out` |
| 结果 | 输入的 1024 个 float 全为 1 时，输出的 32 个 float 全为 32 |

例子里的几个术语：

- Local Tile：存放在当前 PE（处理单元）的 Local 存储中的 Tile。
- 有效形状：Tile 中有效行数和有效列数围成的区域，只有这个区域内的元素参与计算。`x` 的有效形状是 32×32，`y` 的有效形状是 32×1。
- RowMajor：按行存放的普通矩阵布局，对应类型中的 `BLayout::RowMajor`。
- `global_tensor`：用 GM 指针建立的外部矩阵视图，描述 GM 区域的基址、形状和行距，不分配内存。

其他公共概念（Tile、GM、PE、CELL、`Readable` / `Writable` 等）在[文档导航](../README.md#公共概念)中定义。

`TROWSUM(y, x)` 的两个实参都是普通 Tile。`dst` 位置的参数协议是 `Writable`，`src` 位置的参数协议是 `Readable`。这两个协议是操作数协议，已定义的普通 Tile 既可以作为 `Readable` 输入，也可以作为 `Writable` 目标，因此本例不需要构造 Reader 或 Writer。协议的完整规则见接口规范的[操作数协议](https://linxisa.github.io/PTO-C/#OperandRoles--三类参数)，分片的写法见本页[分片](#分片)。

## 数学语义

![TROWSUM](../../figures/TROWSUM.svg)

输入的有效形状为 R×C：

```
dst[r,0] = sum(src[r,c], c = 0..C-1),  r = 0..R-1
```

- 第 `r` 行的 C 个有效元素相加，结果写入 `dst` 的第 `r` 行、第 0 列。每行得到一个数。
- 逻辑输出为 R×1，元素类型与输入相同。`TROWSUM` 不做广播，不读取 `dst` 中原有的值。
- 归约范围由源的有效列数决定。有效列数之外的 padding 不参与求和，源的物理容量不会扩大求和范围。

### 结果的物理载体

逻辑结果只有一列，结果 Tile 的物理形状通常比 R×1 大，原因有两个：

- Local 的单个对象分配容量最小是 128 B。不足 128 B 的结果也要占用 128 B 的容量。
- 结果 Tile 的物理形状由布局决定。普通 RowMajor 的行结果物理列数为 1，物理行数由目标容量和元素类型推导。CUBE 的行结果保持 CELL 布局，物理列数等于源的物理列数，物理行数是 M16 的 16 行或 M32 的 32 行。

| 源 | 逻辑结果 | 物理结果载体 | 容量 |
| --- | --- | --- | --- |
| RowMajor，FP32，有效 32 行 | 32×1 | 32×1 | 128 B |
| RowMajor，FP32，有效 20 行 | 20×1 | 32×1 | 128 B |
| `CubeM32`，FP32，源的物理列数为 256 | 32×1 | 32×256 | 32 KiB |

> 说明：第二行由接口规范的规则推导。20 个 FP32 结果占 80 B，容量向上取到 128 B；RowMajor 的物理列数为 1，128 B 容纳 32 行，所以物理形状是 32×1。对应的类型写法是 `Tile<Location::Vec, float, 32, 1, BLayout::RowMajor, 20, 1>`。

第三行对应接口规范给出的类型 `VecTileM32<float,32,256,32,1>`，它可以承载 32 个行结果，有效输出列数为 1。后续使用结果的操作必须按有效列数 1 读取结果，不能把整个物理载体都当作有效数据。用 Reader 从结果中选取片段时，片段还须满足使用它的操作对布局和有效形状的要求。用 `TSTORE` 写回时，只有有效矩形被写入 GM，见 [TSTORE](TSTORE.md)。

### 计算顺序与数值

每行从同类型的零开始，按列号递增逐项执行该元素类型的加法。整数加法按位宽取模。浮点加法逐步按该元素类型舍入，各步产生的数值状态汇总后随结果一起发布。

> 说明：下面的数值由上述规则算出，接口规范没有给出这两个例子。
>
> | 一行的有效元素 | 元素类型 | 逐步相加 | 结果 |
> | --- | --- | --- | --- |
> | `100`、`100` | S8 | 0 + 100 得 100；100 + 100 得 200，超出 S8 的范围，按 8 位取模后为 -56 | -56 |
> | `2048`、`1`、`1` | FP16 | 0 + 2048 得 2048；2048 + 1 按 FP16 舍入得 2048；2048 + 1 仍得 2048 | 2048 |
>
> FP16 在 2048 到 4095 之间相邻两个数的间隔是 2，2049 是 2048 与 2050 的中点，按舍入到偶数的规则取 2048。同样的三个元素用 FP32 相加得 2050。

## 参数与默认值

| 参数 | 方向 | 含义 | 默认值 |
| --- | --- | --- | --- |
| `dst` | 输出 | 能容纳 R 个归约结果的目标，普通结果的有效列数为 1 | 必填 |
| `src` | 输入 | 已定义的 R×C 区域 | 必填 |

`TROWSUM` 没有维度参数，也没有需要显式给出的模板参数。

### 有效行数和有效列数的来源

R 和 C 始终取自 `src`，不取自 `dst`：

- `src` 是普通 Tile 时，取它的有效行数和有效列数。静态有效维度来自类型，动态维度取对象中保存的运行时值。
- `src` 是 Reader 片段时，取本次片段描述中的有效维度。

`dst` 须能容纳 R 个结果。`TROWSUM` 的规范页没有规定更新 `dst` 的库侧有效维度，所以 `dst` 的有效形状要在调用前给出：写在类型里，或者在构造动态维度的 Tile 时给出。

> 说明：接口规范没有给出动态维度的 `TROWSUM` 示例。下面的例子按接口规范的规则构造：动态维度的 Tile 在构造时按行、列的顺序给出有效维度。
>
> ```cpp
> #include <common/pto_tileop.hpp>
> using namespace pto;
> using Input = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor, DYNAMIC, DYNAMIC>;
> using Output = Tile<Location::Vec, float, 32, 1, BLayout::RowMajor, DYNAMIC, 1>;
> using InputGM = global_tensor<const float, RowMajor<DYNAMIC, DYNAMIC>>;
> using OutputGM = global_tensor<float, RowMajor<DYNAMIC, DYNAMIC>>;
> void row_sum_tail(float *out, const float *in) {
>   Input x(20, 16);
>   Output y(20, 1);
>   InputGM gi(in, 20, 16, 16);
>   OutputGM go(out, 20, 1, 1);
>   TLOAD(x, gi);
>   TROWSUM(y, x);
>   TSTORE(go, y);
> }
> ```
>
> | 项 | 值 | 来源 |
> | --- | --- | --- |
> | `x` 的有效形状 | 20 行 16 列 | 构造时给出 |
> | 本次归约的 R、C | 20、16 | 从 `x` 读取 |
> | 逻辑结果 | 20×1 | 每行 16 个有效元素相加 |
> | `y` 的有效形状 | 20×1 | 构造时给出 |
> | `y` 的物理形状 | 32×1，占 128 B | 由容量 128 B 和 FP32 推导 |
> | 写回 GM 的元素数 | 20 | `TSTORE` 只写 `y` 的有效矩形 |
>
> `in` 指向 20 行 16 列的 FP32 矩阵。有效元素全为 1 时，20 个结果全为 16。

## 类型、布局与容量

### 元素类型

下表区分两件事：“设计允许”指接口规范允许 `TROWSUM` 使用这种组合；“当前实现可用”指某个 SDK 已经实现并能运行。接口规范不标注实现版本，“当前实现可用”一栏没有可查证的依据，全部标为待验证。

| 源的布局 | 可用的元素类型 | 结果的布局 | 设计允许 | 当前实现可用 |
| --- | --- | --- | --- | --- |
| 普通 RowMajor | FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64 | RowMajor，物理列数为 1 | 允许 | 待验证 |
| `CubeM16`、`CubeM32` | 同上；其中 FP64、S64、U64 只能用 `CubeM32` | 保持 CUBE 布局，物理列数等于源的物理列数 | 允许 | 待验证 |

- 输入和输出的元素类型必须相同。
- FP4 类型 E2M1X2、E1M2X2、HiF4X2 不在 `TROWSUM` 的元素类型列表内，不能用于行求和。它们可以由 `TLOAD` 加载进 Tile，见 [TLOAD 的可加载的元素类型](TLOAD.md#可加载的元素类型)。
- 源可以通过 `reinterpret_tile` 提供等位宽、非 packed 的元素解释；RCPE6M2 不能作为归约的 backing。`reinterpret_tile` 的合同见接口规范的[同名小节](https://linxisa.github.io/PTO-C/#CommonTypes--reinterpret_tile)。

接口规范示例中出现过的 C++ 类型写法：FP32 是 `float`，FP16 是 `__half`，S8 是 `int8_t`，U32 是 `uint32_t`。

### 容量

- Local 的单个对象分配容量为 128 B～64 KiB，归约按这个容量编码校验。
- 源的容量没有专为归约设置的上限。
- 结果的目标容量按[结果的物理载体](#结果的物理载体)中的物理形状计算。

## 约束

逐条检查下面的条件，每条只约束一件事。

| 编号 | 检查条件 | 检查时机 |
| --- | --- | --- |
| 1 | `src` 在有效区域 R×C 内的元素已定义 | 运行时 |
| 2 | R 为正 | 取决于 `src` 是否为运行时维度 |
| 3 | C 为正 | 取决于 `src` 是否为运行时维度 |
| 4 | R 不超过 `src` 的物理行数 | 取决于 `src` 是否为运行时维度 |
| 5 | C 不超过 `src` 的物理列数 | 取决于 `src` 是否为运行时维度 |
| 6 | `dst` 与 `src` 的元素类型相同 | 编译期 |
| 7 | `dst` 是与 `src` 的布局对应的结果载体：RowMajor 源用 RowMajor 结果，CUBE 源用同布局的 CUBE 结果 | 编译期 |
| 8 | `dst` 按[结果的物理载体](#结果的物理载体)的规则计算的容量能容纳 R 个结果 | 取决于 R 是否为运行时维度 |
| 9 | 普通结果的有效列数为 1 | 编译期 |
| 10 | `dst` 与 `src` 是不同的 Tile | 编译期 |
| 11 | Reader 片段只能放在 `src` 位置，Writer 输出描述只能放在 `dst` 位置 | 编译期 |
| 12 | `src` 是 Reader 片段时，它借用的 Tile 在归约完成前保持有效 | 运行时 |

条件不满足时的处理：

- `TROWSUM` 在发布结果之前预检输入是否已定义、元素编码、形状、目标容量和分配，任何一项不满足都不发布结果。
- 动态的 R、C 从 `src` 读取。调用者须保证它们在合法范围内，不能认为所有动态错误都会先被 C++ 的接口层检查出来。
- 结果有效区域之外是 padding，不应读取。默认的 Null padding 未定义；选择其他 padding 时，padding 的值由元素类型确定。

## 特殊用法

### 归约轴上只有一个有效元素

输入的有效列数为 1 时，每行只有一个元素参与求和，结果等于这个元素。接口规范的例子：沿归约轴仅有一个有效元素 2 时，结果为 2，其余物理 padding 不参与计算。这一结果由固定规范推导，编译和硬件运行未执行。

### 结果按行拼接

一次 `TROWSUM` 处理一个输入 Tile，得到 R 个结果。多块输入的行结果要放进同一个结果 Tile 时，用 Writer 的输出描述分次写入，见[Writer 输出的构造](#writer-输出的构造)。

## 完整声明

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <Writable tile_shape_out, Readable tile_shape_in>
void TROWSUM(tile_shape_out &&dst, tile_shape_in &&src);
```

| 参数 | 协议 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| `dst` | Writable | 支持 | 不接受 | 支持 |
| `src` | Readable | 支持 | 支持 | 不接受 |

普通 Tile 输出与 Writer 输出描述使用同一个 `TROWSUM`。`tile_shape_out`、`tile_shape_in` 分别由两个实参推导。Reader 和 Writer 的合同见接口规范的 [TileReader](https://linxisa.github.io/PTO-C/#Reader) 和 [TileWriter](https://linxisa.github.io/PTO-C/#Writer)。

## 分片

### Reader 输入的归约范围

`src` 可以是 Reader 从一个已定义 Tile 中选出的片段。Reader 选中的范围就是本次的归约范围，因此切分方向决定结果是否完整：

- 按行切分，并且每段保留全部有效列：每段得到它所含各行的完整结果。
- 按列切分：每段只对所选的列求和，得到部分和。两段的部分和不会自动合并成整行的结果。

> 说明：接口规范没有给出按行切分的示例。下面的例子按接口规范的规则构造。
>
> ```cpp
> #include <common/pto_tileop.hpp>
> using namespace pto;
> using Parent = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
> using Part = Tile<Location::Vec, float, 8, 32, BLayout::RowMajor>;
> using RowValue = Tile<Location::Vec, float, 32, 1, BLayout::RowMajor, 8, 1>;
> void sum_first_rows(RowValue &y, Parent &x) {
>   TileReader<Parent> reader(x);
>   TROWSUM(y, reader.read<Part>(0));
> }
> ```
>
> `Parent` 每行有 32 个 FP32，占 128 B，也就是一个 CELL，整个 Tile 占 32 个 CELL。`Part` 是 8 行，占 8 个 CELL。`read<Part>(0)` 选出 `x` 的第 0～7 行，每行保留全部 32 列。`y` 的物理形状是 32×1，有效形状是 8×1，得到 8 个结果，与对整个 `x` 求和所得结果的前 8 个相同。

> 说明：按列切分的结果由归约公式算出，接口规范没有给出这组数值。
>
> 输入有 2 行 4 列：
>
> ```
> 1  2  3  4
> 5  6  7  8
> ```
>
> | 归约的范围 | 每行参与求和的元素 | 结果 |
> | --- | --- | --- |
> | 整行，4 列 | `1,2,3,4` 和 `5,6,7,8` | 10、26 |
> | 前 2 列 | `1,2` 和 `5,6` | 3、11 |
> | 后 2 列 | `3,4` 和 `7,8` | 7、15 |
>
> 两段的结果 3、11 和 7、15 是部分和，需要再相加才得到整行的结果 10、26。下面的函数对两个已定义的 2×2 输入分别求和，再用 `TADD` 相加。
>
> ```cpp
> using Block = Tile<Location::Vec, float, 16, 2, BLayout::RowMajor, 2, 2>;
> using RowValue = Tile<Location::Vec, float, 32, 1, BLayout::RowMajor, 2, 1>;
> void sum_two_halves(RowValue &total, Block &head, Block &tail) {
>   RowValue head_sum, tail_sum;
>   TROWSUM(head_sum, head);
>   TROWSUM(tail_sum, tail);
>   TADD(total, head_sum, tail_sum);
> }
> ```
>
> `head` 的有效元素是 `[[1,2],[5,6]]`，`tail` 的有效元素是 `[[3,4],[7,8]]`。`head_sum` 为 3、11，`tail_sum` 为 7、15，`total` 为 10、26。

逐元素操作的分片等价性不能直接套用到归约上。逐元素操作（例如 `TADD`）对每个位置独立计算，沿任何方向切分输入都不改变各位置的结果。行求和只在按行切分时才保持这一性质。

### Writer 输出的构造

`dst` 可以是 Writer 的输出描述，用多次 `TROWSUM` 把各块输入的行结果写进同一个结果 Tile。

- Writer 的 Part 描述结果的几何，不能照搬输入的大小，不能因为输入是 R×C 就把输出的 Part 也定为 R×C。
- Part 的物理形状可以比逻辑的 R×1 宽。写入范围由 Part 的物理大小决定，不能用 Parent 的总容量代替。
- `first` 分配 Parent，`middle` 和 `last` 使用同一个 Parent。
- Writer 只改变输出的范围和发布阶段。归约范围仍然由所选的输入决定。

> 说明：接口规范没有给出 `TROWSUM` 使用 Writer 输出的示例。下面的例子按接口规范的规则构造。
>
> ```cpp
> #include <common/pto_tileop.hpp>
> using namespace pto;
> using Parent = Tile<Location::Vec, float, 64, 1, BLayout::RowMajor>;
> using Part = Tile<Location::Vec, float, 32, 1, BLayout::RowMajor>;
> using Input = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
> TileWriter<Parent> output;
> TROWSUM(output.first<Part>(0), x0);
> TROWSUM(output.last<Part>(1), x1);
> auto result = output.finish();
> ```
>
> `x0`、`x1` 是已定义的 32×32 输入。`Parent` 是 64×1 的结果 Tile，占 256 B，即 2 个 CELL；`Part` 是 32×1 的结果片段，占 128 B，即 1 个 CELL。第一次调用把 `x0` 的 32 个结果写在 CELL 偏移 0 处，第二次调用把 `x1` 的 32 个结果写在 CELL 偏移 1 处。两个片段互不重叠，并且覆盖整个 Parent，`finish()` 在最后一次写入后交出 64 个结果。

以上示例取自接口规范。接口规范声明：示例未经过真实库编译、ASL 执行或硬件验证。
