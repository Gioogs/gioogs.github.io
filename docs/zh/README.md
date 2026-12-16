# PTO-C TileOP 接口规范

本规范定义待实现的 `TileReader` / `TileWriter` 接口及 `Readable` / `Writable` 操作数协议。面向现有 0.59 SDK 编写内核时，请查阅 [0.59 实现手册](https://linxisa.github.io/PTO-C/0.59/)。

操作页在[操作索引](#操作索引)中按类别列出，每个操作一页。本站的内容范围和维护状态见[项目总览](../../README.md)。

## 文档目录

| 入口 | 内容 |
| --- | --- |
| [操作索引](#操作索引) | 按功能查询 131 个操作页和 271 条重载。 |
| [变体索引](variants.md) | Writer 输出及需要显式选择的操作变体。 |
| [辅助接口](helpers.md) | 分片读取、分阶段写入、公共类型与选项。 |
| [Reader](reader.md) · [Writer](writer.md) | 公开声明、动态形状、迭代器和完整示例。 |
| [编程模型](programming-model.md) | 单 PE 算子、四 PE 协作、CUBE 矩阵乘和 FP4 Attention 分片。 |
| [公共类型与单位](types.md) · [片段位置与范围](fragment-geometry.md) | Tile 形状、存储容量、CELL 偏移和 Reader/Writer 范围。 |
| [操作数协议](operand-roles.md) · [存储边界](storage-boundaries.md) | 参数角色、生命周期和 Shared 发布合同。 |

## 公共参考

- [Reader · 分片输入](reader.md)、[Writer · 组装输出](writer.md)：定义分片及迭代器合同。
- [参数角色](operand-roles.md)、[片段位置与范围](fragment-geometry.md)、[存储与发布](storage-boundaries.md)：逐类形状、谓词和发布合同。
- [公共类型](types.md)、[Options](options.md)、[谓词](predicate.md)、[数值规则](numerics.md)。
- [逐元素规则](elementwise-rules.md)、[标量规则](scalar-rules.md)、[归约规则](reduction-rules.md)、[广播规则](broadcast-rules.md)、[比较与转换规则](compare-convert-rules.md)、[布局规则](layout-rules.md)、[传输规则](transport-rules.md)、[索引访存规则](indexed-memory-rules.md)、[原子规则](atomics-rules.md)、[矩阵规则](matrix-rules.md)、[不规则操作规则](irregular-rules.md)：各族共享参数、形状、类型、别名规则和示例；从算子页进入即可。

## 版本与阅读约定

公开头文件为 `<common/pto_tileop.hpp>`，命名空间为 `pto`。Reader 从已定义的 Parent 借用片段，Writer 在计算操作消费输出描述时执行组装阶段。完成后通过 `finish()` 取得 Parent。GM 内存视图的 `subview` 仍见 [公共类型](types.md)。

接口按 [#362 固定修改稿](https://github.com/mouliangyu/Linx-TileOP-API/tree/91e1be62bf6f909e20cae4b2c98dddd5823e9a64/docs/reader-writer-design)更新；Reader/Writer 设计讨论见 [#335](https://github.com/LinxISA/Linx-TileOP-API/issues/335)。语义基线为 [LinxISA 0.59.1](https://github.com/LinxISA/linx-isa/tree/7c658a8ce0ff89c1a7e0dd6ca47c9858aa062b27) 锁定的 [PTO ISA](https://github.com/PTO-ISA/pto-spec/tree/a89a53d48f5708328be609fe2e6296ac8bdb4bc2)，数值依据 [pto-hardware-numeric-0.59.1-ieee-v1](https://github.com/PTO-ISA/pto-spec/blob/a89a53d48f5708328be609fe2e6296ac8bdb4bc2/spec/hardware-conformance-profile.json)。

形状、容量、片段范围和编程模型按 [#347](https://github.com/LinxISA/Linx-TileOP-API/issues/347) 的文档修订更新。

## 核对与反馈

逐重载的语义核对记录见 [合同台账](https://github.com/mouliangyu/Linx-TileOP-API/blob/91e1be62bf6f909e20cae4b2c98dddd5823e9a64/docs/reader-writer-design/LinxISA/TileOpContractLedger.md)。本次发布核对了 271 条声明与台账指纹：269 条闭合，2 条 Shared 提交身份记录待核实。结构检查覆盖 131 个操作页和 21 个公共参考页，另保留编程模型页。示例未经过真实库编译、ASL 执行或硬件验证。

[TLOAD](isa/TLOAD.md)和 [TMOV](isa/TMOV.md) 的普通 Shared TLSU 跨调用点提交映射仍待核实。

本次传输入口与结构整理见 [整理与复核记录](https://github.com/mouliangyu/Linx-TileOP-API/blob/91e1be62bf6f909e20cae4b2c98dddd5823e9a64/docs/reader-writer-design/LinxISA/TileOpInterfaceConsolidation.md)，完整范围见 [覆盖及验证记录](https://github.com/mouliangyu/Linx-TileOP-API/blob/91e1be62bf6f909e20cae4b2c98dddd5823e9a64/docs/reader-writer-design/LinxISA/TileOpManualCoverage.md)。

## 操作索引

### 逐元素（24 项）

| 操作 | 用途 |
| --- | --- |
| [TABS](isa/TABS.md) | 逐元素计算 `dst[r,c] = abs(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TADD](isa/TADD.md) | 将两个 Local Tile 的对应有效元素相加，写入目标 Tile。 |
| [TAND](isa/TAND.md) | 对有效区域逐元素计算 `dst[r,c] = x & y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TDIV](isa/TDIV.md) | 对有效区域逐元素计算 `dst[r,c] = x/y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TEXP](isa/TEXP.md) | 逐元素计算 `dst[r,c] = exp(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TEXPDIF](isa/TEXPDIF.md) | 逐元素计算 `dst[r,c] = exp(src0[r,c]-src1[r,c])`，不读取旧 `dst`。 |
| [TFMA](isa/TFMA.md) | 逐元素计算 `dst[r,c] = src0[r,c]*src1[r,c]+src2[r,c]`，不读取旧 dst。 |
| [TLOG](isa/TLOG.md) | 逐元素计算 `dst[r,c] = log(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TMAX](isa/TMAX.md) | 对有效区域逐元素计算 `dst[r,c] = max(x,y)`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TMIN](isa/TMIN.md) | 对有效区域逐元素计算 `dst[r,c] = min(x,y)`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TMUL](isa/TMUL.md) | 对有效区域逐元素计算 `dst[r,c] = x*y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TNEG](isa/TNEG.md) | 逐元素计算 `dst[r,c] = -x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TNOT](isa/TNOT.md) | 逐元素计算 `dst[r,c] = ~x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TOR](isa/TOR.md) | 对有效区域逐元素计算 `dst[r,c] = x \| y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TRECIP](isa/TRECIP.md) | 逐元素计算 `dst[r,c] = 1/x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TRELU](isa/TRELU.md) | 逐元素计算 `dst[r,c] = max(x,0)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TREM](isa/TREM.md) | 对有效区域逐元素计算 `dst[r,c] = mod(x, y)`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TRSQRT](isa/TRSQRT.md) | 逐元素计算 `dst[r,c] = 1/sqrt(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TSEL](isa/TSEL.md) | 按谓词 Tile 或 GPR 位掩码逐元素选择：`dst[r,c] = mask[r,c] ? when_true[r,c] : when_false[r,c]`。 |
| [TSHL](isa/TSHL.md) | 对有效区域逐元素计算 `dst[r,c] = x << y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TSHR](isa/TSHR.md) | 对有效区域逐元素计算 `dst[r,c] = x >> y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TSQRT](isa/TSQRT.md) | 逐元素计算 `dst[r,c] = sqrt(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TSUB](isa/TSUB.md) | 对有效区域逐元素计算 `dst[r,c] = x-y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TXOR](isa/TXOR.md) | 对有效区域逐元素计算 `dst[r,c] = x ^ y`，其中 x=src0[r,c]、y=src1[r,c]。 |

### 标量（14 项）

| 操作 | 用途 |
| --- | --- |
| [TADDS](isa/TADDS.md) | 计算 `dst[r,c] = x+s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TANDS](isa/TANDS.md) | 计算 `dst[r,c] = x & s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TDIVS](isa/TDIVS.md) | 计算 `dst[r,c] = x/s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TEXPANDS](isa/TEXPANDS.md) | 将目标有效区域的每个元素设为 s，不读取旧 dst；这是标量填充。 |
| [TMAXS](isa/TMAXS.md) | 计算 `dst[r,c] = max(x,s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TMINS](isa/TMINS.md) | 计算 `dst[r,c] = min(x,s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TMULS](isa/TMULS.md) | 计算 `dst[r,c] = x*s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TORS](isa/TORS.md) | 计算 `dst[r,c] = x \| s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TREMS](isa/TREMS.md) | 计算 `dst[r,c] = mod(x, s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSELS](isa/TSELS.md) | 计算 `dst[r,c] = predicate[r,c] ? src_true[r,c] : false_scalar`，不读取旧 dst。 |
| [TSHLS](isa/TSHLS.md) | 计算 `dst[r,c] = x << s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSHRS](isa/TSHRS.md) | 计算 `dst[r,c] = x >> s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSUBS](isa/TSUBS.md) | 计算 `dst[r,c] = x-s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TXORS](isa/TXORS.md) | 计算 `dst[r,c] = x ^ s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |

