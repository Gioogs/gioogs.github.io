---
---
# TMOV

复制源 payload 及 definedness 到新目标；Local 与 Shared 方向按对应重载执行布局转换及发布。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TMOV](../figures/TMOV.svg)

## 数学语义

`TMOV` 将源操作数 `src` 的数据复制至目标操作数 `dst`，返回 `void`。源和目标的类型分别独立推导。搬运过程保持元素类型不变，不执行算术转换。

- **Local → Local**：源和目标的存储位置、物理形状、有效形状、布局及容量须一致。复制保留数据的定义状态，不会使未定义的填充区变为可读数据。
- **涉及 Shared 的搬运**：布局、形状及容量要求由搬运方向决定。支持 Local 与 Shared 之间的 RowMajor 数据搬运，以及 Local CUBE 与 Shared ND 之间的布局转换。TMOV 的 Shared 源/目标均为 Normal 区（S1–S23）；Right 区（S24–S31）仅由 FP16 TLOAD 直装，不参与 TMOV。

不能仅凭引用别名假定搬运无需分配存储。

### Local CUBE / Shared ND 转换

两种形式都要求 dtype 相同；Local 为 M16/M32，Shared 为 unboxed RowMajor。转换保持逻辑坐标及元素原始编码。N8、RCPE6M2 不支持。

| 方向 | 容量/形状 | 参与规则 |
| --- | --- | --- |
| CUBE→ND | 整块输出：源容量等于 Shared parent；Writer 输出：源容量等于 Part 容量。两者的目标列距均等于源精确物理列数 | 整块形式由一次调用发布完整 parent；组装形式经 Writer 输出描述分片提交 |
| ND→CUBE | 完整源物理行数为 16/32，源容量等于目标 | 一次调用获得完整 Local 结果，不自动分片 |

ND→CUBE 不支持 M16 b64；M32 b64 使用双 CELL 映射。Shared 源必须已发布。目标有效形状按源描述符及转换规则确定。输出 padding 写原始零，但仍不属于有效区域。

### 窗口移位（0B PAD）

0B PAD 形式没有源操作数，目标容量为 0B：不复制数据、不分配或释放 Tile，也不消耗容量与代次，只把本线程的相对编号窗口推进一个位置。提交后 #1 变为不可用的空位，原 #16 移出窗口；留下的空位不可作为源。PAD 须满足窗口的代次插入条件。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

| 重载方向 | 选择条件 |
| --- | --- |
| Local→Local | Local 输入与输出 |
| Local→Shared | Shared 目标 |
| Shared→Local ND | Shared 源、非 CUBE Local 目标 |
| Shared→Local CUBE | Shared 源、完整 Local CUBE 目标 |

```cpp
template <Writable D, Readable S>
void TMOV(D &&dst, S &&src);
```

```cpp
template <SharedWritable D, Readable S>
void TMOV(D &&dst, S &&src);
```

```cpp
template <LocalNDWritable D, SharedReadable S>
void TMOV(D &&dst, S &&src);
```

```cpp
template <FullLocalCube D, SharedReadable S>
void TMOV(D &dst, S &&src);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的目标计算视图类型；[Writable](../operand-roles.md#三类参数) 或 [SharedWritable](../types.md#shared-操作数协议) | 由实参推导 |
| `S` | `src` 的源计算视图类型；[Readable](../operand-roles.md#三类参数) 或 [SharedReadable](../types.md#shared-操作数协议) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |

### Local→Local

源与目标类型分别推导，location、dtype、物理形状、有效形状、布局和容量一致。支持 unboxed RowMajor、CUBE_M16/M32。复制保留 padding 的 definedness。

### Shared 方向

整块发布由一次调用完成；组装调用经 Writer 输出描述提交分片。源/目标布局决定 RowMajor 复制、CUBE→ND 或 ND→CUBE，源与目标 dtype 保持一致。`is_cube_layout_v<D>` 查询计算视图是否为 CUBE 布局；Shared→Local CUBE 的目标使用完整 Local M16/M32 Tile。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous>;
void example(V &dst, V &src) {
  TMOV(dst, src);
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src 有效元素全为 3 时，dst 有效元素全为 3；padding 的 definedness 按复制合同保持。

`V` 是[Local Tile](../terms.md#常用术语)类型。

### Shared→Local CUBE

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using ND = Tile<Location::Vec, float, 16, 8, BankDistribution::Contiguous>;
using Cube = VecTileM16<float, 16, 8, BankDistribution::Contiguous>;
void shared_to_cube(Cube &dst, SharedTile<ND> &src) {
  TMOV(dst, src);
}
```

