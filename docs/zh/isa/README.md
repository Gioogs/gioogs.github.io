# TileOP 算子接口参考

本目录打平组织：**按算子名直接打开同名文件**。每个文件集中列出该算子的全部重载和专用合同；公共规则通过链接引用。分类只用于本页导航，不增加子目录。各页用到的公共概念在[文档导航](../README.md#公共概念)中定义。

## 逐元素

| 操作 | 用途 |
| --- | --- |
| [TABS](TABS.md) | 逐元素计算 `dst[r,c] = abs(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TADD](TADD.md) | 将两个 Local Tile 的对应有效元素相加，写入目标 Tile。 |
| [TAND](TAND.md) | 对有效区域逐元素计算 `dst[r,c] = x & y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TDIV](TDIV.md) | 对有效区域逐元素计算 `dst[r,c] = x/y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TEXP](TEXP.md) | 逐元素计算 `dst[r,c] = exp(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TEXPDIF](TEXPDIF.md) | 逐元素计算 `dst[r,c] = exp(src0[r,c]-src1[r,c])`，不读取旧 `dst`。 |
| [TFMA](TFMA.md) | 逐元素计算 `dst[r,c] = src0[r,c]*src1[r,c]+src2[r,c]`，不读取旧 dst。 |
| [TLOG](TLOG.md) | 逐元素计算 `dst[r,c] = log(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TMAX](TMAX.md) | 对有效区域逐元素计算 `dst[r,c] = max(x,y)`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TMIN](TMIN.md) | 对有效区域逐元素计算 `dst[r,c] = min(x,y)`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TMUL](TMUL.md) | 对有效区域逐元素计算 `dst[r,c] = x*y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TNEG](TNEG.md) | 逐元素计算 `dst[r,c] = -x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TNOT](TNOT.md) | 逐元素计算 `dst[r,c] = ~x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TOR](TOR.md) | 对有效区域逐元素计算 `dst[r,c] = x \| y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TRECIP](TRECIP.md) | 逐元素计算 `dst[r,c] = 1/x`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TRELU](TRELU.md) | 逐元素计算 `dst[r,c] = max(x,0)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TREM](TREM.md) | 对有效区域逐元素计算 `dst[r,c] = mod(x, y)`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TRSQRT](TRSQRT.md) | 逐元素计算 `dst[r,c] = 1/sqrt(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TSEL](TSEL.md) | 按谓词 Tile 或 GPR 位掩码逐元素选择：`dst[r,c] = mask[r,c] ? when_true[r,c] : when_false[r,c]`。 |
| [TSHL](TSHL.md) | 对有效区域逐元素计算 `dst[r,c] = x << y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TSHR](TSHR.md) | 对有效区域逐元素计算 `dst[r,c] = x >> y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TSQRT](TSQRT.md) | 逐元素计算 `dst[r,c] = sqrt(x)`，其中 x=src[r,c]；结果写入新目标，不读取旧 dst。 |
| [TSUB](TSUB.md) | 对有效区域逐元素计算 `dst[r,c] = x-y`，其中 x=src0[r,c]、y=src1[r,c]。 |
| [TXOR](TXOR.md) | 对有效区域逐元素计算 `dst[r,c] = x ^ y`，其中 x=src0[r,c]、y=src1[r,c]。 |

## 标量

| 操作 | 用途 |
| --- | --- |
| [TADDS](TADDS.md) | 计算 `dst[r,c] = x+s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TANDS](TANDS.md) | 计算 `dst[r,c] = x & s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TDIVS](TDIVS.md) | 计算 `dst[r,c] = x/s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TEXPANDS](TEXPANDS.md) | 将目标有效区域的每个元素设为 s，不读取旧 dst；这是标量填充。 |
| [TMAXS](TMAXS.md) | 计算 `dst[r,c] = max(x,s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TMINS](TMINS.md) | 计算 `dst[r,c] = min(x,s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TMULS](TMULS.md) | 计算 `dst[r,c] = x*s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TORS](TORS.md) | 计算 `dst[r,c] = x \| s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TREMS](TREMS.md) | 计算 `dst[r,c] = mod(x, s)`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSELS](TSELS.md) | 计算 `dst[r,c] = predicate[r,c] ? src_true[r,c] : false_scalar`，不读取旧 dst。 |
| [TSHLS](TSHLS.md) | 计算 `dst[r,c] = x << s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSHRS](TSHRS.md) | 计算 `dst[r,c] = x >> s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TSUBS](TSUBS.md) | 计算 `dst[r,c] = x-s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |
| [TXORS](TXORS.md) | 计算 `dst[r,c] = x ^ s`，其中 x=src[r,c]；标量 s 应用于每个有效元素，不读取旧 dst。 |

## 规约

| 操作 | 用途 |
| --- | --- |
| [TCOLARGMAX](TCOLARGMAX.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最大值的索引。 |
| [TCOLARGMIN](TCOLARGMIN.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最小值的索引。 |
| [TCOLMAX](TCOLMAX.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最大值。 |
| [TCOLMIN](TCOLMIN.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存最小值。 |
| [TCOLPROD](TCOLPROD.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存积。 |
| [TCOLSUM](TCOLSUM.md) | 沿行归约 src[0..R−1,c]，输出有效形状为 1×C；dst[0,c] 保存和。 |
| [TROWARGMAX](TROWARGMAX.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最大值的索引。 |
| [TROWARGMIN](TROWARGMIN.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最小值的索引。 |
| [TROWMAX](TROWMAX.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最大值。 |
| [TROWMIN](TROWMIN.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存最小值。 |
| [TROWPROD](TROWPROD.md) | 沿列归约 src[r,0..C−1]，输出有效形状为 R×1；dst[r,0] 保存积。 |
| [TROWSUM](TROWSUM.md) | 将输入 Tile 的每一行沿列方向求和，产生每行一个结果。 |

## 广播

| 操作 | 用途 |
| --- | --- |
| [TCOLEXPAND](TCOLEXPAND.md) | 计算 `dst[r,c] = v`；v=src[0,c]。 |
| [TCOLEXPANDADD](TCOLEXPANDADD.md) | 计算 `dst[r,c] = x+v`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDDIV](TCOLEXPANDDIV.md) | 计算 `dst[r,c] = x/v`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDEXPDIF](TCOLEXPANDEXPDIF.md) | 计算 `dst[r,c] = exp(x-v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMAX](TCOLEXPANDMAX.md) | 计算 `dst[r,c] = max(x,v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMIN](TCOLEXPANDMIN.md) | 计算 `dst[r,c] = min(x,v)`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDMUL](TCOLEXPANDMUL.md) | 计算 `dst[r,c] = x*v`；x=src0[r,c]，v=src1[0,c]。 |
| [TCOLEXPANDSUB](TCOLEXPANDSUB.md) | 计算 `dst[r,c] = x-v`；x=src0[r,c]，v=src1[0,c]。 |
| [TROWEXPAND](TROWEXPAND.md) | 计算 `dst[r,c] = v`；v=src[r,slot]。 |
| [TROWEXPANDADD](TROWEXPANDADD.md) | 计算 `dst[r,c] = x+v`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDDIV](TROWEXPANDDIV.md) | 计算 `dst[r,c] = x/v`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDEXPDIF](TROWEXPANDEXPDIF.md) | 计算 `dst[r,c] = exp(x-v)`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDMAX](TROWEXPANDMAX.md) | 计算 `dst[r,c] = max(x,v)`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDMIN](TROWEXPANDMIN.md) | 计算 `dst[r,c] = min(x,v)`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDMUL](TROWEXPANDMUL.md) | 计算 `dst[r,c] = x*v`；x=src0[r,c]，v=src1[r,slot]。 |
| [TROWEXPANDSUB](TROWEXPANDSUB.md) | 计算 `dst[r,c] = x-v`；x=src0[r,c]，v=src1[r,slot]。 |

## 比较与转换

| 操作 | 用途 |
| --- | --- |
| [TCMP](TCMP.md) | 对每个有效位置按 Mode 比较 src0 与 src1，将布尔结果写入 Predicate 输出。 |
| [TCMPS](TCMPS.md) | 对每个有效位置按 Mode 比较 src 与标量 s；Tile 重载产生 Predicate 输出，GPR 重载返回编码后的 uint64_t 掩码。 |
| [TCVT](TCVT.md) | 按 RMode 将 src 的元素数值转换为目标 dtype；同类型浮点的显式舍入模式按舍入到整数值的专用规则执行。 |

## 序列与 Local 索引

| 操作 | 用途 |
| --- | --- |
| [TCI](TCI.md) | 生成序列 `dst[r,c] = s+c（descending=0）或 s-c（descending=1）`，不读取旧 dst。 |
| [TCI_2D](TCI_2D.md) | 生成序列 `dst[r,c] = s+r*row_step+c*col_step`，不读取旧 dst。 |
| [TCI_COL](TCI_COL.md) | 生成序列 `dst[r,c] = s+c`，不读取旧 dst。 |
| [TCI_ROW](TCI_ROW.md) | 生成序列 `dst[r,c] = s+r`，不读取旧 dst。 |
| [TGATHER](TGATHER.md) | 计算 `dst[r,c] = src[off[r,c],c]`；off 的单位是 Local 逻辑行号。 |
| [TSCATTER](TSCATTER.md) | 先将目标物理存储初始化为全零位，再执行 `dst[off[r,c],c] = src[r,c]`；不读取旧 dst。 |
| [TTRI](TTRI.md) | 生成下三角矩阵 `dst[r,c] = (c <= r ? 1 : 0)`，对角线偏移为 0。 |

## 重排

| 操作 | 用途 |
| --- | --- |
| [TGPR2T](TGPR2T.md) | 将四个 GPR 中的谓词位按行打包为 U8 Tile。 |
| [TPACK](TPACK.md) | 对每个 raw 32-bit word，从 src0 的低位取 W0 字节，再在更高位置拼接 src1 的低 W1 字节，其余高位清零。 |
| [TPERMUTE](TPERMUTE.md) | 按局部字节表索引，从两个 CUBE 输入选择字节组成输出。 |
| [TSHUF](TSHUF.md) | 按 controls 和 control 在每个行 segment 内选择来源行，列及 word 位置不变；越界按 SELF 或 ZERO 处理。 |
| [TUNPACK](TUNPACK.md) | 从每个源 raw word 的 byte offset 处取 byte count 个字节，右对齐并零扩展到输出 word。 |

## 传输

| 操作 | 用途 |
| --- | --- |
| [GMOV](GMOV.md) | 从当前 Core 的 peer_tid 所指定 PE 读取其 Local 源片段，复制到当前参与 PE 的目标；四个 PE 共同提供输入。 |
| [TLOAD](TLOAD.md) | 将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。 |
| [TMOV](TMOV.md) | 复制源 payload 及 definedness 到新目标；Local 与 Shared 方向按对应重载执行布局转换及发布。 |
| [TPREFETCH](TPREFETCH.md) | 请求 GM 矩形预取，不产生 Tile，不代替加载或同步。 |
| [TSTORE](TSTORE.md) | 把已定义 Local 或已发布 Shared 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。 |

## 索引 GM

| 操作 | 用途 |
| --- | --- |
| [MGATHER](MGATHER.md) | 对每个活动索引，将 `src.base + offset[r,c]` 处的元素读入 dst。 |
| [MGATHER_MASK](MGATHER_MASK.md) | 对每个活动索引，将 `src.base + offset[r,c]` 处的元素读入 dst；mask 为 0 的位置抑制访问并按 Pad 处理输出。 |
| [MSCATTER](MSCATTER.md) | 对每个活动索引，将 src[r,c] 写入 `dst.base + offset[r,c]`。 |
| [MSCATTER_MASK](MSCATTER_MASK.md) | 对每个活动索引，将 src[r,c] 写入 `dst.base + offset[r,c]`；mask 为 0 的位置抑制访问并保留内存原值。 |

## 原子

| 操作 | 用途 |
| --- | --- |
| [MGATHER_ADD](MGATHER_ADD.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old + value`。old 输出更新前的 GM 值。 |
| [MGATHER_AND](MGATHER_AND.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old & value`。old 输出更新前的 GM 值。 |
| [MGATHER_CAS](MGATHER_CAS.md) | 在每个 lane 指定的 GM 地址执行原子比较交换，将观察到的旧值写入结果 Tile。 |
| [MGATHER_DEC](MGATHER_DEC.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = (old == 0 \|\| old > limit) ? limit : old-1`。old 输出更新前的 GM 值。 |
| [MGATHER_EXCH](MGATHER_EXCH.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = value`。old 输出更新前的 GM 值。 |
| [MGATHER_INC](MGATHER_INC.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old >= limit ? 0 : old+1`。old 输出更新前的 GM 值。 |
| [MGATHER_MAX](MGATHER_MAX.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = max(old,value)`。old 输出更新前的 GM 值。 |
| [MGATHER_MIN](MGATHER_MIN.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = min(old,value)`。old 输出更新前的 GM 值。 |
| [MGATHER_OR](MGATHER_OR.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old \| value`。old 输出更新前的 GM 值。 |
| [MGATHER_XOR](MGATHER_XOR.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old ^ value`。old 输出更新前的 GM 值。 |
| [MSCATTER_ADD](MSCATTER_ADD.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old + value`。不产生 Local 旧值输出。 |
| [MSCATTER_AND](MSCATTER_AND.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old & value`。不产生 Local 旧值输出。 |
| [MSCATTER_DEC](MSCATTER_DEC.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = (old == 0 \|\| old > limit) ? limit : old-1`。不产生 Local 旧值输出。 |
| [MSCATTER_INC](MSCATTER_INC.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old >= limit ? 0 : old+1`。不产生 Local 旧值输出。 |
| [MSCATTER_MAX](MSCATTER_MAX.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = max(old,value)`。不产生 Local 旧值输出。 |
| [MSCATTER_MIN](MSCATTER_MIN.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = min(old,value)`。不产生 Local 旧值输出。 |
| [MSCATTER_OR](MSCATTER_OR.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old \| value`。不产生 Local 旧值输出。 |
| [MSCATTER_POPC](MSCATTER_POPC.md) | 按每个活动索引对目标 U32 原子加一，不返回旧值。 |
| [MSCATTER_XOR](MSCATTER_XOR.md) | 对 `base + index[r,c]` 处的 GM 元素执行原子更新：`new = old ^ value`。不产生 Local 旧值输出。 |

## 矩阵

| 操作 | 用途 |
| --- | --- |
| [TGEMV](TGEMV.md) | 以零为初值，加上乘积之和，再执行 options 选定的后处理。 |
| [TGEMV_ACC](TGEMV_ACC.md) | 以C为初值，加上乘积之和，再执行 options 选定的后处理。 |
| [TGEMV_BIAS](TGEMV_BIAS.md) | 先从零累加乘积，再按列加上 bias，最后执行 options 选定的后处理。 |
| [TGEMV_MX](TGEMV_MX.md) | 以零为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。 |
| [TGEMV_MX_ACC](TGEMV_MX_ACC.md) | 以C为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。 |
| [TGEMV_MX_BIAS](TGEMV_MX_BIAS.md) | 以零为初值累加按组缩放后的乘积，在 K 累加完成后加上按列广播的 bias，再执行 options 选定的后处理。 |
| [TMATMUL](TMATMUL.md) | 以零为初值，加上乘积之和，再执行 options 选定的后处理。 |
| [TMATMUL_ACC](TMATMUL_ACC.md) | 计算显式累加输入 C 与 A×B 之和，经所选后处理产生独立输出 D。 |
| [TMATMUL_BIAS](TMATMUL_BIAS.md) | 先从零累加乘积，再按列加上 bias，最后执行 options 选定的后处理。 |
| [TMATMUL_MX](TMATMUL_MX.md) | 以零为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。 |
| [TMATMUL_MX_ACC](TMATMUL_MX_ACC.md) | 以C为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。 |
| [TMATMUL_MX_BIAS](TMATMUL_MX_BIAS.md) | 以零为初值累加按组缩放后的乘积，在 K 累加完成后加上按列广播的 bias，再执行 options 选定的后处理。 |

## 地址与块操作

| 操作 | 用途 |
| --- | --- |
| [TLEA](TLEA.md) | 将元素索引转换为 64 位字节位移，不访问 GM。 |
| [TIMG2COL](TIMG2COL.md) | 从 GM feature-map 提取卷积窗口，输出 Local CUBE 或 Shared ND。 |

## 规则地址原子写回

| 操作 | 用途 |
| --- | --- |
| [TSTORE_ATOMIC_ADD](TSTORE_ATOMIC_ADD.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old + src`，无 Local 返回值。 |
| [TSTORE_ATOMIC_AND](TSTORE_ATOMIC_AND.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old & src`，无 Local 返回值。 |
| [TSTORE_ATOMIC_DEC](TSTORE_ATOMIC_DEC.md) | 按规则矩形 GM 地址逐元素原子更新：`new = (old == 0 \|\| old > src) ? src : old - 1`，无 Local 返回值。 |
| [TSTORE_ATOMIC_INC](TSTORE_ATOMIC_INC.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old >= src ? 0 : old + 1`，无 Local 返回值。 |
| [TSTORE_ATOMIC_MAX](TSTORE_ATOMIC_MAX.md) | 按规则矩形 GM 地址逐元素原子更新：`new = max(old, src)`，无 Local 返回值。 |
| [TSTORE_ATOMIC_MIN](TSTORE_ATOMIC_MIN.md) | 按规则矩形 GM 地址逐元素原子更新：`new = min(old, src)`，无 Local 返回值。 |
| [TSTORE_ATOMIC_OR](TSTORE_ATOMIC_OR.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old \| src`，无 Local 返回值。 |
| [TSTORE_ATOMIC_XOR](TSTORE_ATOMIC_XOR.md) | 按规则矩形 GM 地址逐元素原子更新：`new = old ^ src`，无 Local 返回值。 |

## 公共参考

先看 [Tile / Readable / Writable 操作数协议](../operand-roles.md)。

- [Reader · 分片输入](../reader.md)、[Writer · 组装输出](../writer.md)：定义分片及迭代器合同。
- [参数角色](../operand-roles.md)、[片段位置与范围](../fragment-geometry.md)、[存储与发布](../storage-boundaries.md)：逐类形状、谓词和发布合同。
- [公共类型](../types.md)、[reinterpret_tile 输入视图](../types.md#reinterpret_tile)、[Options](../options.md)、[谓词](../predicate.md)、[数值规则](../numerics.md)。
- [逐元素规则](../elementwise-rules.md)、[标量规则](../scalar-rules.md)、[归约规则](../reduction-rules.md)、[广播规则](../broadcast-rules.md)、[比较与转换规则](../compare-convert-rules.md)、[布局规则](../layout-rules.md)、[传输规则](../transport-rules.md)、[索引访存规则](../indexed-memory-rules.md)、[原子规则](../atomics-rules.md)、[矩阵规则](../matrix-rules.md)、[不规则操作规则](../irregular-rules.md)：各族共享参数、形状、类型、别名规则和示例；从算子页进入即可。

## 版本与阅读约定

公开头文件 `<common/pto_tileop.hpp>`，命名空间 `pto`。本手册定义新的 TileOP 接口，逐操作说明普通 Tile、Reader 和 Writer 的合法角色。分片支持按各页合同定义。

所有示例为设备函数片段，**未编译示例、未运行硬件或数值测试**。数值 profile 的近似精度不由接口公式额外定义。

参数表中的 out 表示产生结果、in 表示读取已定义输入、in-out 表示读取并修改旧值。所有算子返回 void，除非具体声明明确给出返回类型；旧目标参与计算的情况按参数表标为 in-out。CELL 为 128 字节，容量、有效元素数、行索引和字节位移是不同单位。

## 按名称查询

| 算子 | 文件 |
| --- | --- |
| GMOV | [GMOV](GMOV.md) |
| MGATHER | [MGATHER](MGATHER.md) |
| MGATHER_ADD | [MGATHER_ADD](MGATHER_ADD.md) |
| MGATHER_AND | [MGATHER_AND](MGATHER_AND.md) |
| MGATHER_CAS | [MGATHER_CAS](MGATHER_CAS.md) |
| MGATHER_DEC | [MGATHER_DEC](MGATHER_DEC.md) |
| MGATHER_EXCH | [MGATHER_EXCH](MGATHER_EXCH.md) |
| MGATHER_INC | [MGATHER_INC](MGATHER_INC.md) |
| MGATHER_MASK | [MGATHER_MASK](MGATHER_MASK.md) |
| MGATHER_MAX | [MGATHER_MAX](MGATHER_MAX.md) |
| MGATHER_MIN | [MGATHER_MIN](MGATHER_MIN.md) |
| MGATHER_OR | [MGATHER_OR](MGATHER_OR.md) |
| MGATHER_XOR | [MGATHER_XOR](MGATHER_XOR.md) |
| MSCATTER | [MSCATTER](MSCATTER.md) |
| MSCATTER_ADD | [MSCATTER_ADD](MSCATTER_ADD.md) |
| MSCATTER_AND | [MSCATTER_AND](MSCATTER_AND.md) |
| MSCATTER_DEC | [MSCATTER_DEC](MSCATTER_DEC.md) |
| MSCATTER_INC | [MSCATTER_INC](MSCATTER_INC.md) |
| MSCATTER_MASK | [MSCATTER_MASK](MSCATTER_MASK.md) |
| MSCATTER_MAX | [MSCATTER_MAX](MSCATTER_MAX.md) |
| MSCATTER_MIN | [MSCATTER_MIN](MSCATTER_MIN.md) |
| MSCATTER_OR | [MSCATTER_OR](MSCATTER_OR.md) |
| MSCATTER_POPC | [MSCATTER_POPC](MSCATTER_POPC.md) |
| MSCATTER_XOR | [MSCATTER_XOR](MSCATTER_XOR.md) |
| TABS | [TABS](TABS.md) |
| TADD | [TADD](TADD.md) |
| TADDS | [TADDS](TADDS.md) |
| TAND | [TAND](TAND.md) |
| TANDS | [TANDS](TANDS.md) |
| TCI | [TCI](TCI.md) |
| TCI_2D | [TCI_2D](TCI_2D.md) |
| TCI_COL | [TCI_COL](TCI_COL.md) |
| TCI_ROW | [TCI_ROW](TCI_ROW.md) |
| TCMP | [TCMP](TCMP.md) |
| TCMPS | [TCMPS](TCMPS.md) |
| TCOLARGMAX | [TCOLARGMAX](TCOLARGMAX.md) |
| TCOLARGMIN | [TCOLARGMIN](TCOLARGMIN.md) |
| TCOLEXPAND | [TCOLEXPAND](TCOLEXPAND.md) |
| TCOLEXPANDADD | [TCOLEXPANDADD](TCOLEXPANDADD.md) |
| TCOLEXPANDDIV | [TCOLEXPANDDIV](TCOLEXPANDDIV.md) |
| TCOLEXPANDEXPDIF | [TCOLEXPANDEXPDIF](TCOLEXPANDEXPDIF.md) |
| TCOLEXPANDMAX | [TCOLEXPANDMAX](TCOLEXPANDMAX.md) |
| TCOLEXPANDMIN | [TCOLEXPANDMIN](TCOLEXPANDMIN.md) |
| TCOLEXPANDMUL | [TCOLEXPANDMUL](TCOLEXPANDMUL.md) |
| TCOLEXPANDSUB | [TCOLEXPANDSUB](TCOLEXPANDSUB.md) |
| TCOLMAX | [TCOLMAX](TCOLMAX.md) |
| TCOLMIN | [TCOLMIN](TCOLMIN.md) |
| TCOLPROD | [TCOLPROD](TCOLPROD.md) |
| TCOLSUM | [TCOLSUM](TCOLSUM.md) |
| TCVT | [TCVT](TCVT.md) |
| TDIV | [TDIV](TDIV.md) |
| TDIVS | [TDIVS](TDIVS.md) |
| TEXP | [TEXP](TEXP.md) |
| TEXPANDS | [TEXPANDS](TEXPANDS.md) |
| TEXPDIF | [TEXPDIF](TEXPDIF.md) |
| TFMA | [TFMA](TFMA.md) |
| TGATHER | [TGATHER](TGATHER.md) |
| TGEMV | [TGEMV](TGEMV.md) |
| TGEMV_ACC | [TGEMV_ACC](TGEMV_ACC.md) |
| TGEMV_BIAS | [TGEMV_BIAS](TGEMV_BIAS.md) |
| TGEMV_MX | [TGEMV_MX](TGEMV_MX.md) |
| TGEMV_MX_ACC | [TGEMV_MX_ACC](TGEMV_MX_ACC.md) |
| TGEMV_MX_BIAS | [TGEMV_MX_BIAS](TGEMV_MX_BIAS.md) |
| TGPR2T | [TGPR2T](TGPR2T.md) |
| TIMG2COL | [TIMG2COL](TIMG2COL.md) |
| TLEA | [TLEA](TLEA.md) |
| TLOAD | [TLOAD](TLOAD.md) |
| TLOG | [TLOG](TLOG.md) |
| TMATMUL | [TMATMUL](TMATMUL.md) |
| TMATMUL_ACC | [TMATMUL_ACC](TMATMUL_ACC.md) |
| TMATMUL_BIAS | [TMATMUL_BIAS](TMATMUL_BIAS.md) |
| TMATMUL_MX | [TMATMUL_MX](TMATMUL_MX.md) |
| TMATMUL_MX_ACC | [TMATMUL_MX_ACC](TMATMUL_MX_ACC.md) |
| TMATMUL_MX_BIAS | [TMATMUL_MX_BIAS](TMATMUL_MX_BIAS.md) |
| TMAX | [TMAX](TMAX.md) |
| TMAXS | [TMAXS](TMAXS.md) |
| TMIN | [TMIN](TMIN.md) |
| TMINS | [TMINS](TMINS.md) |
| TMOV | [TMOV](TMOV.md) |
| TMUL | [TMUL](TMUL.md) |
| TMULS | [TMULS](TMULS.md) |
| TNEG | [TNEG](TNEG.md) |
| TNOT | [TNOT](TNOT.md) |
| TOR | [TOR](TOR.md) |
| TORS | [TORS](TORS.md) |
| TPACK | [TPACK](TPACK.md) |
| TPERMUTE | [TPERMUTE](TPERMUTE.md) |
| TPREFETCH | [TPREFETCH](TPREFETCH.md) |
| TRECIP | [TRECIP](TRECIP.md) |
| TRELU | [TRELU](TRELU.md) |
| TREM | [TREM](TREM.md) |
| TREMS | [TREMS](TREMS.md) |
| TROWARGMAX | [TROWARGMAX](TROWARGMAX.md) |
| TROWARGMIN | [TROWARGMIN](TROWARGMIN.md) |
| TROWEXPAND | [TROWEXPAND](TROWEXPAND.md) |
| TROWEXPANDADD | [TROWEXPANDADD](TROWEXPANDADD.md) |
| TROWEXPANDDIV | [TROWEXPANDDIV](TROWEXPANDDIV.md) |
| TROWEXPANDEXPDIF | [TROWEXPANDEXPDIF](TROWEXPANDEXPDIF.md) |
| TROWEXPANDMAX | [TROWEXPANDMAX](TROWEXPANDMAX.md) |
| TROWEXPANDMIN | [TROWEXPANDMIN](TROWEXPANDMIN.md) |
| TROWEXPANDMUL | [TROWEXPANDMUL](TROWEXPANDMUL.md) |
| TROWEXPANDSUB | [TROWEXPANDSUB](TROWEXPANDSUB.md) |
| TROWMAX | [TROWMAX](TROWMAX.md) |
| TROWMIN | [TROWMIN](TROWMIN.md) |
| TROWPROD | [TROWPROD](TROWPROD.md) |
| TROWSUM | [TROWSUM](TROWSUM.md) |
| TRSQRT | [TRSQRT](TRSQRT.md) |
| TSCATTER | [TSCATTER](TSCATTER.md) |
| TSEL | [TSEL](TSEL.md) |
| TSELS | [TSELS](TSELS.md) |
| TSHL | [TSHL](TSHL.md) |
| TSHLS | [TSHLS](TSHLS.md) |
| TSHR | [TSHR](TSHR.md) |
| TSHRS | [TSHRS](TSHRS.md) |
| TSHUF | [TSHUF](TSHUF.md) |
| TSQRT | [TSQRT](TSQRT.md) |
| TSTORE | [TSTORE](TSTORE.md) |
| TSTORE_ATOMIC_ADD | [TSTORE_ATOMIC_ADD](TSTORE_ATOMIC_ADD.md) |
| TSTORE_ATOMIC_AND | [TSTORE_ATOMIC_AND](TSTORE_ATOMIC_AND.md) |
| TSTORE_ATOMIC_DEC | [TSTORE_ATOMIC_DEC](TSTORE_ATOMIC_DEC.md) |
| TSTORE_ATOMIC_INC | [TSTORE_ATOMIC_INC](TSTORE_ATOMIC_INC.md) |
| TSTORE_ATOMIC_MAX | [TSTORE_ATOMIC_MAX](TSTORE_ATOMIC_MAX.md) |
| TSTORE_ATOMIC_MIN | [TSTORE_ATOMIC_MIN](TSTORE_ATOMIC_MIN.md) |
| TSTORE_ATOMIC_OR | [TSTORE_ATOMIC_OR](TSTORE_ATOMIC_OR.md) |
| TSTORE_ATOMIC_XOR | [TSTORE_ATOMIC_XOR](TSTORE_ATOMIC_XOR.md) |
| TSUB | [TSUB](TSUB.md) |
| TSUBS | [TSUBS](TSUBS.md) |
| TTRI | [TTRI](TTRI.md) |
| TUNPACK | [TUNPACK](TUNPACK.md) |
| TXOR | [TXOR](TXOR.md) |
| TXORS | [TXORS](TXORS.md) |

## 规范依据

本手册以 LinxISA 0.59.1 的[规范锁定文件](https://github.com/LinxISA/linx-isa/blob/7c658a8ce0ff89c1a7e0dd6ca47c9858aa062b27/isa/v0.59/pto-spec.lock.json)及其引用的操作条款为依据。数值行为采用锁定的 [pto-hardware-numeric-0.59.1-ieee-v1](https://github.com/PTO-ISA/pto-spec/blob/a89a53d48f5708328be609fe2e6296ac8bdb4bc2/spec/hardware-conformance-profile.json)。各操作的专用类型、布局和编码条款与公共数值规则共同构成接口合同。Reader/Writer 和便利重载属于库设计，其参数映射按各操作页说明。
