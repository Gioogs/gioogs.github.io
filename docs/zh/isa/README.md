# PTO-C 操作列表

本目录是 PTO-C TileOP 接口的操作参考，每个操作一页。各页内容以 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)为准。

各页的接口和示例取自待实现的规范，不是已发布 SDK 的接口。规范状态和照示例编译失败时的处理办法见[项目总览](../../../README.md)开头。

目前收录 5 个操作页，按类别列出。各页用到的公共概念在[文档导航](../README.md#公共概念)中定义。

## 逐元素

- [TADD](TADD.md) - 将两个 Local Tile 的对应有效元素相加，写入目标 Tile。

## 轴归约

- [TROWSUM](TROWSUM.md) - 将输入 Tile 的每一行沿列方向求和，产生每行一个结果。

## 内存（GM <-> Tile）

- [TLOAD](TLOAD.md) - 将 GM 数据加载到 Local 或 Shared Tile；目标为 Local CUBE 时同时完成 ND→CELL 布局转换。
- [TSTORE](TSTORE.md) - 把已定义 Local 或已发布 Shared 源的有效矩形写入 GM；CUBE 源按逻辑元素转换为 GM ND 排列。

## 矩阵乘

- [TMATMUL](TMATMUL.md) - 以零为初值，加上乘积之和，再执行 options 选定的后处理。
