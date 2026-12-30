---
---
# TileReader

Reader 从已完成 parent 借用只读片段；`read` 返回的片段描述可直接作为算子的 `Readable` 输入，Shared parent 的描述使用 `SharedReadable`。本页定义新接口的调用合同。

## 声明

```cpp
template <typename Parent> class TileReader {
public:
  explicit TileReader(const Parent &parent);
  TileReader(Parent &&) = delete;
  TileReader(const Parent &&) = delete;
  template <typename Part> auto read(size_t cell_offset) const;
  template <typename Part> auto read(size_t cell_offset, size_t valid_rows,
                                  size_t valid_cols) const;
};
```

## 输入输出角色

| 对象 | Readable 输入 | Writable 输出 |
| --- | --- | --- |
| 已定义普通 Tile | 是 | 是 |
| Reader.read 返回描述 | 是 | 否 |
| Writer.first/middle/last/single 返回描述 | 否 | 是 |
| Reader/Writer 本身 | 否 | 否 |

上表为 Local 数值协议；Shared Reader 描述属于 `SharedReadable`，不属于 Local `Readable`。Shared Writer 阶段描述由 `SharedWritable` 的子集 `SharedAssemblyOutput` 接受，不属于 Local `Writable`。

Reader 只借用已完成 parent；read 不复制数据，可重读、重叠读取，借用不可超出 parent 生命周期。需要保存片段描述时按值保存，不保存指向 read 返回临时对象的引用。Reader 本身可复制；parent 须为左值，不能是分片范围载体或 Writer 输出描述。未完成 Writer 无法构造 Reader，也不能转换为输入 Tile。

Writer 的阶段及 Local/Shared 区别见 [TileWriter](writer.md)，不作为 Reader 的状态机。

## Parent 与 Part 约束

Parent 须为完整的普通 Tile 或 SharedTile。Reader 借用 parent 的条件如下：

| 对象 | 条件 |
| --- | --- |
| Local Parent | 使用 CUBE 布局，具有合法有效尺寸，容量不超过 Local 上限 64 KiB |
| Shared Parent | 使用 CUBE 或无分块的 RowMajor 布局，具有合法有效尺寸，容量不超过 Shared 上限 256 KiB |
| Part | 完整普通 Tile 形状，dtype 与 Parent 一致；BFractal、SFractal 与 Parent 一致 |
| Part 容量 | 精确的 128 B～256 KiB 二次幂容量（SizeCode 1～12），且不超过 Parent 容量 |
| CUBE Parent 的 Part | `Rows` 与 Parent 的 `Rows` 相等；M32 的 64 位元素片段起点和跨度须覆盖完整 CELL 对 |
| RowMajor Parent 的 Part | 行列不超出 Parent 物理行列；起点不得跨行折行，多行片段须保持 Parent 行距 |

## 片段选择

当前接口不提供顺序片段迭代器 `fragments<Part>(count)`。调用者对每个片段显式调用 `read<Part>(cell_offset)` 或带有效行列参数的重载，自行选择 CELL 偏移。Reader 没有 first/last/finish 阶段，也不要求消费全部片段，可重读、乱序读取或中途停止。

## 示例：重读片段

```cpp
using Parent = VecTileM32<float, 32, 8, BankDistribution::Contiguous>;
using Part = VecTileM32<float, 32, 4, BankDistribution::Contiguous>;
void read_twice(Part &dst, Parent &src) {
  TileReader<Parent> reader(src);
  TADD(dst, reader.read<Part>(0), reader.read<Part>(0));
}
```

`src` 已定义，`dst` 为独立输出。两次读取同一个起始片段合法；该片段全为 3 时，输出全为 6。Reader 不消耗或修改源。

## 动态有效形状

带 valid_rows/valid_cols 的重载以元素为单位提供本次 Part 有效形状，两轴均以显式值为准，即使 Part 模板对应轴已有静态有效维度。省略这两个参数的重载使用 Part 模板的有效维度，要求两轴均非 DYNAMIC；若任一轴为 DYNAMIC，须使用显式维度重载并传入两轴。这是省略参数的重载没有运行时 Part 对象可提供维度所需的接口规则，不限制动态片段本身。不从 Parent 有效形状或 CELL 偏移猜测 Part 形状。显式维度的合法性由 subview 和消费操作检查，不额外要求与模板中的有效维度逐轴相等。物理容量、布局和迭代步长仍由 Part 类型决定。显式传入的有效行数和列数须均为正，且不超过 Part 的物理行列。违反调用合同属于未定义行为；Clang 可在编译期诊断部分常量参数错误，动态参数由调用者满足合同。

## 单片容量

偏移、Part 容量和有效行列的对应关系见[片段调用示例](fragment-geometry.md#读取一个片段)。

## 输入类型解释

对选出的 Local 数值片段调用 [reinterpret_tile](types.md#reinterpret_tile)，可保留 backing 几何与借用关系并选择消费操作的元素解释类型。Writer 输出描述不满足该接口，Shared 片段也不接受该转换。完整声明、约束和示例见[公共类型与单位](types.md#reinterpret_tile)。

## 支持的操作

在[操作索引](README.md#操作索引)选择操作，检查模板参数中的 [Readable](operand-roles.md#三类参数) 或 `SharedReadable` 角色。