src已发布、512B、有效16×8且全为3，得到相同逻辑元素的M16结果。

`ND` 是[Local Tile](../terms.md#常用术语)类型，`Cube` 是 [M16 CUBE Tile](../terms.md#常用术语)别名。

### 单线程依次提交的 Shared single

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace shared_single {
using Shape = Tile<Location::Vec, uint64_t, 4, 16, BankDistribution::Contiguous,
                   BLayout::RowMajor, 4, 8>;
using Part = Tile<Location::Vec, uint64_t, 1, 16, BankDistribution::Contiguous,
                  BLayout::RowMajor, 1, 8>;
SharedTile<Shape> publish(Shape &local, size_t part) {
  TileWriter<SharedTile<Shape>> writer;
  TMOV(writer.single<Part>(part), local);
  return writer.finish();
}
}
```

单线程依次执行四次提交，part分别为0..3，同一 Shared 目标须映射到同一个Sx与生产身份。各Local源容量512B、有效4×8，元素`(r,c)`初始化为`0x1000 + part*0x100 + r*16 + c`。本次只复制每个源第一物理行的128B范围，目标offset分别为0/1/2/3 CELL；发布后Shared有效4×8，第r行第c列为`0x1000 + r*0x100 + c`，列8..15保留未定义padding。

每个请求编码INIT_LAST；首个请求建立generation，其余请求加入同一generation，全部提交且覆盖完整后发布。调用者按顺序提交各分片，无须等待汇合。提交身份与发布规则见 [Shared Writer](../storage-boundaries.md#shared-writer)。

### Local CUBE→Shared ND

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using C = VecTileM16<float, 16, 8, BankDistribution::Contiguous>;
using N = Tile<Location::Vec, float, 16, 8, BankDistribution::Contiguous>;
using S = SharedTile<N>;
void example(S &dst, C &src) {
  TMOV(dst, src);
}
```

src 已定义且容量为 512B，Shared 目标也是 512B。本调用将 16×8 的 Local CUBE 结果转换为 Shared ND 并发布。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 方向 | 载体与容量 | 布局 |
| --- | --- | --- |
| Local→Local | location、dtype、物理形状、有效形状、布局和容量一致 | [unboxed RowMajor、CUBE_M16/M32](../transport-rules.md#tmov)；本 Local→Local 重载不接受 N8、ColumnMajor、boxed |
| CUBE→ND | 整块输出：源容量等于 Shared parent；Writer 输出：源容量等于 Part 容量 | 目标列距等于源精确物理列数 |
| ND→CUBE | 完整源物理行数为 16/32，源容量等于目标 | 一次调用获得完整 Local 结果 |

- ND→CUBE 不支持 M16 b64；M32 b64 使用双 CELL 映射。
- 转换保持逻辑坐标及元素原始编码；N8、RCPE6M2 不支持。输出 padding 写原始零，但仍不属于有效区域。
- 完整输出要求源和 Shared parent 容量相等；cell_offset 使用 128B 单位，插入范围须完全落在 parent 内。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst`、`src`（Local→Local） | location、dtype、物理形状、有效形状、布局和容量一致；复制不把未定义 padding 变成可读数据 |
| `dst`、`src`（Shared 方向） | dtype 保持一致；Shared 源必须已发布 |
| CUBE→ND 放置 | 源物理列数必须等于由源容量和 dtype 推导的精确列数；插入范围须完全落在 parent 内 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Transport 公共规则](../transport-rules.md#tmov)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
