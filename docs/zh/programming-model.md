---
---
# TileOP 编程模型

本页给出 TileOP 的基本使用模型。

## 一个 PE 计算一块数据

下面的设备函数将 GM（全局内存）中两个 32×32 的 FP32 矩阵逐元素相加，并把结果写回 GM。调用者提供两个已初始化的输入区域和一个独立的可写区域，每个区域容纳 1024 个 float。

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

`gx`、`gy` 和 `gz` 描述 GM 区域的位置、形状和布局。声明 `x`、`y` 和 `z` 则给出了当前 PE（处理单元）的 Local Tile 类型。第一次加载前，输入值在 GM 中。两次 TLOAD 分别产生可供 TADD 读取的 x 和 y，TADD 产生 z，最后的 TSTORE 读取 z 并更新 out。若 left 全为 1、right 全为 2，写回的 1024 个元素均为 3。[TLOAD](isa/TLOAD.md) · [TADD](isa/TADD.md) · [TSTORE](isa/TSTORE.md)

四个 PE 可以各自执行这个函数。假设三个 GM 数组各有 4096 个元素，调用者已取得当前 PE 的编号 `pe`（0 至 3）。各 PE 调用 `add32(out + 1024 * pe, left + 1024 * pe, right + 1024 * pe)`，便会写入四段不重叠的 GM 输出。每个 PE 使用自己的 x、y 和 z。GM 分块由调用者传入的指针决定。

## 四个 PE 共同产生一个 Shared Tile

下面是设备函数体内的一段 Local→Shared 搬运代码。同一 core 的四个 PE 执行到同一个 `TMOV<15>` 调用位置，各自持有已初始化的 `local`（类型为 `Shape`）和编号 `pe`（0 至 3）。四次提交写入同一轮的同一个 Shared 目标。

```cpp
using Shape = Tile<Location::Vec, uint64_t, 4, 16, BLayout::RowMajor, 4, 8>;
using Row = Tile<Location::Vec, uint64_t, 1, 16, BLayout::RowMajor, 1, 8>;

TileWriter<SharedTile<Shape>> writer;
TMOV<15>(writer.single<Row>(pe), local);
auto shared = writer.finish();
```

每个 PE 提供自己 Local Tile 的第一行。一行占 16 个 uint64_t，即一个 128 B CELL，其中前 8 个元素有效。`pe` 在这里用作目标 CELL 偏移，因此 PE2 提供的 8 个值落在 Shared 结果第 2 行（从 0 计数）。模板实参 15 选中四个 PE，四个参与者在同一调用位置各提交一次。

收齐参与者并满足覆盖条件后，这一轮写入的 Shared 结果发布。先到达的参与者在该操作的 STOP 处等待完成。`finish()` 返回句柄 `shared`，指向这次协作产生的 Shared Tile。此后，参与 PE 可以通过 Shared→Local 的 TMOV 读取已发布的结果，分别得到自己的 Local 副本。具体参与掩码、发布时机和源目标形状按传输方向查询。[TMOV](isa/TMOV.md) · [Shared 存储合同](storage-boundaries.md)

## 用 CUBE 计算矩阵乘

CUBE 执行矩阵乘。对于逻辑形状为 M×K 的 A 和 K×N 的 B，输出 D 为 M×N，每个输出元素沿 K 维累加乘积。Local 输入分别用 Left 和 Right 角色指定存储布局。下面的函数接收已经加载的四个输入块，将 K=32 分成两次 K=16 的计算。每块 A 有 16 行 16 列，每块 B 有 16 行 8 列，两次调用都计算结果中的同一组 16×8 个位置。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Left  = CubeTileM16<float, 16, 16>;
using Right = CubeTileN8<float, 16, 8>;
using Acc   = CubeAccumulatorM16<float, 16, 8>;

void multiply(Acc &result, Left &a0, Right &b0, Left &a1, Right &b1) {
    Acc partial;
    TMATMUL(partial, a0, b0, fixp::keep_acc().raw_acc());
    TMATMUL_ACC(result, partial, a1, b1, fixp::keep_acc().acc_hint());
}
```

第一笔计算得到 FP32 累加结果 `partial = a0 × b0`，`raw_acc()` 使它作为原始累加器输出。第二笔显式读取 partial，得到 `result = partial + a1 × b1`。`acc_hint()` 提示硬件可重用缓存中的累加值。若四块输入全为 1，每个输出位置先得到 16，最终得到 32。最后一笔可按目标类型选择 FIXP 转换或激活。含 GM 加载和写回的例子见 [TMATMUL_ACC](isa/TMATMUL_ACC.md)，后处理组合见 [矩阵 Options](options.md)。

### 四个 PE 共同完成一次矩阵乘

读 `TMATMUL(d, a, b)` 时，先看 a、b 的声明。两个输入都是 Local 时，每个执行调用的 PE 用自己的 A、B 计算自己的 D。B 使用 SharedTile 时（A 可为 Local 或 Shared），该重载选择四 PE 协作矩阵乘。调用者须让同一 core 的四个 PE 到达同一协作调用位置。

取 M=64、N=8、K=32，计算 C=A×B。A 和 B 均为已发布的 Shared Tile，同一个 core 的四个 PE 在同一协作调用位置执行下面的设备函数，使用同一组 Shared 输入身份。每个 PE 提供自己的 Local 输出 d。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace cooperative_matmul {
using A = SharedTile<SharedMatrixLeft<__half, 64, 32, 64, 32>>;
using B = SharedTile<SharedMatrixRight<__half, 8, 32, 8, 32>>;
using D = CubeAccumulatorM16<float, 16, 8>;

void product(D &d, A &a, B &b) {
    TMATMUL(d, a, b, fixp::keep_acc());
}
}
```

