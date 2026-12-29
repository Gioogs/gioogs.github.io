---
---
# TSTORE_ATOMIC_AND

按规则矩形 GM 地址逐元素原子更新：`new = old & src`，无 Local 返回值。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TSTORE_ATOMIC_AND](../figures/TSTORE_ATOMIC_AND.svg)

## 数学语义

每个活动位置以旧 GM 值 `old` 执行下列更新。`src` dtype 为 U32/U64，GM dtype 相同。地址由 GM base、行距和逻辑列计算，不接受 indexed offset。

```text
new = old & src
```

位运算仅使用目标有效位。

TSTORE_ATOMIC_AND 按元素执行按位与，结果为 `old & src`。0.60 使用 CLR 实现时，库先按元素位宽对 `src` 取反，再将结果作为清位掩码提交。调用者直接传入原始 `src`。U32 中 `old=0xF0`、`src=0xCC` 时，按位与得 `0xC0`；直接把 `0xCC` 当作清位掩码提交时 CLR 得 `0x30`。

每个 GM 元素独立提交原子更新；重复地址执行多次更新，先后次序不作 lane 顺序保证。输出 `void`，不产生 old Tile，不参与 Writer 组装。

本操作采用 BSTART.TLS 的 TSTORE 形式（TLS Mode 0 Function 1），由 B.DATR 的 Canonicalize=1、CMode=3（CLR）选择。有效行列来自源计算视图，GM 地址使用视图基址与元素行距换算后的字节 stride；CUBE 源转换到逻辑 ND 坐标后访问 GM。GM 元素类型与源相同，访问地址须满足该元素的读写权限和对齐。

本请求先快照源并探测全部活动地址，成功后逐元素提交原子更新。谓词关闭的位置不访问 GM。一个请求的失败不撤回其他执行者已经提交的更新。GM 写入的跨执行者可见性遵守适用的内存顺序与同步规则。

## C++ 接口

本页按下列顺序列出全部重载；实参类型与参数列表共同决定选择。0.60 起原子族与普通 TSTORE 一致，只接收 Local 源。

| 重载 | `src` | `active` |
| --- | --- | --- |
| Local | Local RowMajor/M16/M32 | 无此参数 |
| 谓词形式 | Local M16/M32 | 必填，Local PredicateReadable |

```cpp
template <GlobalMemoryView G, Readable S>
void TSTORE_ATOMIC_AND(G &dst, S &&src);

template <bool PredInv = false,
          GlobalMemoryView G, Readable S, PredicateReadable P>
void TSTORE_ATOMIC_AND(G &dst, S &&src, P &&active);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `G` | [GlobalMemoryView](../types.md#globalmemoryview) 的元素类型、基址和访问属性 | 由实参推导 |
| `S` | 对应函数参数的计算视图类型，约束见声明；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `PredInv` | 谓词形式：是否反选 active | false |
| `P` | 对应函数参数的计算视图类型，约束见声明；[PredicateReadable](../predicate.md) | 由实参推导 |

| 参数 | 协议或存储角色 | 普通 Tile |
| --- | --- | --- |
| `src`（Local） | `Readable` | Local |
| `src`（谓词形式） | `Readable` | Local CUBE |
| `active`（谓词形式） | `PredicateReadable` | Local CUBE Predicate |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | in（GM 内存读写） | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |
| `active` | in | 谓词形式的活动元素输入 | 该重载必填 |

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 1, 32, BankDistribution::Contiguous>;
using G = global_tensor<uint32_t, RowMajor<1, 32>>;
void example(uint32_t *memory, V &src) {
  G dst(memory);
  TSTORE_ATOMIC_AND(dst, src);
}
```

`memory` 指向对齐的 32 个可读写 U32；`src` 已定义；无其他并发访问。各 GM 元素初值为 5、`src` 全为 1 时，每个位置更新为 1。

### 谓词重载

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Cube = VecTileM32<uint32_t, 32, 4, BankDistribution::Contiguous>;
using Pred = PredicateTile<Cube>;
using GM = global_tensor<uint32_t, RowMajor<32, 4>>;
void selected_rows(uint32_t *memory, Cube &source, Cube &gate) {
  GM dst(memory);
  Pred active;
  TCMPS<CmpMode::NE>(active, gate, uint32_t{0});
  TSTORE_ATOMIC_AND<false>(dst, source, active);
}
void inverted_rows(uint32_t *memory, Cube &source, Cube &gate) {
  GM dst(memory);
  Pred active;
  TCMPS<CmpMode::NE>(active, gate, uint32_t{0});
  TSTORE_ATOMIC_AND<true>(dst, source, active);
}
```

每个函数独立调用前将可读写且元素对齐的 `memory[128]` 初始化为 5，`source` 全部有效元素为 1。`gate` 在偶数行全 1、奇数行全 0。`selected_rows` 仅偶数行变为 1，奇数行保持 5；`inverted_rows` 反转所选行。载体容量：U32 M32 为 512 B，谓词按 PredicateCell 独立推导。结果按固定规范推导，编译及硬件运行未执行。

### 边界核对

仅使用目标有效位；同一请求若最后一个活动地址不可写，在首个原子效果前拒绝。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 载体 | 约束 |
| --- | --- |
| `src` dtype | U32/U64，GM dtype 相同 |
| Local 源 | RowMajor/M16/M32，b64 使用 RowMajor/M32 |
| `active` | Local CUBE，布局及有效形状与源匹配 |

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `active` 形式 | 只允许 Local CUBE，布局及有效形状与源匹配；`PredInv` 默认 `false`，为 `true` 时反选 |
| 未活动位置 | 固定 Zero=0，不更新 GM，不做 zero-fill |
| 失败边界 | 同一请求若最后一个活动地址不可写，在首个原子效果前拒绝 |

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
