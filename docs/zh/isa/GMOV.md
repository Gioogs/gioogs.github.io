# GMOV

从当前 Core 的 peer_tid 所指定 PE 读取其 Local 源片段，复制到当前参与 PE 的目标；四个 PE 共同提供输入。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#GMOV)）。

## 指令示意图

![GMOV](../../figures/GMOV.svg)

## 数学语义

从 peer 选择的旧 Local fragment 复制到当前目标 fragment。dst 为 out，src 为 collective 提供的 in，peer_tid 是架构 peer 选择值。

D/S 的计算视图必须为 Local Vec，dtype、物理/有效形状、布局、fractal 和容量完全相同。布局限 RowMajor、CUBE_M16/M32，接受架构已分配的非 packed 及 packed 类型；N8、Shared 不属于本入口。FP64/S64/U64 使用 RowMajor 或 CUBE_M32，M32 每逻辑列采用两个 CELL；CUBE_M16 使用非 b64 backing。

B.DIM 的三个解析值固定为 1，传输几何来自持久描述符；库不将矩形有效维度直接填入这些 B.DIM。peer_tid 是当前 Core 内绝对 PE 编号 0、1、2、3，各 PE 独立提供；允许重复选择同一源。任一 PE 提供值 ≥4 均在分配/请求前触发 TileLegality fault。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <int PEMask = 15, typename D, typename S>
void GMOV(D &&dst, uint64_t peer_tid, S &&src);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `PEMask` | 编译期参与 PE 位掩码，可取 0、1、2、4、8、12、14、15；0 为严格 no-op | `15` |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |
| `S` | `src` 的类型，Local Tile | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `peer_tid` | in | Core 内绝对 PE 编号 0..3 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |

Local 输入为 Readable，输出为 Writable；两者 Part 几何、dtype 和容量匹配。PEMask 和 peer_tid 是普通控制参数。非零mask的GMOV须四PE共同到达并提供合法且就绪的输入片段。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 32, 32>;
void example(V &dst, V &src) {
  GMOV(dst, uint64_t{0}, src);
}
```

四个 PE 都调用本函数；各 PE 的 src 已定义且几何一致，输出独立，peer_tid=0。 每个 PE 得到 PE0 的 src。

`V` 是[Local Tile](../README.md#公共概念)类型。

### 边界核对

mask=0不产生目标；非零mask下任一参与collective的peer_tid=4在分配前拒绝。peer_tid=0允许四PE重复读取PE0，各源payload及definedness先快照再写目标。库接受0的设计与固定ISA保持一致。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 数值类型 | 布局 |
| --- | --- |
| 架构已分配的非 packed 及 packed 数值类型；FP64/S64/U64 使用 RowMajor 或 CUBE_M32 | [Local Vec，布局限 RowMajor、CUBE_M16/M32；N8、Shared 不属于本入口](https://linxisa.github.io/PTO-C/#TransportRules--gmov) |

- M32 每逻辑列采用两个 CELL；CUBE_M16 使用非 b64 backing。
- D/S 的 dtype、物理/有效形状、布局、fractal 和容量完全相同。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst`、`src` | 计算视图必须为 Local Vec，dtype、物理/有效形状、布局、fractal 和容量完全相同 |
| `peer_tid` | Core 内绝对 PE 编号 0..3；任一 PE 提供值 ≥4 在分配/请求前触发 TileLegality fault |
| `PEMask` | 可取 0、1、2、4、8、12、14、15；0 为严格 no-op，不读取源或分配输出；Writer 阶段须使用非零 mask |
| collective | 非零 mask 时所有四个 PE 须到达相同 collective 并使源就绪；PEMask 决定目标写入集合，源 rendezvous 仍覆盖四个 PE |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Transport 公共规则](https://linxisa.github.io/PTO-C/#TransportRules--gmov)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
