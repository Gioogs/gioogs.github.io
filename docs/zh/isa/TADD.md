# TADD

## 简介

将两个 Local Tile 的对应有效元素相加，写入目标 Tile，由 VEC 引擎执行。

## 示意图

![TADD](../../figures/TADD.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = src0[r,c] + src1[r,c]
```

可选有效维度参数不改变元素类型或物理形状。不读取旧 dst，不广播，也不进行隐式类型提升；输出有效区域外的值不可依赖。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <Writable D, Readable A, Readable B>
void TADD(D &&dst, A &&src0, B &&src1,
          unsigned UserValidCol = 0, unsigned UserValidRow = 0,
          unsigned UserPhysicalCol = 0);
```

| 参数 | 协议 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| `dst` | Writable | 支持 | 不接受 | 支持 |
| `src0` | Readable | 支持 | 支持 | 不接受 |
| `src1` | Readable | 支持 | 支持 | 不接受 |

`UserValidCol`、`UserValidRow` 为本次计算的列数、行数（元素单位），`0` 取第一数值输入 `src0` 计算视图的有效维度；Reader 片段取本次 Part 描述中的有效维度。`UserPhysicalCol` 为本次物理列数（元素单位），`0` 保留计算视图的物理列描述。三个参数按轴独立选择。

## 示例

### 基础用法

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

调用者提供三个至少包含 1024 个 float 的 GM 区域。若 left 全为 1、right 全为 2，则 out 的 1024 个元素全为 3。U32 输入 `UINT32_MAX` 与 `1` 时结果为 0。

### Reader / Writer 分片

```cpp
using Parent = VecTileM32<float, 32, 8>;
using Large = VecTileM32<float, 32, 4>;
using Small = VecTileM32<float, 32, 2>;
// x/y 是已定义的 Parent。
TileReader<Parent> xr(x), yr(y);
TileWriter<Parent> output;
TADD(output.first<Large>(4), xr.read<Large>(4), yr.read<Large>(4));
TADD(output.middle<Small>(0), xr.read<Small>(0), yr.read<Small>(0));
TADD(output.last<Small>(2), xr.read<Small>(2), yr.read<Small>(2));
auto result = output.finish();
```

三次写入覆盖 [4,8)、[0,2)、[2,4) CELL，阶段不由位置决定：FIRST 不必位于零，LAST 不必位于物理末端。写入范围须不重叠、在 parent 内并满足最终合法前缀覆盖。

以上结果由规范推导，示例未编译、未在硬件上运行。

## 约束

| 项目 | 规则 |
| --- | --- |
| 操作数 | D/A/B 独立推导，允许普通 Tile 与片段混用；三者计算视图的 dtype、布局和计算形状一致，物理形状和容量匹配。输入有效区域须覆盖本次计算区域，输出有效区域为本次结果形状 |
| 元素类型 | FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64 |
| 存储 | Local；不接受 Shared 作为普通逐元素输入 |
| 布局 | 普通 RowMajor 或持久 Local CUBE_M16/M32，三个参数必须一致；M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL |
| 容量 | 有效区域装入物理载体；Local 活动分配容量 128 B..64 KiB |
| 维度 | `UserValidCol`/`UserValidRow`/`UserPhysicalCol` 按轴独立选择。本次计算的两轴均须为正，且不超过各计算视图的物理行列；非零 `UserPhysicalCol` 须覆盖本次有效列且不超过类型 Cols，它改变本次操作的寻址几何，不执行裁剪或布局转换 |
| 片段 | 操作几何由 Part 决定，不由 Writer Parent 的总容量决定；两个读取片段和写入片段须有相同 dtype、布局和计算形状，CELL 偏移可以不同，位置不决定阶段 |
| 别名 | 普通目标与源同名时执行 read-old/write-new，即读取操作前快照源；同一调用重复使用一个已定义源合法。Reader 借用的 parent 须在本次读取完成前保持有效；Local Writer 的 OPEN parent 只能作为组装目标 |
| 数值 | 整数加法按操作位宽取模；浮点加法使用操作 dtype 计算，不隐式提升为 FP32，默认舍入 RNE，状态位随结果一并发布 |
| padding 与发布 | 默认 Null padding 未定义；Zero/Max/Min 按所选 dtype 定义有效区域外的物理元素。输入合法性、definedness、维度、容量和分配检查在发布前完成；静态非法调用应诊断，动态非法绑定按架构 fault 处理 |

## Bundle 对照

ISA 操作 `TADD`：`BSTART.TEPL`，引擎 `VEC`、Mode `0`、Function `0`、选择码 `0x000`。

普通输入绑定完整已定义 Tile；参数角色允许 Reader 时，`B.SUBVIEW` 绑定已完成 Parent、Part 容量、128 B CELL 偏移及片段有效维度。普通输出绑定完整目标；参数角色允许 Writer 时，`B.ASSEMBLE` 绑定 Parent 身份及容量、Part 的 WriterSizeCode、CELL 偏移及阶段。

| 重载 | 参数及指令绑定 |
| --- | --- |
| 1 | B.DIM 从第一输入计算视图取得，LB0/LB1/LB2 为有效列/行/物理列。UserValidCol/Row/PhysicalCol 按轴独立选择，库实参 0 选默认，实际 B.DIM 绑定正值；非零值按元素单位校验 |
