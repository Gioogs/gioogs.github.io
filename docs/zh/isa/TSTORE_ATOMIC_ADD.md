---
---
# TSTORE_ATOMIC_ADD

按规则矩形 GM 地址逐元素原子更新：`new = old + src`，无 Local 返回值。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TSTORE_ATOMIC_ADD](../../figures/TSTORE_ATOMIC_ADD.svg)

## 数学语义

每个活动位置以旧 GM 值 `old` 执行下列更新。`src` dtype 为 FP16/BF16/FP32/FP64/S32/U32/U64，GM dtype 相同。地址由 GM base、行距和逻辑列计算，不接受 indexed offset。

```text
new = old + src
```

整数 ADD 按目标位宽取模。浮点 ADD 逐次 RMW 按自身 dtype 使用 RN-even 并保留 subnormal；NaN 或异号无穷相加为 canonical NaN，同为负零得负零，其余精确抵消得正零；不产生数值状态写入。

每个 GM 元素独立提交原子更新；重复地址执行多次更新，先后次序不作 lane 顺序保证。输出 `void`，不产生 old Tile，不参与 Writer 组装。

本操作由 BSTART.TSTORE Function1、Canonicalize=1、CMode=0 选择；RMode=0、Sat=0、Zero=0。有效行列来自源计算视图，GM 地址使用视图基址与元素行距换算后的字节 stride；CUBE 源转换到逻辑 ND 坐标后访问 GM。GM 元素类型与源相同，访问地址须满足该元素的读写权限和对齐。

每个选中 PE 先快照源并探测本请求全部活动地址，成功后逐元素提交原子更新。未选中 PE 不读取源或检查其私有地址；谓词关闭的位置不访问 GM。一个 PE 的失败不撤回其他 PE 已经提交的更新。Shared 源未发布时等待；成功提交的延迟请求保存源 generation 与 snapshot，源最后使用在请求及所需参与者完成后释放。GM 写入的跨执行者可见性遵守适用的内存顺序与同步规则。

## C++ 接口

本页按下列顺序列出全部重载；实参类型与参数列表共同决定选择。

| 重载 | `src` | `active` |
| --- | --- | --- |
| Local | Local RowMajor/M16/M32 | 无此参数 |
| Shared | 已发布 Shared RowMajor | 无此参数 |
| 谓词形式 | Local M16/M32 | 必填，Local PredicateReadable |

```cpp
template <int PEMask = 15, GlobalMemoryView G, Readable S>
void TSTORE_ATOMIC_ADD(G &dst, S &&src);

template <int PEMask = 15, GlobalMemoryView G, SharedReadable S>
void TSTORE_ATOMIC_ADD(G &dst, S &&src);

template <int PEMask = 15, bool PredInv = false,
          GlobalMemoryView G, Readable S, PredicateReadable P>
void TSTORE_ATOMIC_ADD(G &dst, S &&src, P &&active);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `PEMask` | 编译期参与 PE 位掩码，含义及可用集合按本操作合同 | 15 |
| `G` | [GlobalMemoryView](../types.md#globalmemoryview) 的元素类型、基址和访问属性 | 由实参推导 |
| `S` | 对应函数参数的计算视图类型，约束见声明；[Readable](../operand-roles.md#三类参数) 或 [SharedReadable](../types.md#shared-操作数协议) | 由实参推导 |
| `PredInv` | 谓词形式：是否反选 active | false |
| `P` | 对应函数参数的计算视图类型，约束见声明；[PredicateReadable](../predicate.md) | 由实参推导 |

| 参数 | 协议或存储角色 | 普通 Tile |
| --- | --- | --- |
| `src`（Local） | `Readable` | Local |
| `src`（Shared） | `SharedReadable` | Shared |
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
using V = Tile<Location::Vec, uint32_t, 1, 32>;
using G = global_tensor<uint32_t, RowMajor<1, 32>>;
void example(uint32_t *memory, V &src) {
  G dst(memory);
  TSTORE_ATOMIC_ADD<8>(dst, src);
}
```

`memory` 指向对齐的 32 个可读写 U32；`src` 已定义；仅 PE0 由掩码 8 参与，无其他并发访问。各 GM 元素初值为 5、`src` 全为 1 时，每个位置更新为 6。

### Shared 源与谓词重载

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

### 边界核对

mask0 无访问；INC 的 limit0 始终写 0，DEC 的 old0 写 limit；同一请求若最后一个活动地址不可写，在首个原子效果前拒绝该 PE 请求。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 载体 | 约束 |
| --- | --- |
| `src` dtype | FP16/BF16/FP32/FP64/S32/U32/U64，GM dtype 相同 |
| Local 源 | RowMajor/M16/M32，b64 使用 RowMajor/M32 |
| Shared 源 | 已发布 RowMajor |
| `active` | Local CUBE，布局及有效形状与源匹配 |

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `PEMask` | 全部重载可取 0、1、2、4、8、12、14、15；默认 15，0 为严格 no-op；PE0/1/2/3 对应 bit3/2/1/0 |
| `active` 形式 | 只允许 Local CUBE，布局及有效形状与源匹配；`PredInv` 默认 `false`，为 `true` 时反选 |
| 未活动位置 | 固定 Zero=0，不更新 GM，不做 zero-fill |
| 失败边界 | 同一请求若最后一个活动地址不可写，在首个原子效果前拒绝该 PE 请求 |

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
