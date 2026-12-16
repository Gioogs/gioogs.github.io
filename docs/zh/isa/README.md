# PTO-C 操作列表

本目录是 PTO-C TileOP 接口的操作参考，每个操作一页。各页内容以 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)为准。

目前收录 53 个操作页，按类别列出。各页用到的公共概念在[文档导航](../README.md#公共概念)中定义。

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

## 内存（GM <-> Tile）

- [TLOAD](TLOAD.md) - 将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。
- [TSTORE](TSTORE.md) - 把已定义 Local 或已发布 Shared 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。

## 矩阵乘

- [TMATMUL](TMATMUL.md) - 以零为初值，加上乘积之和，再执行 options 选定的后处理。
