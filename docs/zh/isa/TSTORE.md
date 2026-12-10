# TSTORE

把已定义 Local 或已发布 [Shared](../README.md#公共概念) 源的有效矩形写入 [GM](../README.md#公共概念)；CUBE 源按逻辑元素转换为 GM ND 排列。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TSTORE)）。

## 指令示意图

![TSTORE](../../figures/TSTORE.svg)

## 数学语义

普通 RowMajor、非 packed 元素的地址关系为：

```
GM[dst.base + r * row_stride_bytes + c * sizeof(element)] = src[r,c]
```

- `R`、`C` 是 `src` 的有效行数和有效列数，`0 <= r < R`，`0 <= c < C`。
- `dst.base` 是 GM 视图的起始地址，`row_stride_bytes` 是相邻两行起点之间的字节距离，`sizeof(element)` 是单个元素的字节数。

`global_tensor` 构造器的 stride 按**元素**表达，wrapper 的 `GetStrideBytes(3)` 换算为汇编所需**字节**跨度。传入 pitched 子矩阵时不能提前再乘一次元素字节数。packed 类型的地址关系按其存储格式计算，不能直接套用上面的 `sizeof(element)` 公式。普通非 packed 类型的子视图基址为 `base + row * stride + col`。packed 类型的起点必须落在可表示的完整存储单元边界；不允许通过截断字节地址静默舍弃半元素偏移。

写入有效矩形，GM 地址与行距来自 `global_tensor`，写入元素数由有效矩形确定。CUBE 形式按逻辑元素转换到 GM ND 布局；不能把 CUBE 原始 CELL 排列当作普通连续矩阵。GM dtype、可访问范围与源有效矩形必须匹配；不承诺把 padding 写入 GM。传输保留 dtype，不执行算术转换。

## C++ 接口

```cpp
using V = Tile<Location::Vec, float, 32, 32>;
using G = global_tensor<float, RowMajor<32, 32>>;
V src;
float *output;
G dst(output);
TSTORE(dst, src);
```

`src` 是输入，`dst` 是输出。普通 [Tile](../README.md#公共概念) 可以直接作为 `TSTORE` 的源：[`Readable`](../README.md#公共概念) 接受已定义普通 Tile。`dst` 是 [GM 视图](../README.md#公共概念)：[`GlobalMemoryView`](https://linxisa.github.io/PTO-C/#CommonTypes--globalmemoryview) 是 GM 内存视图的模板约束，`global_tensor<Element, Layout>` 属于该协议。目标 GM 必须可写，元素类型与存储源匹配。

实参类型与参数列表共同决定选择。

| 调用形式 | 源的类型 | `PEMask` 默认值 | 示例 |
| --- | --- | --- | --- |
| `TSTORE(dst, src)` | Local 源，协议为 `Readable` | 无此模板参数 | [`example`](#示例) |
| `TSTORE<PEMask>(dst, src)` | 已发布的 Shared 源，协议为 `SharedReadable` | 15 | [`store_shared`](#参与写回的-pe) |

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `PEMask` | 编译期参与 PE 位掩码，含义及可用集合按本操作合同 | 15 |

| 参数 | 实参 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- | --- |
| `dst` | `dst` | 输出（GM 内存） | 可写 GlobalMemoryView；其指向的 GM 内存接收结果 | 必填 |
| `src` | `src` | 输入 | 已定义的输入计算视图 | 必填 |

| 参数 | 协议或存储角色 | 普通 Tile | [Reader 片段](../README.md#公共概念) | [Writer 输出描述](../README.md#公共概念) |
| --- | --- | --- | --- | --- |
| `src` | `Readable`/`SharedReadable` | 支持 | 支持 | 不接受 |

### 参与写回的 PE

Shared 重载的 [PEMask](../README.md#公共概念) 为编译期参与 PE 选择，默认 15；各参与者使用自己的 GM 基址和行距。Shared 重载的 `PEMask` 可为 0、1、2、4、8、12、14、15；0 为严格 no-op。每个参与 PE 写所选源视图，mask 不自动切分源。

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

`src` 为已发布 512 B Shared 值，有效元素均为 7；`output` 为可写且 U32 对齐的 128 元素数组。仅 PE0 写出 128 个 7。Shared Reader 的 CELL 偏移选择源，GM 视图基址单独选择目标。此例按规范推导。

## 示例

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

`output` 指向可写的 32×32 连续 float 区域，`src` 已定义。`src` 全为 3 时，GM 的 1024 个元素均写为 3。

`V` 是 [Tile](../README.md#公共概念) 类型。`G` 是可写目标使用的 [GM 视图](../README.md#公共概念)。

## 类型、布局与容量

传输 dtype 同 [TLOAD 的类型表](TLOAD.md#类型布局与容量)。Local 支持普通 RowMajor 及合法 M16/M32/N8 转换，b64 按各布局专用规则检查；Shared 为 RowMajor。GM 视图元素行距转换为字节 B.IOR。源只读、目标只写有效矩形，padding 不写回。

| 源的形式 | 可写回的元素类型 | 布局限制 |
| --- | --- | --- |
| Local 源，普通 RowMajor | FP64/32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E8M0；E2M1X2、E1M2X2、HiF4X2、S4X2、U4X2；S/U 8、16、32、64（实现待验证） | 普通 RowMajor 传输按普通 TLSU 类型域检查。目标 GM 元素类型与存储源匹配 |
| Local 源，CUBE 布局（`CubeM16`、`CubeM32`、`CubeN8`） | CUBE↔GM 布局转换采用 `BundleCubeTransportDataTypeSupported` 的类型域：HiF4X2 排除；M32 的 FP64/S64/U64 使用双 CELL；N8 的 U64 只用于 ND2N8 加载参数载体 | Local 支持合法 M16/M32/N8 转换，b64 按各布局专用规则检查 |
| 已发布的 Shared 源 | 同 TLOAD 的类型表（实现待验证），普通 RowMajor | 非 boxed RowMajor Shared，容量 128 B～256 KiB；dtype 与 GM 一致 |

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `src` | 已定义 Local/已发布 Shared 输入 |
| `dst` | 可写 GlobalMemoryView。目标 GM 必须可写，元素类型与存储源匹配 |
| GM 范围 | GM dtype、可访问范围与源有效矩形必须匹配。GM 形状和步长约束仍按本页传输规则检查，不能仅凭满足类型协议省略地址、范围和权限要求 |
| GM 视图 | 运行时构造的 rows/cols 必须与 Layout 的非 DYNAMIC 维度相等；行距不得小于 cols，视图跨度须有底层存储覆盖。`subview` 的矩形必须在父视图内 |
| Local Reader 片段 | 以 Part 有效形状写 GM，CELL 偏移不自动移动 GM 目标；调用者通过 GM `subview` 选择目标区域 |
| Shared 源 | 已发布、非 boxed RowMajor Shared，容量 128 B～256 KiB；dtype 与 GM 一致 |
| `PEMask` | Shared 重载的 `PEMask` 可为 0、1、2、4、8、12、14、15；0 为严格 no-op |
| 内存故障 | 普通 `TSTORE` 在首个内存故障处停止，先前完成的写入和事件可保留；Shared 未发布时等待且无内存效果 |

## 原子更新

`TSTORE_ATOMIC_ADD`、`TSTORE_ATOMIC_MIN`、`TSTORE_ATOMIC_MAX`、`TSTORE_ATOMIC_AND`、`TSTORE_ATOMIC_OR`、`TSTORE_ATOMIC_XOR`、`TSTORE_ATOMIC_INC`、`TSTORE_ATOMIC_DEC` 按规则矩形 GM 地址逐元素原子更新，无 Local 返回值。地址由 GM base、行距和逻辑列计算，不接受 indexed offset。

| 接口 | 每个活动位置以旧 GM 值 `old` 执行 | `src` dtype（GM dtype 相同） |
| --- | --- | --- |
| `TSTORE_ATOMIC_ADD` | `new = old + src` | FP16/BF16/FP32/FP64/S32/U32/U64 |
| `TSTORE_ATOMIC_MIN` | `new = min(old, src)` | S32/S64/U32/U64 |
| `TSTORE_ATOMIC_MAX` | `new = max(old, src)` | S32/S64/U32/U64 |
| `TSTORE_ATOMIC_AND` | `new = old & src` | U32/U64 |
| `TSTORE_ATOMIC_OR` | `new = old \| src` | U32/U64 |
| `TSTORE_ATOMIC_XOR` | `new = old ^ src` | U32/U64 |
| `TSTORE_ATOMIC_INC` | `new = old >= src ? 0 : old + 1` | U32 |
| `TSTORE_ATOMIC_DEC` | `new = (old == 0 \|\| old > src) ? src : old - 1` | U32 |

INC/DEC 的 `src` 表示 limit。

- 整数 ADD 按目标位宽取模，MIN/MAX 按 dtype 符号比较，位运算仅使用目标有效位。
- INC 以 `src` 为 limit，`old≥limit` 时写 0；DEC 在 `old=0` 或 `old>limit` 时写 limit，否则写 `old−1`。INC 的 limit0 始终写 0，DEC 的 old0 写 limit。
- 浮点 ADD 逐次 RMW 按自身 dtype 使用 RN-even 并保留 subnormal；NaN 或异号无穷相加为 canonical NaN，同为负零得负零，其余精确抵消得正零；不产生数值状态写入。
- 每个 GM 元素独立提交原子更新；重复地址执行多次更新，先后次序不作 lane 顺序保证。输出 `void`，不产生 old Tile，不参与 Writer 组装。
- Reader 的偏移只选择源，GM 子区域由调用者另行指定。

### 重载

规则地址原子写回见接口规范的 [TSTORE_ATOMIC_ADD](https://linxisa.github.io/PTO-C/#TSTORE_ATOMIC_ADD) 及其同族入口：[TSTORE_ATOMIC_MIN](https://linxisa.github.io/PTO-C/#TSTORE_ATOMIC_MIN)、[TSTORE_ATOMIC_MAX](https://linxisa.github.io/PTO-C/#TSTORE_ATOMIC_MAX)、[TSTORE_ATOMIC_AND](https://linxisa.github.io/PTO-C/#TSTORE_ATOMIC_AND)、[TSTORE_ATOMIC_OR](https://linxisa.github.io/PTO-C/#TSTORE_ATOMIC_OR)、[TSTORE_ATOMIC_XOR](https://linxisa.github.io/PTO-C/#TSTORE_ATOMIC_XOR)、[TSTORE_ATOMIC_INC](https://linxisa.github.io/PTO-C/#TSTORE_ATOMIC_INC)、[TSTORE_ATOMIC_DEC](https://linxisa.github.io/PTO-C/#TSTORE_ATOMIC_DEC)。

```cpp
template <int PEMask = 15, GlobalMemoryView G, Readable S>
void TSTORE_ATOMIC_ADD(G &dst, S &&src);

template <int PEMask = 15, GlobalMemoryView G, SharedReadable S>
void TSTORE_ATOMIC_ADD(G &dst, S &&src);

template <int PEMask = 15, bool PredInv = false,
          GlobalMemoryView G, Readable S, PredicateReadable P>
void TSTORE_ATOMIC_ADD(G &dst, S &&src, P &&active);
```

| 重载 | `src` | `active` |
| --- | --- | --- |
| Local | Local RowMajor/M16/M32 | 无此参数 |
| Shared | 已发布 Shared RowMajor | 无此参数 |
| 谓词形式 | Local M16/M32 | 必填，Local PredicateReadable |

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `PEMask` | 编译期参与 PE 位掩码，含义及可用集合按本操作合同 | 15 |
| `G` | GlobalMemoryView 的元素类型、基址和访问属性 | 由实参推导 |
| `S` | 对应函数参数的计算视图类型，约束见声明 | 由实参推导 |
| `PredInv` | 谓词形式：是否反选 active | false |
| `P` | 对应函数参数的计算视图类型，约束见声明 | 由实参推导 |

| 参数 | 协议或存储角色 | 普通 Tile | [Reader 片段](../README.md#公共概念) | [Writer 输出描述](../README.md#公共概念) |
| --- | --- | --- | --- | --- |
| `src`（Local） | `Readable` | Local | Local Reader | 不接受 |
| `src`（Shared） | `SharedReadable` | Shared | Shared Reader | 不接受 |
| `src`（谓词形式） | `Readable` | Local CUBE | Local CUBE Reader | 不接受 |
| `active`（谓词形式） | `PredicateReadable` | Local CUBE Predicate | 对应 Predicate Reader | 不接受 |

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | 输入（GM 内存读写） | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | 输入 | 已定义的输入计算视图 | 必填 |
| `active` | 输入 | 谓词形式的活动元素输入 | 该重载必填 |

Predicate 的每个有效逻辑位置是一个布尔条件，规则见接口规范的 [Predicate 类型与分片](https://linxisa.github.io/PTO-C/#Predicate)。

### 原子更新的约束

- 全部重载的 `PEMask` 可取 0、1、2、4、8、12、14、15。默认 15，0 为严格 no-op。
- Local 源支持 RowMajor/M16/M32，b64 使用 RowMajor/M32；Shared 源支持已发布 RowMajor。
- `active` 形式只允许 Local CUBE，布局及有效形状与源匹配；`PredInv` 默认 `false`，为 `true` 时反选。未活动位置不更新 GM，不做 zero-fill。
- 有效行列来自源计算视图。GM 元素类型与源相同，访问地址须满足该元素的读写权限和对齐。
- 每个选中 PE 先快照源并探测本请求全部活动地址，成功后逐元素提交原子更新。未选中 PE 不读取源或检查其私有地址；谓词关闭的位置不访问 GM。一个 PE 的失败不撤回其他 PE 已经提交的更新。Shared 源未发布时等待。
- 同一请求若最后一个活动地址不可写，在首个原子效果前拒绝该 PE 请求。

### 原子更新的示例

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

每个函数独立调用前将可读写且元素对齐的 `memory[128]` 初始化为 5，`source` 全部有效元素为 1；Shared 版本的 `source` 已完整发布。`gate` 在偶数行全 1、奇数行全 0。仅 PE0 参与：`shared_source` 全部更新为 6；`selected_rows` 仅偶数行变为 6，奇数行保持 5；`inverted_rows` 反转所选行。载体容量：Shared 和 U32 M32 均 512 B，谓词按 PredicateCell 独立推导。结果按固定规范推导，编译及硬件运行未执行。

## 分片

Shared 分片与发布的完整要求见接口规范的 [Shared 存储合同](https://linxisa.github.io/PTO-C/#StorageBoundaries)。完整接口见接口规范中的 [TileReader](https://linxisa.github.io/PTO-C/#Reader) 和 [TileWriter](https://linxisa.github.io/PTO-C/#Writer)。

- Local Reader 以 Part 有效形状写 GM，CELL 偏移不自动移动 GM 目标；调用者通过 GM `subview` 选择目标区域。
- `TileReader<SharedTile<Shape>>` 借用已发布的 Shared generation，`read<Part>(cell_offset)` 使用 128 B 单位，Part 描述 ND 子区域的物理容量和有效形状。范围不得越界，保持 parent 行距；不能通过改变 Part 列数伪装紧密排列的子列。
- `TSTORE` 按视图与 parent 有效区域的交集写 GM，GM 地址由调用者另行选择；PEMask 不自动分段或移动 GM 地址。
- Shared Reader 保持 parent 物理行距，GM 起点及元素行距由目标视图独立提供。Shared 源的 payload 和发布状态保持。
