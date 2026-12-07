# TROWSUM

## 简介

将输入 Tile 的每一行沿列方向求和，产生每行一个结果。

## 示意图

![TROWSUM](../../figures/TROWSUM.svg)

## 数学语义

普通 Tile 输出与 Writer 输出描述统一使用 `TROWSUM`。

输入有效形状为 R×C：

```
dst[r,0] = sum(src[r,c], c = 0..C-1),  r = 0..R-1
```

逻辑输出为 R×1，dtype 与输入相同，不做广播、不读取旧 dst。归约范围由源的有效列数决定，padding 不参与求和。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <Writable tile_shape_out, Readable tile_shape_in>
void TROWSUM(tile_shape_out &&dst, tile_shape_in &&src);
```

| 参数 | 协议 | 普通 Tile | Reader 片段 | Writer 输出描述 |
| --- | --- | --- | --- | --- |
| `dst` | Writable | 支持 | 不接受 | 支持 |
| `src` | Readable | 支持 | 支持 | 不接受 |

例如 `VecTileM32<float,32,256,32,1>` 可以承载 32 个行结果，有效输出列数为 1。后续消费者必须按有效列数 1 使用结果，不能将整个物理载体视为有效数据。使用 Reader 选取归约结果时，还需满足消费算子对片段布局和有效形状的要求。

## 示例

### 基础用法

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Input = Tile<Location::Vec, float, 32, 32, BLayout::RowMajor>;
using Output = Tile<Location::Vec, float, 32, 1, BLayout::RowMajor>;
using InputGM = global_tensor<float, RowMajor<32, 32>>;
using InputGMInput = global_tensor<const float, RowMajor<32, 32>>;
using OutputGM = global_tensor<float, RowMajor<32, 1>>;

void row_sum(float *out, const float *in) {
  InputGMInput gi(in);
  OutputGM go(out);
  Input x;
  Output y;
  TLOAD(x, gi);
  TROWSUM(y, x);
  TSTORE(go, y);
}
```

输入 1024 个 float 全为 1 时，输出 32 个 float 全为 32。输出载体恰好 128 B。沿归约轴仅有一个有效元素 2 时，结果为 2，其余物理 padding 不参与计算。

以上结果由规范推导，示例未编译、未在硬件上运行。

## 约束

| 项目 | 规则 |
| --- | --- |
| 归约范围 | 由源的有效列数决定；R、C 均为正且不超过物理形状，物理容量不扩大归约范围，padding 不参与求和 |
| dtype | 输入输出相同：FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64 |
| 结果载体 | 普通 Local 使用 RowMajor 输入及相应的行结果载体，行结果的物理列数为 1，物理行数由目标容量和 dtype 推导。CUBE Local 保持 M16/M32 CELL 布局，物理列数保持源物理列数，物理行数为 M16 的 16 或 M32 的 32；两者的数学形状均为 R×1，目标容量按这些物理形状计算。不足 128 B 的结果仍需合法分配容量 |
| 容量 | Local 为 128 B..64 KiB，归约按该编码容量校验；源容量不设归约专用的 2048 B 上限 |
| 计算顺序 | 每行从同类型零开始，按列号递增逐项执行该 dtype 的加法；整数按位宽取模，浮点逐步舍入并汇总状态 |
| 别名 | 目标与源使用不同 Tile |
| Reader 输入 | 以选中 Part 作为完整归约域。选中列范围会改变求和范围：沿列切分的两段分别归约，不会自动合并为整行结果；仅按行切分且每段保留完整有效列时，才保持每行的完整归约。动态 R/C 从 src 读取，调用者须保证合法范围，不能认为所有动态错误都会先由 C++ wrapper 捕获。输出 padding 不应读取。不能将逐元素 TADD 的分片等价性直接套在归约上 |
| Writer 输出 | 输出 Part 表示结果几何，不能复用输入的大小；Part 可以有比逻辑 R×1 更宽的物理形状，写入范围由 Part 的物理大小决定，不能用 Parent 总容量代替。first 分配 Parent，middle/last 复用同一 Parent |
| 预检与发布 | 预检完整输入 definedness、编码、形状、目标容量和分配，失败发生在发布前。完成时将有效结果、所选 padding 和累计数值状态一并发布。默认 Null padding 未定义，其他 padding 按操作 dtype 确定 |
| padding 与发布 | 输出 padding 不应读取；默认 Null padding 未定义。预检完整输入的 definedness、编码、形状、目标容量和分配，失败发生在发布前；完成时将有效结果、所选 padding 和累计数值状态一并发布 |

## Bundle 对照

ISA 操作 `TROWSUM`：`BSTART.TEPL`，引擎 `SFU`、Mode `2`、Function `0`、选择码 `0x040`。

普通输入绑定完整已定义 Tile；参数角色允许 Reader 时，`B.SUBVIEW` 绑定已完成 Parent、Part 容量、128 B CELL 偏移及片段有效维度。普通输出绑定完整目标；参数角色允许 Writer 时，`B.ASSEMBLE` 绑定 Parent 身份及容量、Part 的 WriterSizeCode、CELL 偏移及阶段。按操作选择实际计算维度；Shared 结果还须满足发布和同步条件。

| 重载（按声明顺序） | 参数及指令绑定 |
| --- | --- |
| 1 | 无可选参数；B.DIM 绑定输入有效列/行及物理列。按源类型或显式 Reader 维度确定本次归约域，目标 descriptor 由结果公式推导 |
