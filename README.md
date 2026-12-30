# PTO-C TileOP 接口规范

本规范定义 TileOP 库接口：129 个操作页逐操作给出数学语义、C++ 接口、类型与约束。`TileReader` / `TileWriter` 分片接口及 `Readable` / `Writable` 操作数协议定义片段的借用与组装；当前库实现提供 Local TADD 的分片读写及非 INIT 阶段的 `TADD_ASS` 续接形式，不提供顺序片段迭代器，Shared 分片执行、运行期校验及其余操作的分片路径尚未实现；各页示例未经真实库编译、ASL 执行或硬件验证。

{% if site.legacy_root %}替换前的旧版单页规范（0.59.1 基线）见[旧版归档](legacy/)，0.59 实现手册见[0.59 归档](0.59/)。旧版单页的页内锚点（如 `#TADD`）自动跳转到本站对应页面。{% endif %}

## 文档目录

| 入口 | 内容 |
| --- | --- |
| [操作索引](#操作索引) | 按功能查询 129 个操作页和 261 条重载。 |
| [Reader](reader.md) · [Writer](writer.md) | 公开声明、动态形状、阶段规则和完整示例；Writer 支持的操作清单见 Writer 页。 |
| [编程模型](programming-model.md) | 单线程算子、Bank 行分布、CUBE 矩阵乘和 FP4 Attention 分片。 |
| [常用术语](terms.md) | Tile、GM、Bank、存储位置与操作数协议等术语速查。 |
| [公共类型与单位](types.md) · [片段位置与范围](fragment-geometry.md) | Tile 形状、存储容量、CELL 偏移和 Reader/Writer 范围。 |
| [操作数协议](operand-roles.md) · [存储边界](storage-boundaries.md) | 参数角色、生命周期和 Shared 发布合同。 |

## 公共参考

- [Reader · 分片输入](reader.md)、[Writer · 组装输出](writer.md)：定义分片借用与组装合同。
- [参数角色](operand-roles.md)、[片段位置与范围](fragment-geometry.md)、[存储与发布](storage-boundaries.md)：逐类形状、谓词和发布合同。
- [公共类型](types.md)、[Options](options.md)、[谓词](predicate.md)、[数值规则](numerics.md)。
- [逐元素规则](elementwise-rules.md)、[标量规则](scalar-rules.md)、[归约规则](reduction-rules.md)、[广播规则](broadcast-rules.md)、[比较与转换规则](compare-convert-rules.md)、[布局规则](layout-rules.md)、[传输规则](transport-rules.md)、[索引访存规则](indexed-memory-rules.md)、[原子规则](atomics-rules.md)、[矩阵规则](matrix-rules.md)、[不规则操作规则](irregular-rules.md)：各族共享参数、形状、类型、别名规则和示例；从算子页进入即可。

## 操作索引

### 逐元素（26 项）

| 操作 | 用途 |
| --- | --- |
| [TABS](isa/TABS.md) | 逐元素计算 `dst[r,c] = abs(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TADD](isa/TADD.md) | 将两个 Local Tile 的对应有效元素相加，写入目标 Tile。 |
| [TAND](isa/TAND.md) | 对有效区域逐元素计算 `dst[r,c] = x & y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TEX2](isa/TEX2.md) | 逐元素计算 `dst[r,c] = 2^x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TEX2DIF](isa/TEX2DIF.md) | 逐元素计算 `dst[r,c] = 2^(src0[r,c]-src1[r,c])`，不读取旧 `dst`。 |
| [TEXP](isa/TEXP.md) | 逐元素计算 `dst[r,c] = exp(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TEXPDIF](isa/TEXPDIF.md) | 逐元素计算 `dst[r,c] = exp(src0[r,c]-src1[r,c])`，不读取旧 `dst`。 |
| [TFMA](isa/TFMA.md) | 逐元素计算 `dst[r,c] = src0[r,c]*src1[r,c]+src2[r,c]`，不读取旧 dst。 |
| [TFMAS](isa/TFMAS.md) | 带一个标量的融合乘加：两个同形 Tile 源加一个标量，标量位置决定其在 `dst[r,c] = a×b+c` 中的角色；三个 Tile 源用 TFMA。 |
| [TLG2](isa/TLG2.md) | 逐元素计算 `dst[r,c] = log2(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TLOG](isa/TLOG.md) | 逐元素计算 `dst[r,c] = log(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TMAX](isa/TMAX.md) | 对有效区域逐元素计算 `dst[r,c] = max(x,y)`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TMIN](isa/TMIN.md) | 对有效区域逐元素计算 `dst[r,c] = min(x,y)`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TMUL](isa/TMUL.md) | 对有效区域逐元素计算 `dst[r,c] = x*y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TNEG](isa/TNEG.md) | 逐元素计算 `dst[r,c] = -x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TNOT](isa/TNOT.md) | 逐元素计算 `dst[r,c] = ~x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TOR](isa/TOR.md) | 对有效区域逐元素计算 `dst[r,c] = x \| y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TRECIP](isa/TRECIP.md) | 逐元素计算 `dst[r,c] = 1/x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TRELU](isa/TRELU.md) | 逐元素计算 `dst[r,c] = max(x,0)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TRSQRT](isa/TRSQRT.md) | 逐元素计算 `dst[r,c] = 1/sqrt(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TSEL](isa/TSEL.md) | 按谓词 Tile 或 GPR 位掩码逐元素选择：`dst[r,c] = mask[r,c] ? when_true[r,c] : when_false[r,c]`。 |
| [TSHL](isa/TSHL.md) | 对有效区域逐元素计算 `dst[r,c] = x << y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TSHR](isa/TSHR.md) | 对有效区域逐元素计算 `dst[r,c] = x >> y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TSQRT](isa/TSQRT.md) | 逐元素计算 `dst[r,c] = sqrt(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TSUB](isa/TSUB.md) | 对有效区域逐元素计算 `dst[r,c] = x-y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TXOR](isa/TXOR.md) | 对有效区域逐元素计算 `dst[r,c] = x ^ y`，其中 x=src0[r,c]、y=src1[r,c]。 |

### 标量（12 项）

| 操作 | 用途 |
| --- | --- |
| [TADDS](isa/TADDS.md) | 计算 `dst[r,c] = x+s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TANDS](isa/TANDS.md) | 计算 `dst[r,c] = x & s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TEXPANDS](isa/TEXPANDS.md) | 将目标有效区域的每个元素设为 s，不读取旧 dst；这是标量填充。 |
| [TMAXS](isa/TMAXS.md) | 计算 `dst[r,c] = max(x,s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TMINS](isa/TMINS.md) | 计算 `dst[r,c] = min(x,s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TMULS](isa/TMULS.md) | 计算 `dst[r,c] = x*s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TORS](isa/TORS.md) | 计算 `dst[r,c] = x \| s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSELS](isa/TSELS.md) | 计算 `dst[r,c] = predicate[r,c] ? src_true[r,c] : false_scalar`，不读取旧 dst。 |
| [TSHLS](isa/TSHLS.md) | 计算 `dst[r,c] = x << s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSHRS](isa/TSHRS.md) | 计算 `dst[r,c] = x >> s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSUBS](isa/TSUBS.md) | 计算 `dst[r,c] = x-s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TXORS](isa/TXORS.md) | 计算 `dst[r,c] = x ^ s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |

### 规约（10 项）

| 操作 | 用途 |
| --- | --- |
| [TCOLARGMAX](isa/TCOLARGMAX.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最大值的索引。 |
| [TCOLARGMIN](isa/TCOLARGMIN.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最小值的索引。 |
| [TCOLMAX](isa/TCOLMAX.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最大值。 |
| [TCOLMIN](isa/TCOLMIN.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最小值。 |
| [TCOLSUM](isa/TCOLSUM.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存和。 |
| [TROWARGMAX](isa/TROWARGMAX.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最大值的索引。 |
| [TROWARGMIN](isa/TROWARGMIN.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最小值的索引。 |
| [TROWMAX](isa/TROWMAX.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最大值。 |
| [TROWMIN](isa/TROWMIN.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最小值。 |
| [TROWSUM](isa/TROWSUM.md) | 将输入 Tile 的每一行沿列方向求和，产生每行一个结果。 |

### 广播（16 项）

| 操作 | 用途 |
| --- | --- |
| [TCOLEXPAND](isa/TCOLEXPAND.md) | 计算 `dst[r,c] = v`；v=src[0,c]。 |
| [TCOLEXPANDADD](isa/TCOLEXPANDADD.md) | 计算 `dst[r,c] = x+v`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDEX2DIF](isa/TCOLEXPANDEX2DIF.md) | 计算 `dst[r,c] = 2^(x-v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDEXPDIF](isa/TCOLEXPANDEXPDIF.md) | 计算 `dst[r,c] = exp(x-v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMAX](isa/TCOLEXPANDMAX.md) | 计算 `dst[r,c] = max(x,v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMIN](isa/TCOLEXPANDMIN.md) | 计算 `dst[r,c] = min(x,v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMUL](isa/TCOLEXPANDMUL.md) | 计算 `dst[r,c] = x*v`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDSUB](isa/TCOLEXPANDSUB.md) | 计算 `dst[r,c] = x-v`；x=src0[r,c]，v=src1[0,c]。 |
| [TROWEXPAND](isa/TROWEXPAND.md) | 计算 `dst[r,c] = v`；v=src[r,slot]。 |
| [TROWEXPANDADD](isa/TROWEXPANDADD.md) | 计算 `dst[r,c] = x+v`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDEX2DIF](isa/TROWEXPANDEX2DIF.md) | 计算 `dst[r,c] = 2^(x-v)`；x=src0[r,c]，v=src1[r,slot]。 |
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

### 序列与 Local 索引（6 项）

| 操作 | 用途 |
| --- | --- |
| [TCI](isa/TCI.md) | 生成序列 `dst[r,c] = s+c（descending=0）或 s-c（descending=1）`，不读取旧 dst。 |
| [TCI_2D](isa/TCI_2D.md) | 生成序列 `dst[r,c] = s+r*row_step+c*col_step`，不读取旧 dst。 |
| [TCI_COL](isa/TCI_COL.md) | 生成序列 `dst[r,c] = s+c`，不读取旧 dst。 |
| [TCI_ROW](isa/TCI_ROW.md) | 生成序列 `dst[r,c] = s+r`，不读取旧 dst。 |
| [TGATHER](isa/TGATHER.md) | 计算 `dst[r,c] = src[off[r,c],c]`；off 的单位是 Local 逻辑行号。 |
| [TSCATTER](isa/TSCATTER.md) | 先将目标物理存储初始化为全零位，再执行 `dst[off[r,c],c] = src[r,c]`；不读取旧 dst。 |

### 重排（4 项）

| 操作 | 用途 |
| --- | --- |
| [TPACK](isa/TPACK.md) | 对每个 raw 32-bit word，从 src0 的低位取 W0 字节，再在更高位置拼接 src1 的低 W1 字节，其余高位清零。 |
| [TPERMUTE](isa/TPERMUTE.md) | 按局部字节表索引，从两个 CUBE 输入选择字节组成输出。 |
| [TSHUFFLE](isa/TSHUFFLE.md) | 按 controls 和 control 在每个行 segment 内选择来源行，列及 word 位置不变；越界按 SELF 或 ZERO 处理。 |
| [TUNPACK](isa/TUNPACK.md) | 从每个源 raw word 的 byte offset 处取 byte count 个字节，右对齐并零扩展到输出 word。 |

### 传输（7 项）

| 操作 | 用途 |
| --- | --- |
| [GMOV](isa/GMOV.md) | 从当前 Core 的 peer_tid 所指定源 Bank 读取 Local 源分片，按快照语义复制到目标的每个 Bank 分片。 |
| [MCOPY_LD](isa/MCOPY_LD.md) | 在 GM 与当前 Core 的 Shared Memory 之间按字节搬运 `rowBytes × rows` 矩形：GM 读入 Shared Memory，不绑定 Tile。 |
| [MCOPY_ST](isa/MCOPY_ST.md) | 在 GM 与当前 Core 的 Shared Memory 之间按字节搬运 `rowBytes × rows` 矩形：Shared Memory 写回 GM，不绑定 Tile。 |
| [TLOAD](isa/TLOAD.md) | 将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。 |
| [TMOV](isa/TMOV.md) | 复制源 payload 及 definedness 到新目标；Local 与 Shared 方向按对应重载执行布局转换及发布。 |
| [TPREFETCH](isa/TPREFETCH.md) | 请求 GM 矩形预取，不产生 Tile，不代替加载或同步。 |
| [TSTORE](isa/TSTORE.md) | 把已定义 Local 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。 |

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

{% if site.legacy_root %}
<script>
  (function () {
    var MAP = {
      ProgrammingModel: 'programming-model.html',
      Reader: 'reader.html',
      Writer: 'writer.html',
      OperandRoles: 'operand-roles.html',
      FragmentGeometry: 'fragment-geometry.html',
      StorageBoundaries: 'storage-boundaries.html',
      CommonTypes: 'types.html',
      Options: 'options.html',
      Predicate: 'predicate.html',
      Numerics: 'numerics.html',
      variants: 'legacy/#variants',
      helpers: 'legacy/#helpers'
    };
    function redirect() {
      var h = location.hash;
      if (!h || h === '#home') return;
      var id = decodeURIComponent(h.slice(1));
      if (document.getElementById(id)) return;
      var t = null;
      if (/^[A-Z][A-Z0-9_]+$/.test(id)) {
        t = 'isa/' + id + '.html';
      } else if (Object.prototype.hasOwnProperty.call(MAP, id)) {
        t = MAP[id];
      } else {
        t = 'legacy/' + h;
      }
      location.replace(t);
    }
    redirect();
  })();
</script>
{% endif %}