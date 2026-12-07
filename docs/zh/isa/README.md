# PTO-C 操作列表

本目录是 PTO-C TileOP 接口的操作参考，每个操作一页。各页内容以 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)为准。

目前收录 5 个操作页，按类别列出。

## 逐元素

- [TADD](TADD.md) - 将两个 Local Tile 的对应有效元素相加，写入目标 Tile，由 VEC 引擎执行。

## 轴归约

- [TROWSUM](TROWSUM.md) - 将输入 Tile 的每一行沿列方向求和，产生每行一个结果，由 SFU 引擎执行。

## 内存（GM <-> Tile）

- [TLOAD](TLOAD.md) - 将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换，由 TLSU 引擎执行。
- [TSTORE](TSTORE.md) - 把已定义 Local 或已发布 Shared 源的有效矩形写入 GM，由 TLSU 引擎执行。

## 矩阵乘

- [TMATMUL](TMATMUL.md) - 以零为初值累加 A×B 的乘积之和，再执行 options 选定的后处理，由 CUBE 引擎执行。
