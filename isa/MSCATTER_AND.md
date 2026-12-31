---
---
# MSCATTER_AND

对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old & value`。不产生 Local 旧值输出。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![MSCATTER_AND](../figures/MSCATTER_AND.svg)

## 数学语义

每个有效 lane 对 `base + index[r,c]` 执行一次原子更新。MSCATTER 族仅更新 GM，不能将 MSCATTER 当作有旧值输出的接口。

```text
new = old & value
```

0.60 的 MSCATTER 原子操作由 B.CATR 选择操作。ISA 仅提供 CLR，按 `old & ~value` 更新低元素位；库的 AND 兼容接口先按元素位宽对 `value` 取反，再以清位形式提交，调用者传入原始 `value`。U32 中 `old=0xF0`、`value=0xCC` 时 AND 得 `0xC0`，直接 CLR 得 `0x30`。

原子性属于单 lane，各 lane 分别提交更新。重复地址的 lane 全部执行，以未指定顺序逐个原子更新。没有 memory_order 参数，不能从 C++ memory clobber 推断系统级 C++ 原子同步。ISA 在提交前探测所有 active lane 的地址/读写权限并保存输入；本请求的探测错误发生在首个原子事件前。已经提交的其他执行者请求不回滚。非法类型/部分形状有编译期检查；错误地址可能触发架构 fault。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。不提供访问范围时选择无 range 的重载；能给出全部访问起点的字节边界时，选择 IndexedByteRange 重载。范围不改变索引寻址语义。

```cpp
template <typename I, typename V>
void MSCATTER_AND(uint64_t base, I &&index, V &&value,
    uint32_t validCol, uint32_t validRow = 1);
```

```cpp
template <typename I, typename V>
void MSCATTER_AND(uint64_t base, I &&index, V &&value,
    uint32_t validCol, IndexedByteRange range, uint32_t validRow = 1);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `I` | `index` 的类型，Local Tile，字节位移载体；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `V` | `value` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `base` | in（GM 内存读写） | GM 基址，字节地址；原子访问须可读写 | 必填 |
| `index` | in | 索引 GM 字节位移 | 必填 |
| `value` | in | 原子更新的数值输入 | 必填 |
| `validCol` | in | 有效列数，元素单位 | 必填 |
| `validRow` | in | 有效行数，元素单位 | 1 |
| `range` | in | IndexedByteRange 字节范围，见范围合同 | 必填 |

表中「必填」适用于包含该参数的重载；按选中重载的参数列表提供实参。

所有 Tile 为 Local，布局类一致，有效形状一致。每个访问满足 payload 自然对齐和读写权限；输入必须已定义。index 为 Local S/U32 或 S/U64，不自动乘元素宽度。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 1, 32, BankDistribution::Contiguous>;
void example(uint64_t base, V &index, V &value) {
  MSCATTER_AND(base, index, value, 32);
}
```

base 指向对齐的 32 个可读写 U32，index[0,c]=4*c；所有输入已定义，各地址不重复，无其他并发访问。 GM 原值均为 5、value 全为 1 时，更新值为 1。

`V` 是[Local Tile](../terms.md#常用术语)类型。

### 范围重载

以下函数是上例的独立调用替代；输入条件和预期结果沿用上例，每次测试从相同初值开始。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 1, 32, BankDistribution::Contiguous>;
void example_with_range(uint64_t base, V &index, V &value) {
  MSCATTER_AND(base, index, value, 32, IndexedByteRange{0,124});
}
```

### 边界核对

32个U32访问起点为0,4,…,124，包络完整结束于base+128；range{0,123}不覆盖最后一项，违反调用者合同。range{4,0}为常量非法范围，在实例化时报错；运行时确定的 min>max 在本请求效果前拒绝。 验证方式为固定规范推导；示例未编译或运行硬件。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 载体 | 约束 |
| --- | --- |
| payload dtype | U32/U64 |
| `index` | Local S/U32 或 S/U64，不自动乘元素宽度 |
| 布局 | 所有 Tile 为 Local，布局类一致，有效形状一致 |

- 每个访问满足 payload 自然对齐和读写权限；输入必须已定义。
- 源、索引各自按 dtype 分配物理列及容量。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `index` | Local S/U32 或 S/U64；有符号值可为负；每项为相对 base 的字节位移 |
| 实际地址 | 满足 payload 自然对齐；地址空间必须可访问且地址运算不回绕 |
| `range` | 常量 range 的 min>max 在实例化时报错，运行时 range 的 min>max 在本请求副作用前拒绝；包络两端须位于 64 位 GM 地址域且不回绕，由调用者保证 |
| 重复地址 | 全部执行，以未指定顺序逐个原子更新 |
| 探测 | ISA 在提交前探测所有 active lane 的地址/读写权限；探测错误发生在首个原子事件前 |

本接口同时遵守[Atomics 公共规则](../atomics-rules.md#mgather_and--mscatter_and)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
