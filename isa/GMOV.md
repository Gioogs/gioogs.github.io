---
---
# GMOV

从当前 Core 的 peer_tid 所指定源 Bank 读取 src 的 Local 源分片，按快照语义复制到 dst 的每个 Bank 分片。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![GMOV](../figures/GMOV.svg)

## 数学语义

从 peer_tid 选择的源 Bank 分片复制到 dst 的每个 Bank 分片，分片按 [Bank 行分布](../types.md#local-tile-的-bank-行分布) 划分。dst 为 out，src 为 in，peer_tid 是架构源 Bank 选择值。源 payload 及 definedness 在调用点先快照后写入目标。

D/S 的计算视图必须为 Local Vec，dtype、物理/有效形状、布局、fractal、容量及 Bank 行分布完全相同。布局限 RowMajor、CUBE_M16/M32，接受架构已分配的非 packed 及 packed 类型；N8、Shared 不属于本入口。FP64/S64/U64 使用 RowMajor 或 CUBE_M32，M32 每逻辑列采用两个 CELL；CUBE_M16 使用非 b64 backing。

B.DIM 的三个解析值固定为 1，传输几何来自持久描述符；库不将矩形有效维度直接填入这些 B.DIM。peer_tid 是当前 Core 内 Bank 编号 0、1、2、3；多次调用允许重复选择同一源。提供值 ≥4 均在分配/请求前触发 TileLegality fault。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename S>
void GMOV(D &&dst, uint64_t peer_tid, S &&src);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `S` | `src` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `peer_tid` | in | Core 内源 Bank 编号 0..3 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |

Local 输入为 Readable，输出为 Writable；两者 Part 几何、dtype 和容量匹配。peer_tid 是普通控制参数；调用点须提供合法且已定义的源分片。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous>;
void example(V &dst, V &src) {
  GMOV(dst, uint64_t{0}, src);
}
```

本函数按单线程设备代码使用。src 已定义且与 dst 几何一致；peer_tid=0 选择 src 的 Bank0 分片，dst 的四个 Bank 分片各得到该分片在调用点的快照副本。

`V` 是[Local Tile](../terms.md#常用术语)类型。

### 边界核对

peer_tid=4 在分配/请求前拒绝。源payload及definedness在调用点先快照再写目标；dst与src为同一对象时，快照保证所选源分片先读后写。多次调用允许重复选择同一源Bank。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 数值类型 | 布局 |
| --- | --- |
| 架构已分配的非 packed 及 packed 数值类型；FP64/S64/U64 使用 RowMajor 或 CUBE_M32 | [Local Vec，布局限 RowMajor、CUBE_M16/M32；N8、Shared 不属于本入口](../transport-rules.md#gmov) |

- M32 每逻辑列采用两个 CELL；CUBE_M16 使用非 b64 backing。
- D/S 的 dtype、物理/有效形状、布局、fractal、容量及 Bank 行分布完全相同。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst`、`src` | 计算视图必须为 Local Vec，dtype、物理/有效形状、布局、fractal、容量及 Bank 行分布完全相同 |
| `peer_tid` | Core 内源 Bank 编号 0..3；提供值 ≥4 在分配/请求前触发 TileLegality fault |
| 跨 Bank 复制 | 源 payload 及 definedness 在调用点先快照再写目标；库保留源 Bank 选择与快照语义，不得绕行 GM，无法保持等价语义时拒绝调用 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Transport 公共规则](../transport-rules.md#gmov)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
