# TSTORE

把已定义 Local 或已发布 Shared 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。

> 本页的接口和示例取自待实现的规范，不是已发布 SDK 的接口。照本页示例编译失败时，先看[项目总览](../../../README.md)开头的规范状态说明。标有“说明”的内容是本站按[接口规范](https://linxisa.github.io/PTO-C/#TSTORE)的规则推导的，不是规范原文。

## 最小例子

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 32, 32>;
using G = global_tensor<float, RowMajor<32, 32>>;
void example(float *output, V &src) {
  G dst(output);
  TSTORE(dst, src);
}
```

| 项目 | 内容 |
| --- | --- |
| 输入 | Local Tile `src`，32 行 32 列的 FP32，有效元素已定义 |
| 输出 | GM 中可写的 32×32 连续 float 区域，起始地址为 `output` |
| 数据怎么变 | `src` 的有效矩形按行、列写入 GM；`src` 只读，不被修改 |
| 结果 | `src` 全为 3 时，GM 的 1024 个元素均写为 3 |

例子里的几个术语：

- Local Tile：存放在当前 PE（处理单元）的 Local 存储中的 Tile。
- 已定义：要写出的有效元素已经由产生它的操作写入了值。只声明、没有经过加载或计算的 Tile 不能作为 `src`。
- 有效矩形：由源的有效行数和有效列数围成的区域。`TSTORE` 只写有效矩形内的元素。
- `global_tensor`：用 GM 指针建立的外部矩阵视图，描述 GM 区域的基址、形状和行距，不分配内存。可写目标的元素类型不带 `const`，写成 `global_tensor<float, ...>`。元素类型带 `const` 的视图不能作为写回目标。

其他公共概念（Tile、GM、PE、CELL、`Readable` 等）在[文档导航](../README.md#公共概念)中定义。

`TSTORE(dst, src)` 的 `src` 位置要求 `Readable` 协议。`Readable` 是操作数协议，接受已定义的普通 Tile，也接受本操作支持的 Reader 片段。因此 `src` 可以直接传入，本例不需要构造 Reader。`dst` 不是 Tile，而是 GM 视图，遵守接口规范的 [GlobalMemoryView](https://linxisa.github.io/PTO-C/#CommonTypes--globalmemoryview) 协议。GM 视图不接受 Reader 片段或 Writer 输出描述。

## 数学语义

![TSTORE](../../figures/TSTORE.svg)

对普通 RowMajor 布局、非 packed 的元素类型，`src` 第 `r` 行、第 `c` 列的有效元素写到 GM 的下面这个地址，等号右边是 `src` 的逻辑元素：

```
GM[dst.base + r * row_stride_bytes + c * sizeof(element)] = src[r,c]
```

- `R`、`C` 是 `src` 的有效行数和有效列数，`0 ≤ r < R`，`0 ≤ c < C`。
- `dst.base` 是 GM 视图的起始地址，`row_stride_bytes` 是相邻两行起点之间的字节距离，`sizeof(element)` 是单个元素的字节数。
- GM 必须覆盖按上式实际写到的全部地址。

> 说明：接口规范的 `TSTORE` 页没有写出地址公式。上面的公式由该页的规则“GM 地址与行距来自 global_tensor，写入元素数由有效矩形确定”和接口规范对 GM 子视图起点的规定 `base + row * stride + col` 得到。

其余规则：

- 源是 CUBE 布局时，写出的仍然是源的逻辑元素 `[r,c]`，GM 中得到按行、列排列的矩阵，即标题中的 GM ND 排列。不能把 CUBE 的原始 CELL 排列当作普通连续矩阵写出。
- 只写有效矩形。有效矩形之外的 padding 不写回 GM。
- 传输保留元素类型，不执行算术转换。GM 中这些地址上的旧值被覆盖。函数返回 `void`。
- 源只读。源是 Shared Tile 时，它的 payload 和发布状态在写回后保持不变。

## 参数与默认值

### 重载选择

实参类型与参数列表共同决定重载选择。

| 调用形式 | 源的类型 | `PEMask` |
| --- | --- | --- |
| `TSTORE(dst, src)` | Local 源 | 没有这个模板参数 |
| `TSTORE<PEMask>(dst, src)` | 已发布的 Shared Tile，或它的 Reader 片段 | 默认 15 |

| 模板参数 | 含义 | 默认值 |
| --- | --- | --- |
| `G` | GM 视图的元素类型、基址和访问属性 | 由实参推导 |
| `S` | 源的计算视图类型 | 由实参推导 |
| `PEMask` | 编译期参与 PE 位掩码 | 15 |

| 参数 | 方向 | 含义 | 默认值 |
| --- | --- | --- | --- |
| `dst` | 输出，GM 内存 | 可写的 GM 视图，它指向的 GM 内存接收结果 | 必填 |
| `src` | 输入 | 已定义的输入计算视图 | 必填 |

### 参与写回的 PE

`PEMask` 只出现在 Shared 重载中。它是编译期参数，用位掩码选择参与写回的 PE。PE0、PE1、PE2、PE3 依次对应 bit3、bit2、bit1、bit0，对应的取值是 8、4、2、1。合法取值为 0、1、2、4、8、12、14、15。

默认值 15 表示四个 PE 全部参与。每个参与 PE 用自己收到的 `dst` 视图写出所选的源视图，掩码不把源切分给各 PE。下表对比三种写法。

| 写法 | 参与的 PE | 每个参与 PE 写的内容 | GM 结果 |
| --- | --- | --- | --- |
| 1. `TSTORE<8>(dst, src)`，`src` 是已发布的 Shared Tile | 只有 PE0 | 整个源视图 | 只有 PE0 的 `dst` 区域被写入 |
| 2. `TSTORE<15>(dst, src)`，四个 PE 在同一调用位置执行，`src` 是已发布的 Shared Tile | 四个 PE | 各自的 `dst` 视图指向的区域，内容都是整个源视图 | 每个 PE 各写一遍，共四遍 |
| 3. 四个 PE 各自执行 `TSTORE(gz, z)`，`z` 是各自的 Local Tile，`gz` 的基址是 `out + 1024 * pe` | 执行这个调用的每个 PE | 自己的 Local Tile `z` | 四段互不重叠的输出，各 1024 个元素 |

写法 1 的代码：

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Shape = Tile<Location::Vec, uint32_t, 16, 8>;
using Published = SharedTile<Shape>;
using GM = global_tensor<uint32_t, RowMajor<16, 8>>;
void store_shared(uint32_t *output, Published &src) {
  GM dst(output);
  TSTORE<8>(dst, src);
}
```

`src` 为已发布的 512 B Shared 值，有效元素均为 7；`output` 为可写且 U32 对齐的 128 元素数组。仅 PE0 写出 128 个 7。

> 说明：接口规范没有给出四个 PE 用默认掩码同时写回的示例。写法 2 的结果由接口规范的两条规则推出：“每个参与 PE 写所选源视图，mask 不自动切分源”；“各参与者使用自己的 GM 基址和行距”。四个 `dst` 的基址相同时，同一个区域被写入四遍相同的值。要让四个 PE 写四个不同的区域，由调用者给每个 PE 传入基址不同的 `dst` 视图。

写法 3 取自接口规范的编程模型页。四个 PE 各自执行 [TADD 的最小例子](TADD.md#最小例子)中的加法函数，调用时传入 `out + 1024 * pe`、`left + 1024 * pe`、`right + 1024 * pe`，其中 `pe` 是当前 PE 的编号，取 0 至 3。每个 PE 使用自己的 Local Tile，写出四段互不重叠的 GM 输出，GM 的分块由调用者传入的指针决定。协作矩阵乘的写法相同：四个 PE 各持有 16×8 的结果，写回时每块的起点是输出基址加 `128×pe` 个 float。原文见接口规范的[用 CUBE 计算矩阵乘](https://linxisa.github.io/PTO-C/#ProgrammingModel--用-cube-计算矩阵乘)。

### 行距的单位

`global_tensor` 的行距按元素给出，写回时换算成字节的行距。单位和换算的例子见 [TLOAD 的行距的单位](TLOAD.md#行距的单位)。

## 类型、布局与容量

### 可写回的元素类型

接口规范的 `TSTORE` 页规定：传输的元素类型与 `TLOAD` 的类型表相同，Local 源支持普通 RowMajor 以及合法的 M16、M32、N8 转换，Shared 源为 RowMajor。下表按源的形式分别列出。“设计允许”指接口规范允许这种组合；“当前实现可用”指某个 SDK 已经实现并能运行。接口规范不标注实现版本，“当前实现可用”一栏没有可查证的依据，全部标为待验证。

| 源的形式 | 可写回的元素类型 | 布局限制 | 设计允许 | 当前实现可用 |
| --- | --- | --- | --- | --- |
| Local 源，普通 RowMajor 布局 | FP64、FP32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E8M0；E2M1X2、E1M2X2、HiF4X2、S4X2、U4X2；S/U 8、16、32、64 | GM 视图与源的元素类型相同 | 允许 | 待验证 |
| Local 源，CUBE 布局（`CubeM16`、`CubeM32`、`CubeN8`） | 同上，但 HiF4X2 除外 | `CubeM16` 不能用于 FP64、S64、U64；`CubeM32` 的这三种类型每个逻辑列占两个 CELL；`CubeN8` 的 U64 不能写回 | 允许 | 待验证 |
| 已发布的 Shared 源 | 同普通 RowMajor 布局 | 非 boxed 的 RowMajor Shared；元素类型与 GM 视图一致 | 允许 | 待验证 |

需要单独说明的几种情况：

- FP64、S64、U64：可以作为普通 RowMajor 源或 `CubeM32` 源写回，不能作为 `CubeM16` 源写回。
- FP4 类型 E2M1X2、E1M2X2、HiF4X2：可以作为普通 RowMajor 源写回。CUBE 布局的源不支持 HiF4X2。
- `CubeN8` 布局的 U64：不能写回。接口规范把 N8 布局的 U64 限定为 ND→N8 加载的参数载体，写回的方向是 N8→ND，不在其中。

接口规范示例中出现过的 C++ 类型写法：FP32 是 `float`，FP16 是 `__half`，U32 是 `uint32_t`，U64 是 `uint64_t`。

### 容量

- Local 的单个对象分配容量为 128 B～64 KiB，Shared 为 128 B～256 KiB。
- 作为源的 Shared Tile 容量须在 128 B～256 KiB 之间。

## 约束

逐条检查下面的条件，每条只约束一件事。

| 编号 | 检查条件 | 检查时机 |
| --- | --- | --- |
| 1 | `src` 在有效矩形内的元素已定义；`src` 是 Shared Tile 时，它已完成发布 | 运行时 |
| 2 | `dst` 指向的 GM 可写 | 运行时 |
| 3 | `dst` 的元素类型与 `src` 的元素类型相同 | 编译期 |
| 4 | GM 覆盖按地址关系实际写到的全部地址，并且这些地址满足该元素的对齐要求 | 运行时 |
| 5 | `src` 的有效行数、有效列数均为正，并且不超过 `src` 的物理形状 | 取决于 `src` 是否为运行时维度 |
| 6 | `global_tensor` 的行距不小于列数，并且有底层存储覆盖 | 取决于实参是否为编译期常量 |
| 7 | 运行时构造 GM 视图时，行数、列数与类型中不是 `DYNAMIC` 的维度相等 | 运行时 |
| 8 | 用 `subview` 选择写回区域时，子矩形位于父视图内 | 运行时 |
| 9 | Shared 源是非 boxed 的 RowMajor 布局 | 编译期 |
| 10 | `PEMask` 取 0、1、2、4、8、12、14、15 之一 | 编译期 |
| 11 | Local CUBE 源的元素类型符合[可写回的元素类型](#可写回的元素类型)中的布局限制 | 编译期 |
| 12 | `src` 是 Reader 片段时，片段范围不越出它借用的 Tile | 运行时 |
| 13 | Writer 输出描述不能放在 `src` 位置 | 编译期 |

> 说明：下表的合法性按接口规范的规则推导。
>
> | 写法 | 合法性 | 原因 |
> | --- | --- | --- |
> | `TSTORE<15>(dst, src)`，`src` 是已发布的 Shared Tile | 合法 | 15 在 `PEMask` 的合法取值内 |
> | `TSTORE<3>(dst, src)`，`src` 是已发布的 Shared Tile | 不合法 | 3 不在 `PEMask` 的合法取值内 |
> | `TSTORE<0>(dst, src)`，`src` 是已发布的 Shared Tile | 合法 | 0 是严格 no-op，不产生写入 |
> | `dst` 的类型是 `global_tensor<const float, ...>` | 不合法 | 元素类型带 `const` 的视图不能作为写回目标 |
> | `src` 是 `CubeN8` 布局的 U64 源 | 不合法 | N8 布局的 U64 只用于 ND→N8 加载的参数载体 |

条件不满足时的处理：

- 类型、布局和 `PEMask` 的取值是编译期条件，静态可判定的错误由编译器诊断。
- GM 地址的有效性、对齐和访问权限由调用者保证，违反架构访问规则可能触发 fault。
- 普通 `TSTORE` 在首个内存故障处停止，先前完成的写入和事件可以保留。
- Shared 源未发布时，`TSTORE` 等待，等待期间没有内存效果。
- `TSTORE<0>` 是严格 no-op，不产生写入。

## 特殊用法

### 写回大矩阵中的一个小窗口

结果的行数、列数小于目标矩阵时，用 `subview` 在目标矩阵的 GM 视图上选出要写的矩形，再把它作为 `dst`。

> 说明：接口规范没有给出带数值的写回窗口示例。下面的例子按接口规范的 [GM 视图构造与子区域](https://linxisa.github.io/PTO-C/#CommonTypes--gm-视图构造与子区域)规则构造，表中的地址由例中的值算出。
>
> ```cpp
> #include <common/pto_tileop.hpp>
> using namespace pto;
> using V = Tile<Location::Vec, float, 4, 8, BLayout::RowMajor>;
> using Out = global_tensor<float, RowMajor<DYNAMIC, DYNAMIC>>;
> void store_window(float *out_ptr, V &src) {
>   Out output(out_ptr, 64, 128, 160);
>   auto window = output.subview(16, 32, 4, 8);
>   TSTORE(window, src);
> }
> ```
>
> `out_ptr` 指向 64 行、128 列的 FP32 矩阵，行距 160 个元素。`src` 是 4 行 8 列的结果，元素已定义。
>
> | 项 | 元素数 | 字节数 |
> | --- | --- | --- |
> | `window` 的形状 | 4 行 × 8 列 | 每行 32 B |
> | `window` 的起点 | `out_ptr + 16 × 160 + 32`，即 `out_ptr + 2592` | `out_ptr` 之后 10368 B |
> | `window` 的行距 | 160 | 640 |
>
> `subview` 的四个实参依次是行起点、列起点、行数、列数，单位是元素。它只移动基址并改变逻辑形状，保留父视图的行距。`TSTORE(window, src)` 只写大矩阵的第 16～19 行、第 32～39 列，共 32 个元素；相邻两行的起点相距 160 个元素。矩阵的其余元素不变。

### 写回 CUBE 布局的源

`TSTORE` 可以直接写回 CUBE 布局的 Local 源，GM 中得到按行、列排列的矩阵。

> 说明：下面的函数由接口规范 TMATMUL_ACC 示例中与写回有关的语句组成。
>
> ```cpp
> #include <common/pto_tileop.hpp>
> using namespace pto;
> using Acc = CubeAccumulatorM16<float, 16, 8>;
> using OutputGM = global_tensor<float, RowMajor<16, 8>>;
> void store_result(float *out, Acc &result) {
>   OutputGM gd(out);
>   TSTORE(gd, result);
> }
> ```
>
> `result` 是 `CubeM16` 布局的累加结果，`gd` 描述 GM 中 16×8 的可写区域。写回后，`out[r*8+c]` 得到 `result` 的逻辑元素 `[r,c]`，其中 `0 ≤ r < 16`、`0 ≤ c < 8`。在接口规范的示例中，初始 C 全为 0、两组 A/B 全为 1 时，16×8 个输出均为 32。

## 原子更新

`TSTORE` 用源的值覆盖 GM 中的旧值。要在旧值的基础上更新，例如把源加到 GM 已有的值上，使用规则地址原子写回接口。这是一组独立的接口，参数位置与 `TSTORE` 相同，都是 `(dst, src)`；区别是对每个 GM 元素执行一次原子的读改写。“规则地址”指 GM 地址由基址、行距和逻辑列算出，这组接口没有逐元素的索引参数。

### 更新公式与支持的元素类型

| 接口 | 更新公式（`old` 为该地址的 GM 旧值，`src` 为源在对应位置的元素） | `src` 与 GM 的元素类型 | 返回内容 |
| --- | --- | --- | --- |
| `TSTORE_ATOMIC_ADD` | `new = old + src` | FP16、BF16、FP32、FP64、S32、U32、U64 | 无 |
| `TSTORE_ATOMIC_MIN` | `new = min(old, src)` | S32、S64、U32、U64 | 无 |
| `TSTORE_ATOMIC_MAX` | `new = max(old, src)` | S32、S64、U32、U64 | 无 |
| `TSTORE_ATOMIC_AND` | `new = old & src` | U32、U64 | 无 |
| `TSTORE_ATOMIC_OR` | `new = old \| src` | U32、U64 | 无 |
| `TSTORE_ATOMIC_XOR` | `new = old ^ src` | U32、U64 | 无 |
| `TSTORE_ATOMIC_INC` | `new = old >= src ? 0 : old + 1` | U32 | 无 |
| `TSTORE_ATOMIC_DEC` | `new = (old == 0 \|\| old > src) ? src : old - 1` | U32 | 无 |

- 八个接口都返回 `void`，不产生保存旧值的 Tile，也不参与 Writer 组装。需要把旧值读回 Local Tile 时使用 MGATHER 族接口，它们按逐元素的索引地址访问 GM，见接口规范的 [GM 原子更新与归约：公共规则](https://linxisa.github.io/PTO-C/#AtomicsRules)。
- GM 视图的元素类型与 `src` 相同。
- 数值规则：整数 ADD 按目标位宽取模；MIN、MAX 按元素类型的符号比较；AND、OR、XOR 只使用目标元素类型的有效位。
- 浮点 ADD 每次读改写都按自身的元素类型使用 RN-even 舍入，并保留 subnormal。NaN 或异号无穷相加得 canonical NaN，同为负零得负零，其余精确抵消得正零。ADD 不写入数值状态。

### 重载形式

```cpp
template <int PEMask = 15, GlobalMemoryView G, Readable S>
void TSTORE_ATOMIC_ADD(G &dst, S &&src);

template <int PEMask = 15, GlobalMemoryView G, SharedReadable S>
void TSTORE_ATOMIC_ADD(G &dst, S &&src);

template <int PEMask = 15, bool PredInv = false,
          GlobalMemoryView G, Readable S, PredicateReadable P>
void TSTORE_ATOMIC_ADD(G &dst, S &&src, P &&active);
```

其余七个接口的重载形式与此相同，把名字中的 `ADD` 换成对应的操作名。

| 重载 | `src` | `active` |
| --- | --- | --- |
| Local 源 | Local 的 RowMajor、`CubeM16`、`CubeM32` 源 | 没有这个参数 |
| Shared 源 | 已发布的 RowMajor Shared Tile | 没有这个参数 |
| 谓词形式 | Local 的 `CubeM16`、`CubeM32` 源 | 必填，Local 的谓词 Tile |

| 模板参数 | 含义 | 默认值 |
| --- | --- | --- |
| `PEMask` | 编译期参与 PE 位掩码，取值规则与 `TSTORE` 的 `PEMask` 相同 | 15 |
| `PredInv` | 是否反选 `active` | `false` |

| 参数 | 方向 | 含义 | 默认值 |
| --- | --- | --- | --- |
| `dst` | GM 内存，读写 | 目标，既读出旧值，也接收更新结果 | 必填 |
| `src` | 输入 | 已定义的输入计算视图 | 必填 |
| `active` | 输入 | 谓词形式的活动元素输入，只在谓词形式中出现 | 该重载必填 |

谓词 Tile（`PredicateTile`）的每个有效逻辑位置是一个布尔条件。`PredInv` 为 `false` 时，只更新 `active` 为真的位置；为 `true` 时反选，只更新 `active` 为假的位置。不更新的位置不访问 GM，也不写零填充。谓词类型的规则见接口规范的 [Predicate 类型与分片](https://linxisa.github.io/PTO-C/#Predicate)。

### INC 与 DEC 的 limit

`TSTORE_ATOMIC_INC` 和 `TSTORE_ATOMIC_DEC` 的 `src` 不是运算量，而是上限（limit）。每个位置的 `src` 元素给出这个位置的上限。

- INC：GM 旧值小于 limit 时结果为旧值加 1；旧值大于或等于 limit 时结果为 0。
- DEC：GM 旧值在 1 到 limit 之间时结果为旧值减 1；旧值等于 0 或大于 limit 时结果为 limit。
- limit 为 0 时，INC 的结果始终为 0；DEC 在旧值为 0 时结果为 limit。

> 说明：设 limit 为 1，下表由更新公式算出。
>
> | GM 旧值 | INC 之后 | DEC 之后 |
> | --- | --- | --- |
> | 0 | 1 | 1 |
> | 1 | 0 | 0 |
> | 5 | 0 | 1 |

### 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 1, 32>;
using G = global_tensor<uint32_t, RowMajor<1, 32>>;
void example(uint32_t *memory, V &src) {
  G dst(memory);
  TSTORE_ATOMIC_ADD<8>(dst, src);
}
```

`memory` 指向对齐的 32 个可读写 U32；`src` 已定义；仅 PE0 由掩码 8 参与，无其他并发访问。各 GM 元素初值为 5、`src` 全为 1 时，每个位置更新为 6。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using SharedShape = Tile<Location::Vec, uint32_t, 32, 4>;
using Published = SharedTile<SharedShape>;
using Cube = VecTileM32<uint32_t, 32, 4>;
using Pred = PredicateTile<Cube>;
using GM = global_tensor<uint32_t, RowMajor<32, 4>>;
void shared_source(uint32_t *memory, Published &source) {
  GM dst(memory);
  TSTORE_ATOMIC_ADD<8>(dst, source);
}
void selected_rows(uint32_t *memory, Cube &source, Cube &gate) {
  GM dst(memory);
  Pred active;
  TCMPS<CmpMode::NE>(active, gate, uint32_t{0});
  TSTORE_ATOMIC_ADD<8, false>(dst, source, active);
}
void inverted_rows(uint32_t *memory, Cube &source, Cube &gate) {
  GM dst(memory);
  Pred active;
  TCMPS<CmpMode::NE>(active, gate, uint32_t{0});
  TSTORE_ATOMIC_ADD<8, true>(dst, source, active);
}
```

每个函数独立调用前，将可读写且元素对齐的 `memory[128]` 初始化为 5，`source` 的全部有效元素为 1；Shared 版本的 `source` 已完整发布。`gate` 在偶数行全 1、奇数行全 0。仅 PE0 参与：`shared_source` 全部更新为 6；`selected_rows` 仅偶数行变为 6，奇数行保持 5；`inverted_rows` 反转所选行，仅奇数行变为 6。载体容量：Shared 和 U32 M32 均 512 B，谓词按 PredicateCell 独立推导。结果按固定规范推导，编译及硬件运行未执行。

### 原子更新的约束

逐条检查下面的条件，每条只约束一件事。

| 编号 | 检查条件 | 检查时机 |
| --- | --- | --- |
| 1 | `PEMask` 取 0、1、2、4、8、12、14、15 之一 | 编译期 |
| 2 | `dst` 的元素类型与 `src` 相同 | 编译期 |
| 3 | `dst` 指向的 GM 可读、可写 | 运行时 |
| 4 | 实际访问的地址满足该元素的对齐要求 | 运行时 |
| 5 | Local 源的布局是 RowMajor、`CubeM16` 或 `CubeM32` | 编译期 |
| 6 | 64 位元素类型（FP64、S64、U64）的 Local 源只使用 RowMajor 或 `CubeM32` 布局 | 编译期 |
| 7 | Shared 源是已发布的 RowMajor Shared Tile | 发布状态在运行时 |
| 8 | 谓词形式的 `src` 是 Local CUBE 源 | 编译期 |
| 9 | `active` 的布局和有效形状与 `src` 一致 | 编译期 |
| 10 | `src` 在有效矩形内的元素已定义 | 运行时 |

条件不满足时的处理：

- 本次请求的全部活动地址在提交前探测。只要有一个活动地址不可写，这个 PE 的整个请求在第一个原子效果之前被拒绝。
- 一个 PE 的失败不撤回其他 PE 已经提交的更新。
- 未选中的 PE 不读取源，也不检查它自己的地址。
- Shared 源未发布时等待。
- `PEMask` 为 0 时没有访问。

每个 GM 元素的更新独立提交。同一个 GM 地址在一次调用中被多个位置写到时，每个位置各执行一次更新，这些更新的先后次序不保证。

## 完整声明

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <GlobalMemoryView G, Readable S>
void TSTORE(G &dst, S &&src);

template <int PEMask = 15, GlobalMemoryView G, SharedReadable S>
void TSTORE(G &dst, S &&src);
```

| 参数 | 协议 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| `src`（Local 源） | Readable | 支持 | 支持 | 不接受 |
| `src`（Shared 源） | SharedReadable | 支持 | 支持 | 不接受 |

第一个重载接收 Local 源。第二个重载接收已发布的 Shared Tile 或它的 Reader 片段，`SharedReadable` 是接受这两种值的操作数协议。`G`、`S` 分别由两个实参推导。原子写回接口的声明见[重载形式](#重载形式)。

## 分片

`src` 可以是 Reader 从一个已定义 Tile 中选出的片段。Reader 的合同见接口规范的 [TileReader](https://linxisa.github.io/PTO-C/#Reader)。Writer 输出描述不能作为 `src`。

### Local 源的片段

`TSTORE` 按 Part 的有效形状决定写出的行数和列数。Reader 的 CELL 偏移只选择源，不移动 GM 目标。写回的位置由 `dst` 视图决定，需要写到矩阵内部时用 `subview` 选择目标区域，见[写回大矩阵中的一个小窗口](#写回大矩阵中的一个小窗口)。

> 说明：接口规范没有给出 `TSTORE` 使用 Reader 片段的示例。下面的例子按接口规范的规则构造。
>
> ```cpp
> #include <common/pto_tileop.hpp>
> using namespace pto;
> using Parent = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
> using Part = Tile<Location::Vec, float, 8, 32, BLayout::RowMajor>;
> using Out = global_tensor<float, RowMajor<8, 32>>;
> void store_first_rows(float *output, Parent &src) {
>   Out dst(output);
>   TileReader<Parent> reader(src);
>   TSTORE(dst, reader.read<Part>(0));
> }
> ```
>
> `Parent` 每行有 32 个 FP32，占 128 B，也就是一个 CELL，整个 Tile 占 32 个 CELL。`Part` 是 8 行，占 8 个 CELL。`read<Part>(0)` 选出从 CELL 偏移 0 开始的 8 个 CELL，即 `src` 的第 0～7 行。`TSTORE` 把这 8 行写到 `output` 起的 256 个 float。

### Shared 源的片段

直接把已发布的 Shared Tile 交给 `TSTORE`，写出的是它的完整有效区域。用 Reader 选出子区域时，遵守下面的规则：

- `TileReader<SharedTile<Shape>>` 借用已发布的 Shared Tile。`read<Part>(cell_offset)` 以 128 B 的 CELL 为单位选择起点，Part 描述子区域的物理容量和有效形状。
- 片段范围不能越出 parent，并保持 parent 的行距。不能通过改变 Part 的列数，把子区域当作紧密排列的子列。
- `TSTORE` 写出片段与 parent 有效区域的交集。GM 起点和行距由 `dst` 视图独立提供，`PEMask` 不自动分段，也不移动 GM 地址。
- 完整规则见接口规范的 [Shared 存储合同](https://linxisa.github.io/PTO-C/#StorageBoundaries)。

以上示例取自接口规范。接口规范声明：示例未经过真实库编译、ASL 执行或硬件验证。
