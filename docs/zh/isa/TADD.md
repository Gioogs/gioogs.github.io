# TADD

将两个 [Local Tile](../README.md#公共概念) 的对应有效元素相加，写入目标 Tile。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TADD)）。

## 指令示意图

![TADD](../../figures/TADD.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = src0[r,c] + src1[r,c]
```

可选有效维度参数不改变元素类型或物理形状。不读取旧 `dst`，不广播，也不进行隐式类型提升。输出有效区域外的值不可依赖。函数返回 `void`，结果位于 `dst`。

整数加法按操作位宽取模；浮点加法与状态位遵守[逐元素执行合同](https://linxisa.github.io/PTO-C/#Numerics--逐元素执行合同)。

## C++ 接口

```cpp
using AddTile = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
AddTile x, y, z;
unsigned UserValidCol = 0, UserValidRow = 0, UserPhysicalCol = 0;
TADD(z, x, y, UserValidCol, UserValidRow, UserPhysicalCol);
```

`x`、`y` 是输入，`z` 是输出。普通 [Tile](../README.md#公共概念) 可以直接传给 `TADD`：[`Readable`](../README.md#公共概念) 接受已定义普通 Tile，[`Writable`](../README.md#公共概念) 接受普通目标 Tile。普通 Tile 可在不同调用中扮演输入或输出。

| 参数 | 实参 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- | --- |
| `dst` | `z` | 输出 | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | `x` | 输入 | 第一数值输入 | 必填 |
| `src1` | `y` | 输入 | 第二数值输入 | 必填 |
| `UserValidCol` | `UserValidCol` | 输入 | 本次计算列数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserValidRow` | `UserValidRow` | 输入 | 本次计算行数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserPhysicalCol` | `UserPhysicalCol` | 输入 | 本次物理列数，元素单位；0 保留计算视图物理列 | 0 |

| 参数 | 协议或存储角色 | 普通 Tile | [Reader 片段](../README.md#公共概念) | [Writer 输出描述](../README.md#公共概念) |
| --- | --- | --- | --- | --- |
| `dst` | `Writable` | 支持 | 不接受 | 支持 |
| `src0` | `Readable` | 支持 | 支持 | 不接受 |
| `src1` | `Readable` | 支持 | 支持 | 不接受 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](https://linxisa.github.io/PTO-C/#CommonTypes--有效维度与输出元数据)。

## 示例

下面的[设备函数](../README.md#公共概念)将 [GM](../README.md#公共概念)（全局内存）中两个 32×32 的 FP32 矩阵逐元素相加，并把结果写回 GM。调用者提供两个已初始化的输入区域和一个独立的可写区域，每个区域容纳 1024 个 float。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using AddTile = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
using AddGM = global_tensor<float, RowMajor<32, 32>>;
using AddGMInput = global_tensor<const float, RowMajor<32, 32>>;

void add32(float *out, const float *left, const float *right) {
  AddGMInput gx(left), gy(right);
  AddGM gz(out);
  AddTile x, y, z;
  TLOAD(x, gx);
  TLOAD(y, gy);
  TADD(z, x, y);
  TSTORE(gz, z);
}
```

`gx`、`gy` 和 `gz` 描述 GM 区域的位置、形状和布局。声明 `x`、`y` 和 `z` 则给出了当前 PE（处理单元）的 Local Tile 类型。第一次加载前，输入值在 GM 中。两次 `TLOAD` 分别产生可供 `TADD` 读取的 `x` 和 `y`，`TADD` 产生 `z`，最后的 `TSTORE` 读取 `z` 并更新 `out`。若 `left` 全为 1、`right` 全为 2，写回的 1024 个元素均为 3。

四个 PE 可以各自执行这个函数。假设三个 GM 数组各有 4096 个元素，调用者已取得当前 PE 的编号 `pe`（0 至 3）。各 PE 调用 `add32(out + 1024 * pe, left + 1024 * pe, right + 1024 * pe)`，便会写入四段不重叠的 GM 输出。每个 PE 使用自己的 `x`、`y` 和 `z`。GM 分块由调用者传入的指针决定。

U32 输入 `UINT32_MAX` 与 `1`，结果为 0。这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

| 元素类型 | 布局 |
| --- | --- |
| FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64（实现待验证） | 普通 RowMajor 或持久 Local CUBE_M16/M32，三个参数必须一致 |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](https://linxisa.github.io/PTO-C/#ElementwiseRules--readerwriter-与别名)。
- 三个操作数为独立类型；计算视图的 dtype、物理形状、布局和容量匹配。
- 存储为 Local；不接受 Shared 作为普通逐元素输入。
- 有效区域装入物理载体；Local 活动[分配容量](https://linxisa.github.io/PTO-C/#CommonTypes--local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `UserValidCol`、`UserValidRow` | 按每一轴独立选择有效维度：非零参数为本次覆写，零参数取第一数值输入计算视图的有效维度 |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| `UserPhysicalCol` | 非零值以元素为单位，须覆盖本次有效列且不超过类型 `Cols`，并满足布局及容量规则。它改变本次操作的[寻址几何](https://linxisa.github.io/PTO-C/#CommonTypes--物理列覆写)，不执行裁剪或布局转换 |
| 同名或重复的源 | 同一调用重复使用一个已定义源合法。普通目标与源同名时执行 read-old/write-new |
| Reader 描述借用的旧 parent | 必须在本次读取完成前保持有效 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](https://linxisa.github.io/PTO-C/#ElementwiseRules--readerwriter-与别名)。

## 分片

允许普通 Tile 与片段混用；三者计算视图具有相同 dtype 和布局，输入有效区域须覆盖本次计算区域，输出有效区域为本次结果形状。Writer 取 Part 的几何，不取 Parent 总容量。完整接口见 [TileReader](https://linxisa.github.io/PTO-C/#Reader) 和 [TileWriter](https://linxisa.github.io/PTO-C/#Writer)。

- 两个读取片段和写入片段须有相同 dtype、布局和计算形状。
- CELL 偏移可以不同，位置不决定阶段。
- 操作几何由 Part 决定，不由 Writer Parent 的总容量决定。
- Writer 输出描述不能放到任何输入位置。
- Local Writer 的 OPEN parent 只能作为组装目标。Writer 输出范围独立满足覆盖规则，`finish` 后才交出完成的 parent。

### 读取片段

```cpp
using Parent = VecTileM32<float, 32, 8>;
using Part = VecTileM32<float, 32, 4>;
void read_twice(Part &dst, Parent &src) {
  TileReader<Parent> reader(src);
  TADD(dst, reader.read<Part>(0), reader.read<Part>(0));
}
```

`src` 已定义，`dst` 为独立输出。两次读取同一个起始片段合法；该片段全为 3 时，输出全为 6。Reader 不消耗或修改源。

### 写入片段

```cpp
using Parent = VecTileM32<float, 32, 8>;
using Large = VecTileM32<float, 32, 4>;
using Small = VecTileM32<float, 32, 2>;
// x/y 是已定义 Parent；以下使用新接口。
TileReader<Parent> xr(x), yr(y);
TileWriter<Parent> output;
TADD(output.first<Large>(4), xr.read<Large>(4), yr.read<Large>(4));
TADD(output.middle<Small>(0), xr.read<Small>(0), yr.read<Small>(0));
TADD(output.last<Small>(2), xr.read<Small>(2), yr.read<Small>(2));
auto result = output.finish();
```

三次写入覆盖 [4,8)、[0,2)、[2,4) CELL，阶段不由位置决定。FIRST 不必位于零，LAST 不必位于物理末端。范围须不重叠、在 parent 内并满足最终合法前缀覆盖；片段 dtype、布局、容量和更强对齐按架构校验。
