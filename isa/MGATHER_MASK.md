---
---
# MGATHER_MASK

对每个活动索引，将 `src.base + offset[r,c]` 处的元素读入 dst；mask 为 0 的位置抑制访问并按 Pad 处理输出。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![MGATHER_MASK](../figures/MGATHER_MASK.svg)

## 数学语义

非 packed 类型中，MGATHER 将 `src.base + offset[r,c]` 处的一个元素写入 dst[r,c]。packed 4-bit 类型每个索引访问一个字节，承载相邻两个 payload 元素。G 的行列步长不参与这个地址计算。MGATHER 的 dst 为 out、其余为 in。均返回 void。

mask 满足 IndexedMaskReadable：RowMajor 使用 Numeric U8；CUBE_M16/M32 支持 Numeric U8 或 PredicateCell。每个有效掩码字节为规范 0 或 1，PredicateCell 的比较 basis 独立于 payload dtype。1 执行访问；0 抑制该位置的地址生成与内存访问，gather 按 Pad 处理输出。其他掩码字节值在效果前拒绝。

Pad 是编译期常量，默认 Null；本族 Null/Zero 写入已定义零位模式，Max/Min 按 dtype 填充。MGATHER_MASK 在成功后将完整物理目标标为已定义；Null 与 Zero 均填入零位模式，包括 MASK 为 0 的位置。UE8M0 的零位模式按该格式解释为 2^-127。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。不提供访问范围时选择无 range 的重载；能给出全部访问起点的字节边界时，选择 IndexedByteRange 重载。范围不改变索引寻址语义。

```cpp
template <typename D, typename I, IndexedMaskReadable M, typename G,
          TmaPadValue Pad = TmaPadValue::Null>
void MGATHER_MASK(D &&dst, const G &src, I &&offset, M &&mask);
```

```cpp
template <typename D, typename I, IndexedMaskReadable M, typename G,
          TmaPadValue Pad = TmaPadValue::Null>
void MGATHER_MASK(D &&dst, const G &src, I &&offset, M &&mask,
                  IndexedByteRange range);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `I` | `offset` 的类型，Local Tile，字节位移载体；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `M` | `mask` 的类型，Local Tile，IndexedMaskReadable 掩码 | 由实参推导 |
| `G` | [GlobalMemoryView](../types.md#globalmemoryview) 的元素类型、基址和访问属性 | 由实参推导 |
| `Pad` | padding 方式 | `TmaPadValue::Null` |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 可读 GlobalMemoryView；提供 GM 基址和元素类型 | 必填 |
| `offset` | in | 索引 GM 字节位移 | 必填 |
| `mask` | in | 掩码输入；编码按本页重载及谓词合同 | 必填 |
| `range` | in | IndexedByteRange 字节范围，见范围合同 | 必填 |

表中「必填」适用于包含该参数的重载；按选中重载的参数列表提供实参。

`G` 满足 GlobalMemoryView，提供 GM 基址、元素类型和访问属性。`src` 是可读 GM 源。GM 元素类型须与 payload 的 dtype 匹配，不做隐式转换。`const G &` 只约束描述对象，不决定底层内存权限。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 1, 32, BankDistribution::Contiguous>;
using Mask = Tile<Location::Vec, uint8_t, 1, 128, BankDistribution::Contiguous, BLayout::RowMajor, 1, 32>;
using G = global_tensor<const uint32_t, RowMajor<1, 32>>;
void example(V &dst, const uint32_t *memory, V &offset, Mask &mask) {
  G gm(memory);
  MGATHER_MASK(dst, gm, offset, mask);
}
```

memory 指向对齐的 32 个可读 U32；offset 已按上述公式初始化，mask 全为 1；各访问地址合法，无并发写。 按 offset[0,c]=4*c 访问第 c 个 GM 元素；dst 得到对应 GM 值。

