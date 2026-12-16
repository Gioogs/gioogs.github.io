# PTO-C 操作列表

本目录是 PTO-C TileOP 接口的操作参考，每个操作一页。各页内容以 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)为准。

目前收录 131 个操作页，按类别列出。各页用到的公共概念在[文档导航](../README.md#公共概念)中定义。

## 逐元素

- [TABS](TABS.md) - 逐元素计算绝对值，写入目标 Tile。
- [TADD](TADD.md) - 将两个 Local Tile 的对应有效元素相加，写入目标 Tile。
- [TAND](TAND.md) - 对有效区域逐元素按位与；另有 PredicateCell 专用重载。
- [TDIV](TDIV.md) - 将两个 Local Tile 的对应有效元素相除，写入目标 Tile；整数类型使用整数结果。
- [TEXP](TEXP.md) - 逐元素计算 exp(x)，写入目标 Tile。
- [TEXPDIF](TEXPDIF.md) - 逐元素计算 exp(src0-src1)；支持 FP16/BF16 到 FP32 的混合精度配对。
- [TFMA](TFMA.md) - 逐元素计算融合乘加 src0*src1+src2，写入目标 Tile。
- [TLOG](TLOG.md) - 逐元素计算自然对数，写入目标 Tile。
- [TMAX](TMAX.md) - 取两个 Local Tile 对应有效元素的较大值，写入目标 Tile。
- [TMIN](TMIN.md) - 取两个 Local Tile 对应有效元素的较小值，写入目标 Tile。
- [TMUL](TMUL.md) - 将两个 Local Tile 的对应有效元素相乘，写入目标 Tile。
- [TNEG](TNEG.md) - 逐元素计算相反数，写入目标 Tile。
- [TNOT](TNOT.md) - 逐元素按位取反，写入目标 Tile。
- [TOR](TOR.md) - 对有效区域逐元素按位或；另有 PredicateCell 专用重载。
- [TRECIP](TRECIP.md) - 逐元素计算 1/x，写入目标 Tile。
- [TRELU](TRELU.md) - 逐元素计算 max(x,0)，写入目标 Tile。
- [TREM](TREM.md) - 计算两个 Local Tile 对应有效元素相除的余数，写入目标 Tile。
- [TRSQRT](TRSQRT.md) - 逐元素计算 1/sqrt(x)，写入目标 Tile。
- [TSEL](TSEL.md) - 按谓词 Tile 或 GPR 位掩码逐元素选择 when_true 或 when_false。
- [TSHL](TSHL.md) - 逐元素左移，实际移位量取 src1 的无符号低 log2(W) 位。
- [TSHR](TSHR.md) - 逐元素右移；有符号补符号位，无符号补零。
- [TSQRT](TSQRT.md) - 逐元素计算平方根，写入目标 Tile。
- [TSUB](TSUB.md) - 将两个 Local Tile 的对应有效元素相减，写入目标 Tile。
- [TXOR](TXOR.md) - 对有效区域逐元素按位异或；另有 PredicateCell 专用重载。

## 标量

- [TADDS](TADDS.md) - 逐元素加标量，写入目标 Tile。
- [TANDS](TANDS.md) - 逐元素与标量按位与，写入目标 Tile。
- [TDIVS](TDIVS.md) - 逐元素除以标量，写入目标 Tile。
- [TEXPANDS](TEXPANDS.md) - 将目标有效区域每个元素设为标量 s（标量填充）。
- [TMAXS](TMAXS.md) - 逐元素取与标量的较大值，写入目标 Tile。
- [TMINS](TMINS.md) - 逐元素取与标量的较小值，写入目标 Tile。
- [TMULS](TMULS.md) - 逐元素乘标量，写入目标 Tile。
- [TORS](TORS.md) - 逐元素与标量按位或，写入目标 Tile。
- [TREMS](TREMS.md) - 逐元素计算除以标量的余数，写入目标 Tile。
- [TSELS](TSELS.md) - 按谓词逐元素选择 src_true 或标量 false_scalar。
- [TSHLS](TSHLS.md) - 逐元素左移标量位，实际移位量取标量的无符号低 log2(W) 位。
- [TSHRS](TSHRS.md) - 逐元素右移标量位；有符号补符号位，无符号补零。
- [TSUBS](TSUBS.md) - 逐元素减标量，写入目标 Tile。
- [TXORS](TXORS.md) - 逐元素与标量按位异或，写入目标 Tile。

## 轴归约

- [TCOLARGMAX](TCOLARGMAX.md) - 沿行归约，输出每列最大值的最小行索引（1×C，U32）。
- [TCOLARGMIN](TCOLARGMIN.md) - 沿行归约，输出每列最小值的最小行索引（1×C，U32）。
- [TCOLMAX](TCOLMAX.md) - 沿行归约，输出每列的最大值（1×C）。
- [TCOLMIN](TCOLMIN.md) - 沿行归约，输出每列的最小值（1×C）。
- [TCOLPROD](TCOLPROD.md) - 沿行归约，输出每列的乘积（1×C）。
- [TCOLSUM](TCOLSUM.md) - 沿行归约，输出每列的和（1×C）。
- [TROWARGMAX](TROWARGMAX.md) - 沿列归约，输出每行最大值的最小列索引（R×1，U32）。
- [TROWARGMIN](TROWARGMIN.md) - 沿列归约，输出每行最小值的最小列索引（R×1，U32）。
- [TROWMAX](TROWMAX.md) - 沿列归约，输出每行的最大值（R×1）。
- [TROWMIN](TROWMIN.md) - 沿列归约，输出每行的最小值（R×1）。
- [TROWPROD](TROWPROD.md) - 沿列归约，输出每行的乘积（R×1）。
- [TROWSUM](TROWSUM.md) - 将输入 Tile 的每一行沿列方向求和，产生每行一个结果。

## 广播

- [TCOLEXPAND](TCOLEXPAND.md) - 将广播源第 0 行的列值沿行方向展开到目标（dst[r,c]=src[0,c]）。
- [TCOLEXPANDADD](TCOLEXPANDADD.md) - 逐元素加列广播值：dst[r,c] = x+v，v=src1[0,c]。
- [TCOLEXPANDDIV](TCOLEXPANDDIV.md) - 逐元素除以列广播值：dst[r,c] = x/v，v=src1[0,c]。
- [TCOLEXPANDEXPDIF](TCOLEXPANDEXPDIF.md) - 计算 exp(x−v)，v 为列广播值；支持 FP16/BF16→FP32 混合精度。
- [TCOLEXPANDMAX](TCOLEXPANDMAX.md) - 逐元素取与列广播值的较大值：dst[r,c] = max(x,v)。
- [TCOLEXPANDMIN](TCOLEXPANDMIN.md) - 逐元素取与列广播值的较小值：dst[r,c] = min(x,v)。
- [TCOLEXPANDMUL](TCOLEXPANDMUL.md) - 逐元素乘列广播值：dst[r,c] = x×v，v=src1[0,c]。
- [TCOLEXPANDSUB](TCOLEXPANDSUB.md) - 逐元素减列广播值：dst[r,c] = x−v，v=src1[0,c]。
- [TROWEXPAND](TROWEXPAND.md) - 将每行的广播值沿列方向展开到目标（dst[r,c]=src[r,slot]）。
- [TROWEXPANDADD](TROWEXPANDADD.md) - 逐元素加行广播值：dst[r,c] = x+v，v=src1[r,slot]。
- [TROWEXPANDDIV](TROWEXPANDDIV.md) - 逐元素除以行广播值：dst[r,c] = x/v，v=src1[r,slot]。
- [TROWEXPANDEXPDIF](TROWEXPANDEXPDIF.md) - 计算 exp(x−v)，v 为行广播值；支持 FP16/BF16→FP32 混合精度。
- [TROWEXPANDMAX](TROWEXPANDMAX.md) - 逐元素取与行广播值的较大值：dst[r,c] = max(x,v)。
- [TROWEXPANDMIN](TROWEXPANDMIN.md) - 逐元素取与行广播值的较小值：dst[r,c] = min(x,v)。
- [TROWEXPANDMUL](TROWEXPANDMUL.md) - 逐元素乘行广播值：dst[r,c] = x×v，v=src1[r,slot]。
- [TROWEXPANDSUB](TROWEXPANDSUB.md) - 逐元素减行广播值：dst[r,c] = x−v，v=src1[r,slot]。

## 比较与转换

- [TCMP](TCMP.md) - 按 Mode 逐元素比较两个数值源，布尔结果写入 Predicate 输出。
- [TCMPS](TCMPS.md) - 按 Mode 逐元素比较数值源与标量；谓词 Tile 输出或返回 uint64_t GPR 掩码。
- [TCVT](TCVT.md) - 按 RMode 将元素数值转换为目标 dtype；含 E8M0/E6M2/RCPE6M2 与 packed 格式配对。

## 序列、三角与 Local 索引重排

- [TCI](TCI.md) - 生成一维序列 dst[r,c] = s+c 或 s-c（Local RowMajor，ValidRow=1）。
- [TCI_2D](TCI_2D.md) - 生成二维序列 dst[r,c] = s+r*row_step+c*col_step（CUBE_M16/M32，步长 -1/0/1）。
- [TCI_COL](TCI_COL.md) - 生成按列递增序列 dst[r,c] = s+c（等价于步长 (0,1)）。
- [TCI_ROW](TCI_ROW.md) - 生成按行递增序列 dst[r,c] = s+r（等价于步长 (1,0)）。
- [TGATHER](TGATHER.md) - 按行索引重排：dst[r,c] = src[off[r,c],c]，off 为 Local 逻辑行号。
- [TSCATTER](TSCATTER.md) - 按行索引散布：目标先写全零位，再 dst[off[r,c],c] = src[r,c]。
- [TTRI](TTRI.md) - 生成下三角矩阵 dst[r,c] = (c <= r ? 1 : 0)，对角线偏移 0。

## CUBE 字节与 word 重排

- [TGPR2T](TGPR2T.md) - 将四个 GPR 的谓词位按行打包为 U8 Tile（M32 32×4 或 M16 16×8）。
- [TPACK](TPACK.md) - 每个 raw word 从两源低 W0/W1 字节拼接，其余高位清零（control 控制）。
- [TPERMUTE](TPERMUTE.md) - 按逐字节局部表索引从两个 CUBE 输入选字节组成输出。
- [TSHUF](TSHUF.md) - 按 controls/control 在行 segment 内选择来源行（UP/DOWN/BFLY/IDX，越界 SELF/ZERO）。
- [TUNPACK](TUNPACK.md) - 从每个源 raw word 的 byte offset 取 byte count 字节，右对齐零扩展。

## 存储与传输

- [GMOV](GMOV.md) - 从 peer_tid 所指定 PE 的 Local 源片段复制到当前参与 PE 的目标（四 PE collective）。
- [TMOV](TMOV.md) - 复制源 payload 及 definedness 到新目标；Local↔Shared 方向执行 CUBE↔ND 转换与发布。
- [TPREFETCH](TPREFETCH.md) - 为四个 PE 请求 GM 矩形预取，无 Tile 输出，不替代 TLOAD 或同步。

## 索引 GM 读写

- [MGATHER](MGATHER.md) - 按字节位移索引读 GM：dst[r,c] = src[base+offset[r,c]]；含 IndexedByteRange 范围重载。
- [MGATHER_MASK](MGATHER_MASK.md) - 带 mask 的索引 GM 读取；mask=0 位置按 Pad 填充，支持 U8 与 CUBE 谓词掩码。
- [MSCATTER](MSCATTER.md) - 按字节位移索引写 GM：src[r,c] 写入 base+offset[r,c]；含 IndexedByteRange 范围重载。
- [MSCATTER_MASK](MSCATTER_MASK.md) - 带 mask 的索引 GM 写入；mask=0 位置保留内存原值，支持 U8 与 CUBE 谓词掩码。

## GM 原子更新与归约

- [MGATHER_ADD](MGATHER_ADD.md) - 原子加：new = old + value，old 输出更新前的 GM 值；支持浮点与整数。
- [MGATHER_AND](MGATHER_AND.md) - 原子按位与：new = old & value，old 输出更新前的 GM 值。
- [MGATHER_CAS](MGATHER_CAS.md) - 原子比较交换：old == expected 时写入 replacement，observedOld 返回旧值。
- [MGATHER_DEC](MGATHER_DEC.md) - 原子回绕递减：new = (old == 0 || old > limit) ? limit : old-1。
- [MGATHER_EXCH](MGATHER_EXCH.md) - 原子交换：new = value，old 输出更新前的 GM 值。
- [MGATHER_INC](MGATHER_INC.md) - 原子回绕递增：new = old >= limit ? 0 : old+1。
- [MGATHER_MAX](MGATHER_MAX.md) - 原子取最大：new = max(old,value)，old 输出更新前的 GM 值。
- [MGATHER_MIN](MGATHER_MIN.md) - 原子取最小：new = min(old,value)，old 输出更新前的 GM 值。
- [MGATHER_OR](MGATHER_OR.md) - 原子按位或：new = old | value，old 输出更新前的 GM 值。
- [MGATHER_XOR](MGATHER_XOR.md) - 原子按位异或：new = old ^ value，old 输出更新前的 GM 值。
- [MSCATTER_ADD](MSCATTER_ADD.md) - 原子加：new = old + value，仅更新 GM，无旧值输出。
- [MSCATTER_AND](MSCATTER_AND.md) - 原子按位与：new = old & value，仅更新 GM。
- [MSCATTER_DEC](MSCATTER_DEC.md) - 原子回绕递减：new = (old == 0 || old > limit) ? limit : old-1，仅更新 GM。
- [MSCATTER_INC](MSCATTER_INC.md) - 原子回绕递增：new = old >= limit ? 0 : old+1，仅更新 GM。
- [MSCATTER_MAX](MSCATTER_MAX.md) - 原子取最大：new = max(old,value)，仅更新 GM。
- [MSCATTER_MIN](MSCATTER_MIN.md) - 原子取最小：new = min(old,value)，仅更新 GM。
- [MSCATTER_OR](MSCATTER_OR.md) - 原子按位或：new = old | value，仅更新 GM。
- [MSCATTER_POPC](MSCATTER_POPC.md) - 每个 lane 对目标 U32 原子加一（populate count），重复地址贡献多次。
- [MSCATTER_XOR](MSCATTER_XOR.md) - 原子按位异或：new = old ^ value，仅更新 GM。

## 内存（GM <-> Tile）

- [TLOAD](TLOAD.md) - 将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。
- [TSTORE](TSTORE.md) - 把已定义 Local 或已发布 Shared 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。

## 地址与块操作

- [TLEA](TLEA.md) - 将元素索引转换为 64 位字节位移，不访问 GM。
- [TIMG2COL](TIMG2COL.md) - 从 GM feature-map 提取卷积窗口，输出 Local CUBE 或 Shared ND。

## 规则地址原子写回

- [TSTORE_ATOMIC_ADD](TSTORE_ATOMIC_ADD.md) - 规则地址原子加：new = old + src；支持浮点与整数，无 Local 返回值。
- [TSTORE_ATOMIC_AND](TSTORE_ATOMIC_AND.md) - 规则地址原子按位与：new = old & src。
- [TSTORE_ATOMIC_DEC](TSTORE_ATOMIC_DEC.md) - 规则地址原子回绕递减：new = (old == 0 \|\| old > limit) ? limit : old-1，src 表示 limit。
- [TSTORE_ATOMIC_INC](TSTORE_ATOMIC_INC.md) - 规则地址原子回绕递增：new = old >= limit ? 0 : old+1，src 表示 limit。
- [TSTORE_ATOMIC_MAX](TSTORE_ATOMIC_MAX.md) - 规则地址原子取最大：new = max(old, src)。
- [TSTORE_ATOMIC_MIN](TSTORE_ATOMIC_MIN.md) - 规则地址原子取最小：new = min(old, src)。
- [TSTORE_ATOMIC_OR](TSTORE_ATOMIC_OR.md) - 规则地址原子按位或：new = old \| src。
- [TSTORE_ATOMIC_XOR](TSTORE_ATOMIC_XOR.md) - 规则地址原子按位异或：new = old ^ src。

## 矩阵乘

- [TMATMUL](TMATMUL.md) - 以零为初值，加上乘积之和，再执行 options 选定的后处理。
- [TMATMUL_ACC](TMATMUL_ACC.md) - 计算显式累加输入 C 与 A×B 之和，经所选后处理产生独立输出 D。
- [TMATMUL_BIAS](TMATMUL_BIAS.md) - 先从零累加乘积，再按列加上 bias，最后执行 options 选定的后处理。
- [TMATMUL_MX](TMATMUL_MX.md) - 以零为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。
- [TMATMUL_MX_ACC](TMATMUL_MX_ACC.md) - 以C为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。
- [TMATMUL_MX_BIAS](TMATMUL_MX_BIAS.md) - 以零为初值累加按组缩放后的乘积，在 K 累加完成后加上按列广播的 bias，再执行 options 选定的后处理。

## 矩阵-向量（GEMV）

- [TGEMV](TGEMV.md) - 以零为初值，加上乘积之和，再执行 options 选定的后处理；数学为 vec[1,K]×mtx[K,N]，仅 Local。
- [TGEMV_ACC](TGEMV_ACC.md) - 以C为初值，加上乘积之和，再执行 options 选定的后处理。
- [TGEMV_BIAS](TGEMV_BIAS.md) - 先从零累加乘积，再按列加上 bias，最后执行 options 选定的后处理。
- [TGEMV_MX](TGEMV_MX.md) - 以零为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。
- [TGEMV_MX_ACC](TGEMV_MX_ACC.md) - 以C为初值，加上按组缩放后的乘积之和，再执行 options 选定的后处理。
- [TGEMV_MX_BIAS](TGEMV_MX_BIAS.md) - 以零为初值累加按组缩放后的乘积，在 K 累加完成后加上按列广播的 bias，再执行 options 选定的后处理。
