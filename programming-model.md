---
---
# TileOP 编程模型

本页给出 TileOP 的基本使用模型。

## 单线程计算一块数据

下面的设备函数将 GM（全局内存）中两个 32×32 的 FP32 矩阵逐元素相加，并把结果写回 GM。调用者提供两个已初始化的输入区域和一个独立的可写区域，每个区域容纳 1024 个 float。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using AddTile = Tile<Location::Vec, float, 32, 32, BankDistribution::Contiguous, BLayout::RowMajor>;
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

`gx`、`gy` 和 `gz` 描述 GM 区域的位置、形状和布局。声明 `x`、`y` 和 `z` 则给出了本线程的 Local Tile 类型。第一次加载前，输入值在 GM 中。两次 TLOAD 分别产生可供 TADD 读取的 x 和 y，TADD 产生 z，最后的 TSTORE 读取 z 并更新 out。若 left 全为 1、right 全为 2，写回的 1024 个元素均为 3。[TLOAD](isa/TLOAD.md) · [TADD](isa/TADD.md) · [TSTORE](isa/TSTORE.md)

一个线程也可以分批执行这个函数。假设三个 GM 数组各有 4096 个元素，线程在循环中以变量 `i`（0 至 3）调用 `add32(out + 1024 * i, left + 1024 * i, right + 1024 * i)`，便会依次写入四段不重叠的 GM 输出。每轮使用独立的 x、y 和 z。GM 分块由调用者传入的指针决定。

## 把有效行分到多个 Bank

Local Tile 的物理行分属 4 个 Bank。`Tile` 模板的第 5 个参数 `BankDistribution` 描述 Bank 行分布：`Contiguous` 按物理行连续填充，`Split` 将有效行按 Bank 均分。分布参数没有默认值，声明 Tile 类型时必须显式指定。物理 128 行、65 行有效的加载按下表落入各 Bank。

| 分布 | 各 Bank 的有效行数 |
| --- | --- |
| Contiguous | 32 / 32 / 1 / 0 |
| Split | 17 / 16 / 16 / 16 |

```cpp
using V = Tile<Location::Vec, float, 128, 64,
               BankDistribution::Contiguous, BLayout::RowMajor, 65, 64>;
using S = Tile<Location::Vec, float, 128, 64,
               BankDistribution::Split, BLayout::RowMajor, 65, 64>;

V x;
S y, z, out;
TLOAD(x, gx);       // 32 / 32 / 1 / 0
TLOAD(y, gy);       // 17 / 16 / 16 / 16
TLOAD(z, gz);
TADD(out, y, z);    // 两个源同分布，按片计算
TSTORE(go, out);
```