`V`、`Mask` 是[Local Tile](../terms.md#常用术语)类型，`G` 是 `global_tensor` 视图。

### 范围重载

以下函数是上例的独立调用替代；输入条件和预期结果沿用上例，每次测试从相同初值开始。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 1, 32, BankDistribution::Contiguous>;
using Mask = Tile<Location::Vec, uint8_t, 1, 128, BankDistribution::Contiguous, BLayout::RowMajor, 1, 32>;
using G = global_tensor<const uint32_t, RowMajor<1, 32>>;
void example_with_range(V &dst, const uint32_t *memory, V &offset, Mask &mask) {
  G gm(memory);
  MGATHER_MASK(dst, gm, offset, mask, IndexedByteRange{0,124});
}
```

### 边界核对

32个U32访问起点为0,4,…,124，包络完整结束于base+128；range{0,123}不覆盖最后一项，违反调用者合同。range{4,0}为常量非法范围，在实例化时报错；运行时确定的 min>max 在本请求效果前拒绝。 mask全0时不访问GM，gather的Null输出为已定义零位模式；mask字节2在效果前拒绝。 验证方式为固定规范推导；示例未编译或运行硬件。

### CUBE 谓词掩码

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = VecTileM32<uint32_t, 32, 4, BankDistribution::Contiguous>;
using P = PredicateTile<V>;
using G = global_tensor<const uint32_t, RowMajor<32, 4>>;
void cube_mask(V &dst, const uint32_t *memory, V &offset, V &selector) {
  G gm(memory);
  P mask;
  TCMPS<CmpMode::NE>(mask, selector, uint32_t{0});
  MGATHER_MASK(dst, gm, offset, mask);
}
```

selector全为1、offset[r,c]=4*(4*r+c)，memory指向128个对齐U32时，所有位置参与访问。selector全0时，GM访问全部被抑制。调用者提供已定义的输入，gather输出独立；scatter输入保持已定义。

`V` 是 [M32 CUBE Tile](../terms.md#常用术语)别名，`P` 是以 `V` 为 basis 的[谓词类型](../predicate.md)；`TCMPS` 见 [TCMPS](TCMPS.md#数学语义)。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 数据形式 | payload 有效形状 | offset 有效形状 | mask 有效形状 |
| --- | --- | --- | --- |
| 非 packed | R×C | R×C | R×C |
| packed 4-bit | R×(2C) | R×C | R×C |

- payload、offset、mask 的布局类应相同（RowMajor、CUBE_M16 或 CUBE_M32），物理列数和容量分别满足各自 dtype 的布局约束，不要求相同。
- 普通 gather 按位搬运全部已分配的数值 dtype，包括 packed 4-bit；每种 dtype 仍须满足其布局合法性，M16 排除 b64，N8 不属于本族布局。
- packed 4-bit 时一个 mask 项控制同一索引对应的整字节元素对；mask 的有效列数为 payload 的一半，不能分别屏蔽两个 nibble。
- 每个实际地址须满足非 packed payload 元素自然对齐；packed 对按一个字节访问。地址空间必须可访问且地址运算不溢出。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| `offset` | S32/U32/S64/U64；有符号值可为负；每项为相对 GM base 的字节位移 |
| `mask` | Numeric U8 或 CUBE PredicateCell；每个有效掩码字节为规范 0 或 1，其他值在效果前拒绝 |
| 实际地址 | 满足非 packed payload 元素自然对齐；地址空间必须可访问且地址运算不溢出 |
| `range` | min>max 是非法范围，常量 range 在实例化时报错，运行时 range 在本请求内存副作用前拒绝；包络两端须位于 64 位 GM 地址域且不回绕，由调用者保证 |
| 探测 | 本请求先探测全部活动地址并保存输入，再发布结果；探测错误发生在本请求内存效果和结果发布之前 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[IndexedMemory 公共规则](../indexed-memory-rules.md#mgather_mask--mscatter_mask)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
