---
---
# Shared 与矩阵的存储合同

Local、Shared 分片都使用 Reader/Writer 选择片段；Shared 的 generation 发布另受本页约束。支持分片不免除每个操作的布局、物理行距和容量检查。

Shared 槽位分两个区域：Normal 区（S1–S23）可按 TMOV 的布局和类型约束与 Local 搬运；Right 区（S24–S31）仅供矩阵右输入，由 FP16 TLOAD 直接装入，不参与 TMOV。需要写回 GM 的数据应保留在可写回的 Local 中，或先从 Normal 搬到 Local。

| 操作 | Reader | Writer |
| --- | --- | --- |
| Local TLOAD / TSTORE | TSTORE 的 Local 源 | TLOAD 的 Local 目标 |
| Shared TLOAD | — | TLOAD 的 Shared 组装目标 |
| TMOV Local→Shared | 按源布局检查 | Shared 分段插入，全部完成后发布 |
| TMOV Shared ND→Local ND | 已发布 Shared ND 完整对象或合法 Reader 子视图 | 支持 Local Writer；先读取为完整 Local Part 临时值，再用 Local TMOV 写入 Writer 片段 |
| TMOV Shared ND→Local CUBE | 已发布 Shared ND 完整对象或覆盖完整物理行的合法 Reader 子视图 | 目标为完整 Local CUBE Tile |
| 矩阵全族 | 按矩阵角色选择；不能把任意字节片段当作矩阵 | K 累加仍使用真实 C→D，不等同于组装 |

## Shared Reader

`TileReader<SharedTile<Shape>>` 借用已发布的 Shared generation，`read<Part>(cell_offset)` 使用 128 B 单位，Part 描述 ND 子区域的物理容量和有效形状。范围不得越界，保持 parent 行距；不能通过改变 Part 列数伪装紧密排列的子列。Normal 区的 Shared 数据需要先通过 TMOV 搬到 Local，再用 TSTORE 写回 GM。Right 区不能参与 TMOV。如需写回，请保留可写回的 Local 数据。

Shared ND→Local CUBE 读取必须覆盖连续 16/32 个完整物理行，起点为物理行边界，源行距不变；起始行不要求为 16/32 倍数。有效行数为 min(M,max(0,parent.ValidRow-origin_row))，有效列数沿用 parent，均须为正。目标精确容量推导的物理列数与源相等。目标有效形状按上述转换规则确定；不额外施加 C++ 静态模板逐轴相等的限制。

## Shared Writer

`TileWriter<SharedTile<Shape>>` 的对象保存同一 Core-wide Sx 的目标身份与几何，阶段描述透传给底层。INIT 建立 generation，后续提交可直接通过同一 Sx 执行 MIDDLE/LAST；不要求每个对象先 first 再 last。合法阶段、覆盖和发布按整个 generation 判断。single 表示 INIT_LAST，不能解释为多次提交各写一次。每个 Writer 只能绑定一次；绑定时须使用已定义的 Shared 身份，且 Writer 的有效形状须与目标匹配。

finish 仅交出该 Sx 的 SharedTile 句柄，不读取其他对象的 INIT 返回值，不增加硬件结束指令，也不完成同步或发布。持有句柄不等于 payload 已就绪；消费者必须遵守 Shared generation 的发布和读取规则。Writer 和输出描述本身不能构造 Reader；finish 不允许绕过未完成 generation 的输入限制。目标身份仍是架构 Shared 句柄；本页不定义其序列化或跨调用 ABI。详见 [Writer](writer.md#shared-writer目标身份与阶段透传)。

整块 TMOV 由一次提交发布完整 parent；组装 TMOV 通过 Writer 的阶段描述完成。所有提交须一致地描述 parent、dtype、布局及 generation，写入不重叠并形成合法最终覆盖。各次提交的 CELL 偏移可以不同。

Shared→Local 的 ND2M16/ND2M32 方向禁止 B.VIEW.DST，输出只能是完整 Local CUBE Tile，不能使用 Writer 描述；源仍允许合法 Shared Reader 子视图。

RowMajor TMOV 组装的各次提交使用一致的 parent 有效形状，Local 源物理容量及列数与 Shared parent 一致；实际片段从 Local 源第一行开始，按完整行写入。Writer Part 表达目标插入范围，不能强制它与 Local 源总容量相等。CUBE→ND 的源容量等于 Writer Part 容量；完整输出时才等于 parent。源物理列数由其 CUBE 容量精确推导，Shared parent 保持该列距；插入的字节范围为 [128*cell_offset, 128*cell_offset+PartBytes)。

## 矩阵角色

矩阵公开重载按声明使用完整 Left/Right/Acc/Bias/Scale 对象，逐角色满足 M/N/K、N8/M16/M32、scale 配对和 Shared 发布要求。

K tiling 使用已完成 C 输入和独立 D 输出，raw_acc、acc_hint 仍由 Options 指定。源 A/B 的分块可通过分别加载或受支持的 Shared 转换产生，不能用未完成 Writer 作为 C。

依据：[TMOV](isa/TMOV.md)、[TSTORE](isa/TSTORE.md)、[TLOAD](isa/TLOAD.md)。
