---
---
# MGATHER_CAS

在每个 lane 指定的 GM 地址执行原子比较交换，将观察到的旧值写入结果 Tile。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![MGATHER_CAS](../figures/MGATHER_CAS.svg)

## 数学语义

每个有效 lane 独立执行：

```text
address = base + byteDisplacements[r,c]
atomically:
    old = memory[address]
    if old == expected[r,c]:
        memory[address] = replacement[r,c]
observedOld[r,c] = old
```

索引单位是**字节**，无隐式元素大小乘法，也不加 `r * row_stride`。输出为旧值；比较 `observedOld == expected` 可判断该 lane 是否交换成功。

原子性针对单次元素比较交换，不针对整个 Tile。多个 lane 或其他执行者访问同一地址时，各次 CAS 可以观察到不同旧值；不能假定按行列顺序执行，也不能把返回 Tile 当成同一时刻的 GM 快照。此接口不提供 memory_order 参数；不能仅凭 inline asm 的 memory clobber 推导任意跨设备的 C++ 原子顺序保证。

ISA 在提交前探测本请求的所有 active 地址；探测失败时本请求不产生原子事件、不发布旧值。其他执行者已提交的效果不回滚，成功请求中的 lane 也不构成整体原子事务。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。范围未知时选第一式。已知全部访问起点的上下界时选第二式；range 位于 validCol 后、validRow 前。

```cpp
template <typename DstTile, typename IndexTile,
          typename ExpectedTile, typename ReplacementTile>
void MGATHER_CAS(DstTile &&observedOld, uint64_t base,
                 IndexTile &&byteDisplacements, ExpectedTile &&expected,
                 ReplacementTile &&replacement,
                 uint32_t validCol, uint32_t validRow = 1);
```

```cpp
template <typename DstTile, typename IndexTile,
          typename ExpectedTile, typename ReplacementTile>
void MGATHER_CAS(DstTile &&observedOld, uint64_t base,
                 IndexTile &&byteDisplacements, ExpectedTile &&expected,
                 ReplacementTile &&replacement,
                 uint32_t validCol, IndexedByteRange range,
                 uint32_t validRow = 1);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `DstTile` | `observedOld` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `IndexTile` | `byteDisplacements` 的类型，Local Tile，字节位移载体；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `ExpectedTile` | `expected` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `ReplacementTile` | `replacement` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `observedOld` | out | 每 lane 一个交换前的 GM 值；不读取旧输出 | 必填 |
| `base` | in（GM 内存读写） | 64 位 GM 字节地址 | 必填 |
| `byteDisplacements` | in | 每 lane 相对 base 的字节位移 | 必填 |
| `expected` | in | 与旧值进行整数相等比较的值 | 必填 |
| `replacement` | in | 比较成功时写入 GM 的值 | 必填 |
| `validCol` | in | 动态列维度，单位为元素；静态列类型使用类型维度 | 必填 |
| `validRow` | in | 动态行维度，单位为元素；静态行类型使用类型维度 | 1 |
| `range` | in | 相对 base 的有符号 64 位最小/最大访问起点 | 必填 |

表中「必填」适用于包含该参数的重载；按选中重载的参数列表提供实参。

接口按 DstTile 的静态/动态维度选择分支：静态维度直接来自类型，对应的 validCol/validRow 实参不覆写它。动态维度才读取实参。传 `validCol=1` 不会把静态 32 列类型裁剪为 1 列。

min/max 是访问**起点**的闭区间，单位为字节。若 payload 宽度为 W，则整个地址包络为 `[base+min, base+max+W)`。例如 32 个连续 U32 元素的位移为 0,4,…,124，范围是 `{0,124}`。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Values = Tile<Location::Vec, uint32_t, 1, 32, BankDistribution::Contiguous, BLayout::RowMajor>;
using GM = global_tensor<uint32_t, RowMajor<1, 32>>;
using GMInput = global_tensor<const uint32_t, RowMajor<1, 32>>;

// offsets 指向 {0,4,...,124}；expect/repl 各包含 32 个值。
void cas32(uint32_t *memory, uint32_t *old_out,
           const uint32_t *offsets, const uint32_t *expect,
           const uint32_t *repl) {
  GMInput gi(offsets), ge(expect), gr(repl);
  GM go(old_out);
  Values index, expected, replacement, old;
  TLOAD(index, gi);
  TLOAD(expected, ge);
  TLOAD(replacement, gr);
  MGATHER_CAS(old, reinterpret_cast<uint64_t>(memory), index,
               expected, replacement, 32, IndexedByteRange{0, 124});
  TSTORE(go, old);
}
```

