# TSTORE

## 简介

把已定义 Local 或已发布 Shared 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。

## 示意图

![TSTORE](../../figures/TSTORE.svg)

## 数学语义

把已定义 Local 或已发布 Shared 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <GlobalMemoryView G, Readable S>
void TSTORE(G &dst, S &&src);

template <int PEMask = 15, GlobalMemoryView G, SharedReadable S>
void TSTORE(G &dst, S &&src);
```

| 参数 | 协议 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| `src`（Local） | Readable | 支持 | 支持 | 不接受 |
| `src`（Shared） | SharedReadable | 支持 | 支持 | 不接受 |

第一个重载接收 Local 源；第二个重载接收已发布 Shared 源或其 Reader 描述，`PEMask` 为编译期参与 PE 位掩码，默认 15。

### 规则地址 Atomic TSTORE

```cpp
template <int PEMask = 15, GlobalMemoryView G, Readable S>
void TSTORE_ATOMIC_ADD(G &dst, S &&src);

template <int PEMask = 15, GlobalMemoryView G, SharedReadable S>
void TSTORE_ATOMIC_ADD(G &dst, S &&src);

template <int PEMask = 15, bool PredInv = false,
          GlobalMemoryView G, Readable S, PredicateReadable P>
void TSTORE_ATOMIC_ADD(G &dst, S &&src, P &&active);
```

同族入口 `TSTORE_ATOMIC_MIN`、`TSTORE_ATOMIC_MAX`、`TSTORE_ATOMIC_AND`、`TSTORE_ATOMIC_OR`、`TSTORE_ATOMIC_XOR`、`TSTORE_ATOMIC_INC`、`TSTORE_ATOMIC_DEC` 的重载形式相同。前两个重载分别接收 Local 源与已发布 Shared 源；第三个为谓词形式，`active` 为 Local CUBE Predicate，`PredInv` 默认 `false`，为 `true` 时反选。

| 操作 | 更新规则（old 为 GM 旧值） | src 与 GM dtype | CMode |
| --- | --- | --- | --- |
| `TSTORE_ATOMIC_ADD` | `new = old + src` | FP16/BF16/FP32/FP64/S32/U32/U64 | 0 |
| `TSTORE_ATOMIC_MIN` | `new = min(old, src)` | S32/S64/U32/U64 | 1 |
| `TSTORE_ATOMIC_MAX` | `new = max(old, src)` | S32/S64/U32/U64 | 2 |
| `TSTORE_ATOMIC_AND` | `new = old & src` | U32/U64 | 3 |
| `TSTORE_ATOMIC_OR` | `new = old \| src` | U32/U64 | 4 |
| `TSTORE_ATOMIC_XOR` | `new = old ^ src` | U32/U64 | 5 |
| `TSTORE_ATOMIC_INC` | `new = old >= src ? 0 : old + 1`，src 为 limit | U32 | 6 |
| `TSTORE_ATOMIC_DEC` | `new = (old == 0 \|\| old > src) ? src : old - 1`，src 为 limit | U32 | 7 |

## 示例

### 基础用法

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

output 指向可写的 32×32 连续 float 区域，src 已定义。src 全为 3 时，GM 的 1024 个元素均写为 3。

### Shared 写回与故障边界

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

src 为已发布的 512 B Shared 值，有效元素均为 7；output 为可写且 U32 对齐的 128 元素数组。仅 PE0 写出 128 个 7。Shared Reader 的 CELL 偏移选择源，GM 视图基址单独选择目标。

### Atomic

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

memory 指向对齐的 32 个可读写 U32，src 已定义；仅 PE0 由掩码 8 参与，无其他并发访问。各 GM 元素初值为 5、src 全为 1 时，每个位置更新为 6。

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

每个函数独立调用前，将可读写且元素对齐的 memory[128] 初始化为 5，source 的全部有效元素为 1；Shared 版本的 source 已完整发布。gate 在偶数行全 1、奇数行全 0。仅 PE0 参与：shared_source 全部更新为 6；selected_rows 仅偶数行变为 6，奇数行保持 5；inverted_rows 反转所选行。载体容量：Shared 和 U32 M32 均 512 B，谓词按 PredicateCell 独立推导。

边界：mask 0 无访问；INC 的 limit 0 始终写 0，DEC 的 old 0 写 limit；同一请求若最后一个活动地址不可写，在首个原子效果前拒绝该 PE 请求。

以上示例按规范推导，未编译或运行硬件。

## 约束

| 项目 | 规则 |
| --- | --- |
| 操作数 | src 是已定义 Local 或已发布 Shared 输入，dst 是 GM 内存写目标。目标 GM 必须可写，元素类型与存储源匹配，GM 可访问范围须覆盖源有效矩形。写入有效矩形，GM 地址与行距来自 global_tensor，写入元素数由有效矩形确定；不承诺把 padding 写入 GM；源只读，不被修改 |
| dtype | 传输 dtype 同 TLOAD 的类型表。同类型传输；FP64/32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、E3M2、E2M3、E8M0；E2M1X2、E1M2X2、HiF4X2、S4X2、U4X2；S/U 8、16、32、64 |
| stride | GM 视图的元素行距换算为字节 stride 绑定 B.IOR；运行时构造的行距不得小于 cols，视图跨度须有底层存储覆盖。subview 的矩形必须在父视图内，保留行距和元素 const 属性 |
| Local 源 | 支持普通 RowMajor 及合法的 M16/M32/N8 转换，b64 按各布局专用规则检查。CUBE 源按逻辑元素转换到 GM ND 布局，不能把 CUBE 原始 CELL 排列当作普通连续矩阵。Local Reader 以 Part 有效形状写 GM，CELL 偏移不自动移动 GM 目标，调用者通过 GM subview 选择目标区域 |
| Shared 源 | 已发布、非 boxed RowMajor Shared，容量 128 B..256 KiB。`PEMask` 可为 0、1、2、4、8、12、14、15，默认 15，0 为严格 no-op；每个参与 PE 写所选源视图，mask 不自动切分源，各参与者使用自己的 GM 基址和行距。Shared Reader 保持 parent 物理行距，按视图与 parent 有效区域的交集写 GM。完整 Shared 形式是同一合同的完整区域读取 |
| CUBE 类型域 | HiF4X2 排除；M32 的 FP64/S64/U64 使用双 CELL；N8 的 U64 只用于 ND2N8 加载参数载体。普通 RowMajor 传输按普通 TLSU 类型域检查 |
| 故障 | 普通 TSTORE 在首个内存故障处停止，先前完成的写入和事件可保留；Shared 未发布时等待且无内存效果 |
| Atomic PEMask | 全部重载可取 0、1、2、4、8、12、14、15，默认 15，0 为严格 no-op；PE0/1/2/3 对应 bit3/2/1/0 |
| Atomic 源 | Local 源支持 RowMajor/M16/M32，b64 使用 RowMajor/M32；Shared 源支持已发布 RowMajor。谓词形式只允许 Local CUBE 源，`active` 的布局及有效形状与源匹配。地址由 GM 基址、行距和逻辑列计算，不接受 indexed offset；GM 访问地址须满足该元素的读写权限和对齐 |
| Atomic 提交 | 每个 GM 元素独立提交原子更新，重复地址执行多次更新，先后次序不作 lane 顺序保证；不产生 old Tile，不参与 Writer 组装。每个选中 PE 先快照源并探测本请求全部活动地址，成功后逐元素提交；未选中 PE 不读取源，谓词关闭的位置不访问 GM，未活动位置不更新 GM、不做 zero-fill。一个 PE 的失败不撤回其他 PE 已提交的更新；同一请求若最后一个活动地址不可写，在该 PE 的首个原子效果前拒绝。Reader 的偏移只选择源，GM 子区域由调用者另行指定。Shared 源未发布时等待 |
| Atomic 数值 | 整数 ADD 按目标位宽取模，MIN/MAX 按 dtype 符号比较，位运算仅使用目标有效位。浮点 ADD 逐次 RMW 按自身 dtype 使用 RN-even 并保留 subnormal；NaN 或异号无穷相加为 canonical NaN，同为负零得负零，其余精确抵消得正零；不产生数值状态写入 |

## Bundle 对照

ISA 操作 `TSTORE`：`BSTART.TSTORE`，引擎 `TLSU`、Function `1`。

普通输入绑定完整已定义 Tile；参数角色允许 Reader 时，`B.SUBVIEW` 绑定已完成 Parent、Part 容量、128 B CELL 偏移及片段有效维度。

| 重载（按声明顺序） | 参数及指令绑定 |
| --- | --- |
| 1 | GM 元素 stride 换算为 B.IOR 字节 stride；Local 转换绑定显式有效 R/C |
| 2 | GM 元素 stride 换算为 B.IOR 字节 stride；Local 转换绑定显式有效 R/C；Shared mask 0/1/2/4/8/12/14/15，PE0 对应 8 |

原子入口同样编码为 `BSTART.TSTORE` Function 1，由 `Canonicalize=1` 与各入口的 CMode 选择；RMode=0、Sat=0、Zero=0。有效行列来自源计算视图，CUBE 源转换到逻辑 ND 坐标后访问 GM。