### 规约（12 项）

| 操作 | 用途 |
| --- | --- |
| [TCOLARGMAX](isa/TCOLARGMAX.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最大值的索引。 |
| [TCOLARGMIN](isa/TCOLARGMIN.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最小值的索引。 |
| [TCOLMAX](isa/TCOLMAX.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最大值。 |
| [TCOLMIN](isa/TCOLMIN.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最小值。 |
| [TCOLPROD](isa/TCOLPROD.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存积。 |
| [TCOLSUM](isa/TCOLSUM.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存和。 |
| [TROWARGMAX](isa/TROWARGMAX.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最大值的索引。 |
| [TROWARGMIN](isa/TROWARGMIN.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最小值的索引。 |
| [TROWMAX](isa/TROWMAX.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最大值。 |
| [TROWMIN](isa/TROWMIN.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最小值。 |
| [TROWPROD](isa/TROWPROD.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存积。 |
| [TROWSUM](isa/TROWSUM.md) | 将输入 Tile 的每一行沿列方向求和，产生每行一个结果。 |

### 广播（16 项）

| 操作 | 用途 |
| --- | --- |
| [TCOLEXPAND](isa/TCOLEXPAND.md) | 计算 `dst[r,c] = v`；v=src[0,c]。 |
| [TCOLEXPANDADD](isa/TCOLEXPANDADD.md) | 计算 `dst[r,c] = x+v`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDDIV](isa/TCOLEXPANDDIV.md) | 计算 `dst[r,c] = x/v`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDEXPDIF](isa/TCOLEXPANDEXPDIF.md) | 计算 `dst[r,c] = exp(x-v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMAX](isa/TCOLEXPANDMAX.md) | 计算 `dst[r,c] = max(x,v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMIN](isa/TCOLEXPANDMIN.md) | 计算 `dst[r,c] = min(x,v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMUL](isa/TCOLEXPANDMUL.md) | 计算 `dst[r,c] = x*v`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDSUB](isa/TCOLEXPANDSUB.md) | 计算 `dst[r,c] = x-v`；x=src0[r,c]，v=src1[0,c]。 |
| [TROWEXPAND](isa/TROWEXPAND.md) | 计算 `dst[r,c] = v`；v=src[r,slot]。 |
| [TROWEXPANDADD](isa/TROWEXPANDADD.md) | 计算 `dst[r,c] = x+v`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDDIV](isa/TROWEXPANDDIV.md) | 计算 `dst[r,c] = x/v`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDEXPDIF](isa/TROWEXPANDEXPDIF.md) | 计算 `dst[r,c] = exp(x-v)`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDMAX](isa/TROWEXPANDMAX.md) | 计算 `dst[r,c] = max(x,v)`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDMIN](isa/TROWEXPANDMIN.md) | 计算 `dst[r,c] = min(x,v)`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDMUL](isa/TROWEXPANDMUL.md) | 计算 `dst[r,c] = x*v`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDSUB](isa/TROWEXPANDSUB.md) | 计算 `dst[r,c] = x-v`；x=src0[r,c]，v=src1[r,slot]。 |

### 比较与转换（3 项）

| 操作 | 用途 |
| --- | --- |
| [TCMP](isa/TCMP.md) | 对每个有效位置按 Mode 比较 src0 与 src1，将布尔结果写入 Predicate 输出。 |
| [TCMPS](isa/TCMPS.md) | 对每个有效位置按 Mode 比较 src 与标量 s；Tile 重载产生 Predicate 输出，GPR 重载返回编码后的 uint64_t 掩码。 |
| [TCVT](isa/TCVT.md) | 按 RMode 将 src 的元素数值转换为目标 dtype；同类型浮点的显式舍入模式按舍入到整数值的专用规则执行。 |

### 序列与 Local 索引（7 项）

| 操作 | 用途 |
| --- | --- |
| [TCI](isa/TCI.md) | 生成序列 `dst[r,c] = s+c（descending=0）或 s-c（descending=1）`，不读取旧 dst。 |
| [TCI_2D](isa/TCI_2D.md) | 生成序列 `dst[r,c] = s+r*row_step+c*col_step`，不读取旧 dst。 |
| [TCI_COL](isa/TCI_COL.md) | 生成序列 `dst[r,c] = s+c`，不读取旧 dst。 |
| [TCI_ROW](isa/TCI_ROW.md) | 生成序列 `dst[r,c] = s+r`，不读取旧 dst。 |
| [TGATHER](isa/TGATHER.md) | 计算 `dst[r,c] = src[off[r,c],c]`；off 的单位是 Local 逻辑行号。 |
| [TSCATTER](isa/TSCATTER.md) | 先将目标物理存储初始化为全零位，再执行 `dst[off[r,c],c] = src[r,c]`；不读取旧 dst。 |
| [TTRI](isa/TTRI.md) | 生成下三角矩阵 `dst[r,c] = (c <= r ? 1 : 0)`，对角线偏移为 0。 |

### 重排（5 项）

| 操作 | 用途 |
| --- | --- |
| [TGPR2T](isa/TGPR2T.md) | 将四个 GPR 中的谓词位按行打包为 U8 Tile。 |
| [TPACK](isa/TPACK.md) | 对每个 raw 32-bit word，从 src0 的低位取 W0 字节，再在更高位置拼接 src1 的低 W1 字节，其余高位清零。 |
| [TPERMUTE](isa/TPERMUTE.md) | 按局部字节表索引，从两个 CUBE 输入选择字节组成输出。 |
| [TSHUF](isa/TSHUF.md) | 按 controls 和 control 在每个行 segment 内选择来源行，列及 word 位置不变；越界按 SELF 或 ZERO 处理。 |
| [TUNPACK](isa/TUNPACK.md) | 从每个源 raw word 的 byte offset 处取 byte count 个字节，右对齐并零扩展到输出 word。 |

### 传输（5 项）

| 操作 | 用途 |
| --- | --- |
| [GMOV](isa/GMOV.md) | 从当前 Core 的 peer_tid 所指定 PE 读取其 Local 源片段，复制到当前参与 PE 的目标；四个 PE 共同提供输入。 |
| [TLOAD](isa/TLOAD.md) | 将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。 |
| [TMOV](isa/TMOV.md) | 复制源 payload 及 definedness 到新目标；Local 与 Shared 方向按对应重载执行布局转换及发布。 |
| [TPREFETCH](isa/TPREFETCH.md) | 请求 GM 矩形预取，不产生 Tile，不代替加载或同步。 |
| [TSTORE](isa/TSTORE.md) | 把已定义 Local 或已发布 Shared 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。 |

### 索引 GM（4 项）

| 操作 | 用途 |
| --- | --- |
| [MGATHER](isa/MGATHER.md) | 对每个活动索引，将 `src.base + offset[r,c]` 处的元素读入 dst。 |
| [MGATHER_MASK](isa/MGATHER_MASK.md) | 对每个活动索引，将 `src.base + offset[r,c]` 处的元素读入 dst；mask 为 0 的位置抑制访问并按 Pad 处理输出。 |
| [MSCATTER](isa/MSCATTER.md) | 对每个活动索引，将 src[r,c] 写入 `dst.base + offset[r,c]`。 |
| [MSCATTER_MASK](isa/MSCATTER_MASK.md) | 对每个活动索引，将 src[r,c] 写入 `dst.base + offset[r,c]`；mask 为 0 的位置抑制访问并保留内存原值。 |

### 原子（19 项）

| 操作 | 用途 |
| --- | --- |
| [MGATHER_ADD](isa/MGATHER_ADD.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old + value`。old 输出更新前的 GM 值。 |
| [MGATHER_AND](isa/MGATHER_AND.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old & value`。old 输出更新前的 GM 值。 |
| [MGATHER_CAS](isa/MGATHER_CAS.md) | 在每个 lane 指定的 GM 地址执行原子比较交换，将观察到的旧值写入结果 Tile。 |
| [MGATHER_DEC](isa/MGATHER_DEC.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = (old == 0 \|\| old > limit) ? limit : old-1`。old 输出更新前的 GM 值。 |
| [MGATHER_EXCH](isa/MGATHER_EXCH.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = value`。old 输出更新前的 GM 值。 |
| [MGATHER_INC](isa/MGATHER_INC.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old >= limit ? 0 : old+1`。old 输出更新前的 GM 值。 |
| [MGATHER_MAX](isa/MGATHER_MAX.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = max(old,value)`。old 输出更新前的 GM 值。 |
| [MGATHER_MIN](isa/MGATHER_MIN.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = min(old,value)`。old 输出更新前的 GM 值。 |
| [MGATHER_OR](isa/MGATHER_OR.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old \| value`。old 输出更新前的 GM 值。 |
| [MGATHER_XOR](isa/MGATHER_XOR.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old ^ value`。old 输出更新前的 GM 值。 |
| [MSCATTER_ADD](isa/MSCATTER_ADD.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old + value`。不产生 Local 旧值输出。 |
| [MSCATTER_AND](isa/MSCATTER_AND.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old & value`。不产生 Local 旧值输出。 |
| [MSCATTER_DEC](isa/MSCATTER_DEC.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = (old == 0 \|\| old > limit) ? limit : old-1`。不产生 Local 旧值输出。 |
| [MSCATTER_INC](isa/MSCATTER_INC.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old >= limit ? 0 : old+1`。不产生 Local 旧值输出。 |
| [MSCATTER_MAX](isa/MSCATTER_MAX.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = max(old,value)`。不产生 Local 旧值输出。 |
| [MSCATTER_MIN](isa/MSCATTER_MIN.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = min(old,value)`。不产生 Local 旧值输出。 |
| [MSCATTER_OR](isa/MSCATTER_OR.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old \| value`。不产生 Local 旧值输出。 |
| [MSCATTER_POPC](isa/MSCATTER_POPC.md) | 按每个活动索引对目标 U32 原子加一，不返回旧值。 |
| [MSCATTER_XOR](isa/MSCATTER_XOR.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old ^ value`。不产生 Local 旧值输出。 |

### 矩阵（12 项）

| 操作 | 用途 |
| --- | --- |
| [TGEMV](isa/TGEMV.md) | 以零为初值，加上乘积之和，再执行 options 选定的后处理。 |
| [TGEMV_ACC](isa/TGEMV_ACC.md) | 以C为初值，加上乘积之和，再执行 options 选定的后处理。 |
| [TGEMV_BIAS](isa/TGEMV_BIAS.md) | 先从零累加乘积，再按列加上 bias，最后执行 options 选定的后处理。 |
| [TGEMV_MX](isa/TGEMV_MX.md) | 以零为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。 |
| [TGEMV_MX_ACC](isa/TGEMV_MX_ACC.md) | 以C为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。 |
| [TGEMV_MX_BIAS](isa/TGEMV_MX_BIAS.md) | 以零为初值累加按组缩放后的乘积，在 K 累加完成后加上按列广播的 bias，再执行 options 选定的后处理。 |
| [TMATMUL](isa/TMATMUL.md) | 以零为初值，加上乘积之和，再执行 options 选定的后处理。 |
| [TMATMUL_ACC](isa/TMATMUL_ACC.md) | 计算显式累加输入 C 与 A×B 之和，经所选后处理产生独立输出 D。 |
| [TMATMUL_BIAS](isa/TMATMUL_BIAS.md) | 先从零累加乘积，再按列加上 bias，最后执行 options 选定的后处理。 |
| [TMATMUL_MX](isa/TMATMUL_MX.md) | 以零为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。 |
| [TMATMUL_MX_ACC](isa/TMATMUL_MX_ACC.md) | 以C为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。 |
| [TMATMUL_MX_BIAS](isa/TMATMUL_MX_BIAS.md) | 以零为初值累加按组缩放后的乘积，在 K 累加完成后加上按列广播的 bias，再执行 options 选定的后处理。 |

### 地址与块操作（2 项）

| 操作 | 用途 |
| --- | --- |
| [TLEA](isa/TLEA.md) | 将元素索引转换为 64 位字节位移，不访问 GM。 |
| [TIMG2COL](isa/TIMG2COL.md) | 从 GM feature-map 提取卷积窗口，输出 Local CUBE 或 Shared ND。 |

### 规则地址原子写回（8 项）

| 操作 | 用途 |
| --- | --- |
| [TSTORE_ATOMIC_ADD](isa/TSTORE_ATOMIC_ADD.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old + src`，无 Local 返回值。 |
| [TSTORE_ATOMIC_AND](isa/TSTORE_ATOMIC_AND.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old & src`，无 Local 返回值。 |
| [TSTORE_ATOMIC_DEC](isa/TSTORE_ATOMIC_DEC.md) | 按规则矩形 GM 地址逐元素原子更新：`new = (old == 0 \|\| old > src) ? src : old - 1`，无 Local 返回值。 |
| [TSTORE_ATOMIC_INC](isa/TSTORE_ATOMIC_INC.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old >= src ? 0 : old + 1`，无 Local 返回值。 |
| [TSTORE_ATOMIC_MAX](isa/TSTORE_ATOMIC_MAX.md) | 按规则矩形 GM 地址逐元素原子更新：`new = max(old, src)`，无 Local 返回值。 |
| [TSTORE_ATOMIC_MIN](isa/TSTORE_ATOMIC_MIN.md) | 按规则矩形 GM 地址逐元素原子更新：`new = min(old, src)`，无 Local 返回值。 |
| [TSTORE_ATOMIC_OR](isa/TSTORE_ATOMIC_OR.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old \| src`，无 Local 返回值。 |
| [TSTORE_ATOMIC_XOR](isa/TSTORE_ATOMIC_XOR.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old ^ src`，无 Local 返回值。 |

## 公共概念

操作页反复使用的概念在本节定义一次。各操作页在首次使用处给出简短解释，并链接到这里。完整定义：公共类型见本站[公共类型与单位](types.md)页，Reader/Writer 片段接口见本站 [TileReader](reader.md) 与 [TileWriter](writer.md) 页，操作数协议与存储边界见[操作数协议](operand-roles.md)和[存储边界](storage-boundaries.md)。下表的概念名链接到本站公共类型页、Reader/Writer 页或对应公共参考页。

### 存储位置

| 概念 | 含义 |
| --- | --- |
| [PE](programming-model.md#一个-pe-计算一块数据) | 处理单元。当前 PE 的编号 `pe`（0 至 3） |
| [Local](types.md#local-与-shared-分配容量) | 单对象分配容量 128 B～64 KiB；编码为 B.IOT SizeCode 1..10 |
| [Shared](types.md#shared-与-gm) | `SharedTile<LocalTile>` 使用对应 Tile 的 dtype/几何描述 Shared 存储；Shared 数据由相应 producer 写入。必须由合法 producer 发布后才能读。单对象分配容量 128 B～256 KiB；编码为 B.IOS SizeCode 1..12 |
| [GM](types.md#shared-与-gm) | 全局内存 |
| [GM 视图](types.md#globalmemoryview) | `GlobalMemoryView` 是 GM 内存视图的模板约束，`global_tensor<Element, Layout>` 属于该协议，用 GM 指针建立外部矩阵视图，不分配内存。视图提供 GM 基址、元素类型和布局信息，并保留底层元素的 const 属性及访问属性。`TLOAD`/`TSTORE` 使用它的形状和步长。可读输入使用 `global_tensor<const float, ...>`，可写目标使用 `global_tensor<float, ...>`，禁止构造时去掉指针 const。`subview` 的矩形必须在父视图内，保留行距和元素 const 属性，只移动基址并改变逻辑形状，不分配或复制数据；GM subview 是内存视图操作，与 TileReader 的 CELL 分片不同，见 [GM 视图构造与子区域](types.md#gm-视图构造与子区域) |
| [CELL](types.md#单位padding-与掩码) | CELL 为 128 字节。Reader/Writer `cell_offset`：128 B CELL，字节偏移为 128×`cell_offset` |
| [设备函数](programming-model.md#一个-pe-计算一块数据) | 本手册的所有示例为设备函数片段。编程模型页的设备函数 `add32` 将 GM（全局内存）中两个 32×32 的 FP32 矩阵逐元素相加，并把结果写回 GM |

### Tile 的构成

| 概念 | 含义 |
| --- | --- |
| [Tile](types.md#tile) | Tile 是编译器管理的 Tile 值及几何描述。类型 `Tile<Location, Element, Rows, Cols, Layout, ValidRows, ValidCols, ...>` 的前几个模板参数依次是操作数角色、元素类型、物理行数、物理列数、布局、有效行数、有效列数 |
| [元素类型](types.md#tile) | 模板参数 `Element`，即 backing dtype。packed 低精度类型不能按 C++ 的 `sizeof` 推导逻辑元素数 |
| [物理形状](types.md#形状与容量) | `Rows`、`Cols` 和布局；CUBE 的物理映射按 CELL 和布局推导。物理形状确定元素位置和所需存储 |
| [有效形状](types.md#形状与容量) | 静态有效维，或动态轴在对象中保存的值；描述有效矩形。`ValidRows`/`ValidCols` 默认覆盖物理矩形，`DYNAMIC` 表示运行时维度。操作页规定本次计算取哪个操作数的维度 |
| [分配容量](types.md#形状与容量) | 根据元素类型、布局及物理形状选择可编码的容量，确定 Tile 占用的存储字节数。库根据 dtype、布局和物理形状计算所需存储，向上选择至少 128 B 的最小可用容量；容量按二次幂选择 |
| [padding](types.md#单位padding-与掩码) | 有效区域外的物理元素。输出 padding 不属于数学结果。默认 Null padding 未定义；输入 padding 除非该操作明确允许，否则不可消费 |
| [布局](types.md#tile) | 模板参数 `Layout` 与 `SubLayout` 共同描述存储。`Layout` 可取 RowMajor、ColMajor 或 CubeM16/CubeM32/CubeN8，操作逐项限制。CUBE 执行矩阵乘 |
| [操作数角色](types.md#常用-cube-别名) | 模板参数 `Loc`，取值为 Vec、Left、Right、Acc、Bias 等操作数角色。矩阵乘的 Local 输入分别用 Left 和 Right 角色指定存储布局 |

例如，以下 RowMajor FP32 类型采用允许非二次幂物理列数的形状规则：

```cpp
using V = pto::Tile<pto::Location::Vec, float, 85, 12,
                    pto::BLayout::RowMajor, 80, 10>;
```

每行存储 12 个 FP32，占 48 B。85 行共需 4080 B，分配容量为 4096 B，容量尾部剩余 16 B。有效区有 80 行，每行 10 个元素，相邻两行的起点仍相距 48 B。

### 操作数协议

操作页在说明参数时，用下面的协议名称标注每个参数位置接受什么。

| 概念 | 含义 |
| --- | --- |
| [`Readable`](operand-roles.md#三类参数) | 操作数协议。接受的值：已定义普通 Tile；该操作支持的 Reader 片段。不接受的值：Writer、Writer 输出描述、未完成 parent |
| [`Writable`](operand-roles.md#三类参数) | 操作数协议。接受的值：普通目标 Tile；该操作支持的 Writer 输出描述。不接受的值：Reader、Reader 片段 |
| [普通 Tile](operand-roles.md#三类参数) | 普通 Tile 可在不同调用中扮演输入或输出 |
| [完整 Tile](operand-roles.md#三类参数) | 接受的值：满足角色、存储、发布和形状合同的实际 Tile。不接受的值：未明确开放的片段描述。[TMATMUL](isa/TMATMUL.md) 的参数属于这一类 |
| [Reader 片段](reader.md#输入输出角色) | Reader.read 返回描述。Reader 只借用已完成 parent；read 不复制数据，可重读、重叠读取，借用不可超出 parent 生命周期。Readable 输入：是；Writable 输出：否 |
| [Writer 输出描述](writer.md#声明) | Writer.first/middle/last/single 返回描述。Writer 的方法只产生输出描述，计算消费描述时才执行对应阶段。Readable 输入：否；Writable 输出：是。对 Local Writer，finish 只能在 LAST 或 SINGLE 完成后交出这个 parent |

`GlobalMemoryView` 与 Local Tile 的 `Readable` / `Writable` 是不同协议。GM 视图不接受 Reader 片段或 Writer 输出描述，也不参与 Writer 的组装生命周期。

### 参与调用的 PE

| 概念 | 含义 |
| --- | --- |
| [PEMask](storage-boundaries.md#shared-tmov-的-pemask) | PE 参与集合，具体合法集合按算子定义。PEMask 是四 PE 的语义位掩码，PE0 对应 bit3，PE1 对应 bit2，PE2 对应 bit1，PE3 对应 bit0；12（1100）选择 PE0/PE1，14（1110）选择 PE0/PE1/PE2。在 [TSTORE](isa/TSTORE.md#参与写回的-pe) 等重载中，`PEMask` 是编译期参与 PE 位掩码，含义及可用集合按本操作合同；各操作的取值见 [TLOAD](isa/TLOAD.md#pemask-与-pe-的对应) 和 [TSTORE](isa/TSTORE.md#参与写回的-pe) 的参数说明 |