没有并发写入，memory 与 expect 全为 5、repl 全为 9 时，old_out 全为 5，memory 变为 9。若某元素原为 6，则该元素返回 6 且保持 6。

`Values` 是[Local Tile](../terms.md#常用术语)类型，`GM`、`GMInput` 是 `global_tensor` 视图；[TLOAD](TLOAD.md) 与 [TSTORE](TSTORE.md) 用于准备输入与写回结果。

### 范围重载

以下函数是上例的独立调用替代；输入条件和预期结果沿用上例，每次测试从相同初值开始。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Values = Tile<Location::Vec, uint32_t, 1, 32, BankDistribution::Contiguous, BLayout::RowMajor>;
using GM = global_tensor<uint32_t, RowMajor<1, 32>>;
using GMInput = global_tensor<const uint32_t, RowMajor<1, 32>>;

// offsets 指向 {0,4,...,124}；expect/repl 各包含 32 个值。
void cas32_without_range(uint32_t *memory, uint32_t *old_out,
           const uint32_t *offsets, const uint32_t *expect,
           const uint32_t *repl) {
  GMInput gi(offsets), ge(expect), gr(repl);
  GM go(old_out);
  Values index, expected, replacement, old;
  TLOAD(index, gi);
  TLOAD(expected, ge);
  TLOAD(replacement, gr);
  MGATHER_CAS(old, reinterpret_cast<uint64_t>(memory), index,
               expected, replacement, 32);
  TSTORE(go, old);
}
```

### 边界核对

32个U32访问起点为0,4,…,124，包络完整结束于base+128；range{0,123}不覆盖最后一项，违反调用者合同。range{4,0}为常量非法范围，在实例化时报错；运行时确定的 min>max 在本请求效果前拒绝。 原值6、expected5、replacement9时返回6且内存保持6。 验证方式为固定规范推导；示例未编译或运行硬件。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 项目 | 要求 |
| --- | --- |
| payload | observedOld、expected、replacement 同 dtype：U16、U32 或 U64 |
| index dtype | S32、U32、S64 或 U64；不要求与 payload 宽度相同 |
| 形状 | 四个计算视图具有相同逻辑有效行列，所有有效 lane 均有输入；物理列数、容量及各自 LB2 独立，不要求相同 |
| 布局 | 四个计算视图布局类相同：RowMajor、CUBE_M16 或 CUBE_M32；不支持 N8，各自满足 dtype 对应的物理布局约束 |

- 每个最终地址满足 payload 自然对齐：U16 为 2 B，U32 为 4 B，U64 为 8 B；完整元素可访问，地址运算不回绕。
- 使用独立 observedOld；实现用 early-clobber 输出避免覆盖尚未读取的输入。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `observedOld` | 每 lane 一个交换前的 GM 值；不读取旧输出；使用独立输出避免覆盖尚未读取的输入 |
| `byteDisplacements` | 每项为相对 base 的字节位移；无隐式元素大小乘法 |
| 实际地址 | 满足 payload 自然对齐；地址空间必须可访问且地址运算不回绕 |
| `range` | 常量 range 的 min>max 在实例化时报错，运行时 range 的 min>max 在本请求产生副作用前 fault，其他执行者已发生的副作用不回滚；允许负边界 |
| 原子性 | 针对单次元素比较交换，不针对整个 Tile；各次 CAS 可以观察到不同旧值 |
| 编译期检查 | payload/index dtype 和部分静态布局形状错误由 `static_assert` 拒绝；非法地址、未对齐访问和错误范围声明不能假定由 C++ wrapper 预检 |
| 探测 | ISA 在提交前探测本请求的所有 active 地址；探测失败时本请求不产生原子事件、不发布旧值 |
| 调用后的 `observedOld` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Atomics 公共规则](../atomics-rules.md)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