A 的有效形状为 64×32。B 的数学形状为 K×N，在默认转置设置下，SharedMatrixRight 按 N×K 存储，因此其类型写为 8×32。此重载从 Shared A 推导整个 core 的 groupM=64。四个 PE 共同参加同一次矩阵操作，结果沿 M 维分配到各 PE 的 Local M16 输出。

| PE | 在完整 C 中的行号（从 0 计数） | 本 PE 的 d 有效形状 |
| --- | --- | --- |
| PE0 | 0～15 | 16×8 |
| PE1 | 16～31 | 16×8 |
| PE2 | 32～47 | 16×8 |
| PE3 | 48～63 | 16×8 |

每个结果元素累加 32 项乘积。若 A/B 全为 1，四个 PE 各自得到 128 个值为 32 的 FP32 元素。后续可由各 PE 使用 TSTORE 写入 C 对应的 GM 行块；按连续行存储时，每块的起点为输出基址加 128×pe 个 float。Shared 输入由前序加载或协作搬运发布，发布和就绪条件须在消费时满足，见 [Shared 存储合同](storage-boundaries.md)。

尾部 M=20 时，仍由四个 PE 参加调用，使用动态有效行数的输出类型，四个输出的有效行数依次为 16、4、0、0。零行参与者继续履行协作协议。完整类型及 Local A/Shared B 的显式 groupM 重载见 [TMATMUL](isa/TMATMUL.md)。

在 LinxISA 汇编中，两种形式都从 BSTART.TMATMUL 开始。协作形式用 B.IOS 绑定 Shared 矩阵输入，所有操作数绑定使用 PE_MASK=1111，B.DIM 的 LB0 表示四个 PE 合计的 groupM。判断协作形式可直接看这个矩阵 bundle 中的 B.IOS。[LinxISA 指令定义](https://github.com/PTO-ISA/pto-spec/blob/a89a53d48f5708328be609fe2e6296ac8bdb4bc2/docs/block/execution/BSTART.TMATMUL.md#L83)

## 从已有 Tile 读一片，把多个结果组装为一个 Tile

SuperNPUBench 的 FP4 Attention kernel 在每轮 KV 循环中，把 softmax 产生的 BF16 数据分成四个 32×32 片段。每片分别求量化 scale 并转换成 FP4，后续矩阵乘使用组装完成的 FP4 Tile。这里沿不同输出位置放置四个量化片段，每个位置由对应的生产操作写入一次。采用 Reader/Writer 接口时，数据按下表流动。[原 kernel](https://github.com/LinxISA/SuperNPUBench/blob/e64df9aecd0db9784cbfb5f3ad62e35ee30c3ad3/benchmark/one-level-arch/kernels/basic_op/fa/fa_mxfp4_opt.hpp#L315-L405)

| 步骤 | 数据位置和读取时机 |
| --- | --- |
| Reader 选取输入片段 | 从已完成的 BF16 Tile 借用片段。每片占 2048 B，四个起点依次为 0、16、32、48 CELL。消费这份描述的操作读取片段数据。 |
| 量化并写入 Writer | 每片 FP4 结果占 512 B。最后的 TCVT 将结果直接写入目标的 0、4、8、12 CELL 处。四次生产操作依次使用 first、middle、middle、last 输出描述。 |
| 交出 FP4 结果 | LAST 完成组装后，finish 返回完整的 FP4 Tile `p`。 |
| 压紧 scale | 四组 scale code 分别转换成 U32 Tile，经三次 TPACK 得到 `packedScaleWords`，每个字内的字节顺序为 group0、group1、group2、group3。 |
| 取得 E8M0 scale Tile | 用 TSTORE_CUBE 将 `packedScaleWords` 的 128 B 存入 GM 临时区，再用 TLOAD_CUBE 从同一地址按 E8M0 加载为有效形状 32×4 的 `pScale`。这一步保留 scale 字节，并建立 TMATMUL_MX 所需的 E8M0 Tile 描述。 |
| 计算 P×V | TMATMUL_MX 读取 `p`、`pScale`，以及已加载的 V 数据 `v` 和对应 scale `vScale`，产生本轮矩阵乘结果。 |

分片偏移使用 128 B CELL，有效行列使用元素数。输入和输出 dtype 不同时，两侧迭代器可以遍历相同数量的片段，每次按各自的物理容量推进。完整的显式调用和迭代器写法见[该 kernel 的接口迁移示例](https://github.com/LinxISA/Linx-TileOP-API/issues/340)。[Reader](reader.md) · [Writer](writer.md) · [片段位置与范围](fragment-geometry.md)
