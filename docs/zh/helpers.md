---
---
# TileOP 辅助接口

## 分片与组装

| 入口 | 用途 |
| --- | --- |
| [TileReader](reader.md) | 按 128B CELL 偏移借用已完成 Parent 的读片段。 |
| [TileWriter](writer.md) | 使用 `first`、`middle`、`last` 或 `single` 产生输出描述，完成后用 `finish()` 取得 Parent。 |
| [操作数协议](operand-roles.md) | 查询普通 Tile、Reader 输入和 Writer 输出的可用角色。 |
| [片段位置与范围](fragment-geometry.md) | 查询有效维度、物理容量、对齐和尾片规则。 |

## 谓词与执行范围

谓词载体和比较操作见 [Predicate](predicate.md)。参与 PE 掩码与默认值见各操作页。

## Shared、运行时与块操作

Shared Parent 的容量、发布与同步见 [存储边界](storage-boundaries.md)。加载、搬运和图像展开见 [TLOAD](isa/TLOAD.md)、[TMOV](isa/TMOV.md) 和 [TIMG2COL](isa/TIMG2COL.md)。

## 矩阵后处理选项

矩阵属性、可选输出与 scale 槽见 [Options](options.md) 和 [矩阵公共规则](matrix-rules.md)。Tile、GM 视图与数值格式见 [公共类型](types.md) 和 [数值规则](numerics.md)。