`gx`、`gy`、`gz` 为同形状 GM 输入视图，`go` 为可写视图。Split 只改变有效行在各 Bank 的落点，不改变元素坐标与总量；`TADD` 等双源算子按片检查两个源，结果继承主源分布。分布参数位于 Rows/Cols 之后、布局参数之前，指定 Split 时后续默认参数无需逐项手填；不能将已装入 `x` 的数据原地改成 Split，需要改变实际放置时应重新加载或经合法搬运重排。[TLOAD](isa/TLOAD.md) · [TADD](isa/TADD.md) · [TSTORE](isa/TSTORE.md) · [Bank 行分布](types.md#local-tile-的-bank-行分布)

## 单线程依次提交一个 Shared Tile

下面是设备函数体内的一段 Local→Shared 搬运代码。线程持有一组已初始化的 Local 源 `local`（每个元素类型为 `Shape`），循环四次执行同一个 `TMOV` 提交位置，编号 `part`（0 至 3）既选择源，也给出目标 CELL 偏移。四次提交写入同一轮的同一个 Shared 目标。

```cpp
using Shape = Tile<Location::Vec, uint64_t, 4, 16, BankDistribution::Contiguous, BLayout::RowMajor, 4, 8>;
using Row = Tile<Location::Vec, uint64_t, 1, 16, BankDistribution::Contiguous, BLayout::RowMajor, 1, 8>;

TileWriter<SharedTile<Shape>> writer;
for (size_t part = 0; part < 4; ++part) {
  TMOV(writer.single<Row>(part), local[part]);
}
auto shared = writer.finish();
```

每次提交复制 `local[part]` 第一行的 128 B。一行占 16 个 uint64_t，即一个 128 B CELL，其中前 8 个元素有效。`part` 在这里用作目标 CELL 偏移，因此 `local[2]` 提供的 8 个值落在 Shared 结果第 2 行（从 0 计数）。

四次提交收齐并满足覆盖条件后，这一轮写入的 Shared 结果发布。`finish()` 返回句柄 `shared`，指向这次写入产生的 Shared Tile。此后可以通过 Shared→Local 的 TMOV 读取已发布的结果，得到 Local 副本。具体提交身份、发布时机和源目标形状按传输方向查询。[TMOV](isa/TMOV.md) · [Shared 存储合同](storage-boundaries.md)

## 用 CUBE 计算矩阵乘

CUBE 执行矩阵乘。对于逻辑形状为 M×K 的 A 和 K×N 的 B，输出 D 为 M×N，每个输出元素沿 K 维累加乘积。Local 输入分别用 Left 和 Right 角色指定存储布局。下面的函数接收已经加载的四个输入块，将 K=32 分成两次 K=16 的计算。每块 A 有 16 行 16 列，每块 B 有 16 行 8 列，两次调用都计算结果中的同一组 16×8 个位置。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Left  = CubeTileM16<float, 16, 16, BankDistribution::Contiguous>;
using Right = CubeTileN8<float, 16, 8, BankDistribution::Contiguous>;
using Acc   = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous>;

void multiply(Acc &result, Left &a0, Right &b0, Left &a1, Right &b1) {
    Acc partial;
    TMATMUL(partial, a0, b0, fixp::keep_acc().raw_acc());
    TMATMUL_ACC(result, partial, a1, b1, fixp::keep_acc().acc_hint());
}
```

第一笔计算得到 FP32 累加结果 `partial = a0 × b0`，`raw_acc()` 使它作为原始累加器输出。第二笔显式读取 partial，得到 `result = partial + a1 × b1`。`acc_hint()` 提示硬件可重用缓存中的累加值。若四块输入全为 1，每个输出位置先得到 16，最终得到 32。最后一笔可按目标类型选择 FIXP 转换或激活。含 GM 加载和写回的例子见 [TMATMUL_ACC](isa/TMATMUL_ACC.md)，后处理组合见 [矩阵 Options](options.md)。

### 一次矩阵乘的 Bank 行分布

读 `TMATMUL(d, a, b)` 时，先看 a、b 的声明。两个输入都是 Local 时，一次调用用自己的 A、B 计算自己的 D。B 使用 SharedTile 时（A 可为 Local 或 Shared），该重载以核级 groupM 组织输出：显式传入 groupM，或从 Shared A 推导，一次调用完成全部行。

取 M=64、N=8、K=32，计算 C=A×B。A 和 B 均为已发布的 Shared Tile，线程执行下面的设备函数读取同一组 Shared 输入。调用者提供有效形状 64×8 的 Local 输出 d，groupM 从 Shared A 推导为 64。

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
namespace shared_matmul {
using A = SharedTile<SharedMatrixLeft<__half, 64, 32, BankDistribution::Contiguous, 64, 32>>;
using B = SharedTile<SharedMatrixRight<__half, 8, 32, BankDistribution::Contiguous, 8, 32>>;
using D = CubeAccumulatorM16<float, 16, 8, BankDistribution::Contiguous, DYNAMIC, 8>;

void product(D &d, A &a, B &b) {
    TMATMUL(d, a, b, fixp::keep_acc());
}
}
```

A 的有效形状为 64×32。B 的数学形状为 K×N，在默认转置设置下，SharedMatrixRight 按 N×K 存储，因此其类型写为 8×32。此重载从 Shared A 推导核级 groupM=64。一次调用完成整个矩阵操作，D 为 Local M16 CUBE，有效行沿 M 维按 Bank 分布。

| Bank | 在 D 中的行号（从 0 计数） | 该行块的有效形状 |
| --- | --- | --- |
| Bank0 | 0～15 | 16×8 |
| Bank1 | 16～31 | 16×8 |
| Bank2 | 32～47 | 16×8 |
| Bank3 | 48～63 | 16×8 |

每个结果元素累加 32 项乘积。若 A/B 全为 1，D 的 512 个元素均为 32。后续可使用 TSTORE 把 D 写入 C 对应的 GM 区域；D 有效 64×8，按连续行存储共 512 个 float。Shared 输入由前序加载或单线程搬运发布，发布和就绪条件须在消费时满足，见 [Shared 存储合同](storage-boundaries.md)。

尾部 M=20 时，使用动态有效行数的输出类型，A 按 Contiguous 放置时 D 的 20 个有效行按 Bank 依次为 16、4、0、0。零行 Bank 没有可读的有效元素。完整类型及 Local A/Shared B 的显式 groupM 重载见 [TMATMUL](isa/TMATMUL.md)。

在 LinxISA 汇编中，两种形式都从 BSTART.TMATMUL 开始。Shared 形式用 B.IOS 绑定 Shared 矩阵输入：矩阵 B 可使用 Right 区（S24–S31）或 Normal 区（S1–S23），矩阵 A 使用 Normal 区，Local A 形式下 A 路以 S0 占位；TransB 仅对 Normal 区 B 有效，Right 区 B 按 [N,K] 存储且 K 连续、不可转置。B.IOT 绑定不再携带旧 PEMask 参数。B.DIM 的 LB0 表示核级的 groupM。判断 Shared 形式可直接看这个矩阵 bundle 中的 B.IOS。Shared 角色与转置规则见 [矩阵绑定约束](https://github.com/PTO-ISA/pto-spec/blob/v0.60.0.0/docs/reader/tile-paragraphs.md#L260-L266) 和 [矩阵 Shared 约束](https://github.com/PTO-ISA/pto-spec/blob/v0.60.0.0/docs/reader/tile-paragraphs.md#L286-L292)。

## 从已有 Tile 读一片，把多个结果组装为一个 Tile

一个 FP4 Attention kernel 在每轮 KV 循环中，把 softmax 产生的 BF16 数据分成四个 32×32 片段。每片分别求量化 scale 并转换成 FP4，后续矩阵乘使用组装完成的 FP4 Tile。这里沿不同输出位置放置四个量化片段，每个位置由对应的生产操作写入一次。采用 Reader/Writer 接口时，数据按下表流动。

| 步骤 | 数据位置和读取时机 |
| --- | --- |
| Reader 选取输入片段 | 从已完成的 BF16 Tile 借用片段。每片占 2048 B，四个起点依次为 0、16、32、48 CELL。消费这份描述的操作读取片段数据。 |
| 量化并写入 Writer | 每片 FP4 结果占 512 B。最后的 TCVT 将结果直接写入目标的 0、4、8、12 CELL 处。四次生产操作依次使用 first、middle、middle、last 输出描述。 |
| 交出 FP4 结果 | LAST 完成组装后，finish 返回完整的 FP4 Tile `p`。 |
| 压紧 scale | 四组 scale code 分别转换成 U32 Tile，经三次 TPACK 得到 `packedScaleWords`，每个字内的字节顺序为 group0、group1、group2、group3。 |
| 取得 UE8M0 scale Tile | 使用 [TSTORE](isa/TSTORE.md) 通过 U32 视图将 `packedScaleWords` 的 128 B 数据写入 GM 临时区。随后为同一 GM 区域建立 UE8M0 读取视图，使用 [TLOAD](isa/TLOAD.md) 将数据加载至有效形状为 32×4 的 `pScale`，供后续 `TMATMUL_MX` 使用。整个过程保留缩放因子的原始字节，不执行数值转换。 |
| 计算 P×V | TMATMUL_MX 读取 `p`、`pScale`，以及已加载的 V 数据 `v` 和对应 scale `vScale`，产生本轮矩阵乘结果。 |

分片偏移使用 128 B CELL，有效行列使用元素数。输入和输出 dtype 不同时，两侧仍可选择相同逻辑有效形状的片段，各自按对应 Part 的物理容量与布局读写。[Reader](reader.md) · [Writer](writer.md) · [片段位置与范围](fragment-geometry.md)
