---
---
# TIMG2COL

从 GM feature-map 提取卷积窗口，输出 Local CUBE 或 Shared ND。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TIMG2COL](../figures/TIMG2COL.svg)

## 数学语义

LB0、LB1、LB2 分别绑定 ValidCol、核级 ValidRow、TotalCol，各一次。Local 的显式 groupRows 重载用 groupRows 作为核级 ValidRow；省略时 dst 的 ValidRow 直接作为核级 ValidRow；若 dst 类型描述单 Bank 的 16/32 行分片，应显式传 groupRows，避免把分片行数误当核级总行数。Shared 使用 Parent 的 ValidRow、ValidCol 和物理列数 TotalCol，一次调用发布整个 parent。

Shared 的 TotalCol 是持久化 ND 行距。Local 的 TotalCol 取 dst 的物理列数，表示等价 ND 中间矩阵的行距；最终 CUBE 几何按 ValidCol 推导。

### 窗口展开

令元素位宽为 B，`C0 = 256 / B`，`C1 = ceil(Cin / C0)`。支持 8/16/32 位数据时，C0 分别为 32/16/8 个元素。

```text
EffectiveKH = (KH - 1) * dilation_h + 1
EffectiveKW = (KW - 1) * dilation_w + 1
Hout = H + pad_top + pad_bottom < EffectiveKH
       ? 0 : floor((H + pad_top + pad_bottom - EffectiveKH) / stride_h) + 1
Wout = W + pad_left + pad_right < EffectiveKW
       ? 0 : floor((W + pad_left + pad_right - EffectiveKW) / stride_w) + 1
K = KH * KW * C1 * C0
```

输出行按窗口的 `(oh, ow)` 行优先顺序展开；列顺序为 `(kh, kw, c1, c0)`，即 `(((kh*KW + kw)*C1 + c1)*C0 + c0)`。row_start 以窗口为单位，col_start 以展开后的列元素为单位。

窗口访问落在输入 H/W 之外，或通道落在 Cin..C1*C0−1 时，产生定义明确的 raw zero，不访问 GM。有效矩形之外的物理存储尾部不写入、不保证有定义值。目标容量仍须满足布局及 Shared 发布覆盖要求。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
struct TIMG2COLParams { uint64_t param0, param1, param2; };

template <LayoutCvtEnum SourceOrder = NORM,
          FullLocalCube D, GlobalMemoryView G>
void TIMG2COL(D &dst, const G &src,
              uint64_t param0, uint64_t param1, uint64_t param2);

template <LayoutCvtEnum SourceOrder = NORM,
          FullLocalCube D, GlobalMemoryView G>
void TIMG2COL(D &dst, const G &src, uint64_t param0,
              uint64_t param1, uint64_t param2, size_t groupRows);

template <LayoutCvtEnum SourceOrder, typename Shape, GlobalMemoryView G>
void TIMG2COL(SharedTile<Shape> &dst, const G &src, TIMG2COLParams params);
```

| 重载 | 输出 | 参数形式 | 核级有效行数 |
| --- | --- | --- | --- |
| Local 隐式行数 | 完整 Local CUBE | 三个参数字 | dst 的 ValidRow |
| Local 显式行数 | 完整 Local CUBE | 三个参数字及 groupRows | groupRows |
| Shared | 完整 SharedTile | TIMG2COLParams | 目标的 ValidRow |

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `SourceOrder` | GM 图像顺序 NORM=NHWC、DN2ND=NCHW | Local 重载默认 `NORM`；Shared 重载显式指定 |
| `D` | Local 目标 Tile 类型 | 由实参推导 |
| `G` | GM 视图的元素类型、基址和访问属性；[GlobalMemoryView](../types.md#globalmemoryview) | 由实参推导 |
| `Shape` | 完整 Shared 形状类型 | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义源或可读 GM 视图，依重载 | 必填 |
| `param0` | in | TIMG2COL 输入与核形状参数字 | 必填 |
| `param1` | in | TIMG2COL padding、stride、dilation 参数字 | 必填 |
| `param2` | in | TIMG2COL 窗口/列起点参数字 | 必填 |
| `groupRows` | in | TIMG2COL 核级输出行数，元素单位 | 必填 |
| `params` | in | TIMG2COL 三个参数字的集合 | 必填 |

表中“必填”适用于声明中包含该参数的重载。

### 参数字

| 字 | 位段 | 字段与范围 |
| --- | --- | --- |
| param0 | 15:0 / 31:16 / 47:32 | input_h / input_w / cin，各 1..65535 |
| param0 | 55:48 / 63:56 | kernel_h / kernel_w，各 1..255 |
| param1 | 7:0 / 15:8 / 23:16 / 31:24 | pad_top / left / bottom / right，各 0..255 |
| param1 | 36:32 / 41:37 | dilation_h / w，各 1..31 |
| param1 | 47:42 / 53:48 | stride_h / w，各 1..63 |
| param1 | 54 / 58:55 / 62:59 / 63 | 保留位 / ParamVersion / ExtensionClass / 保留位，基础合同全部为 0 |
| param2 | 31:0 / 63:32 | row_start / col_start，各 0..2^32−1 |

D 在 Local 重载中必须是完整 Local CUBE；`Shape` 是完整 Shared RowMajor 的形状类型。块内绑定从 BSTART.TLS TIMG2COL 起：连续两条只提供源的 B.IOR，第一条绑定 GM 基址并补两个零，第二条依次绑定三个参数字；目标由一条 B.IOS（Shared）或 B.IOT（Local）绑定。宏汇编签名显式列出 Param0GPR 与 Param1GPR，执行时第二条 B.IOR 还读取提供 row_start、col_start 的第三源；C++ 接口的 `param2` 对应该源。

`SourceOrder` 指定 GM 存储顺序：NORM 表示 NHWC，DN2ND 表示 NCHW。库按源顺序和目标布局选择 ISA 布局码，映射见[类型、布局与容量](#类型布局与容量)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using D = VecTileM16<__half, 16, 16, BankDistribution::Contiguous>;
using G = global_tensor<const __half, RowMajor<20, 16>>;
void example(D &dst, const __half *image) {
  G src(image);
  constexpr uint64_t p0 = uint64_t{4} | (uint64_t{5} << 16)
    | (uint64_t{16} << 32) | (uint64_t{1} << 48) | (uint64_t{1} << 56);
  constexpr uint64_t p1 = (uint64_t{1} << 32) | (uint64_t{1} << 37)
    | (uint64_t{1} << 42) | (uint64_t{1} << 48);
  constexpr uint64_t p2 = 0;
  TIMG2COL(dst, src, p0, p1, p2, 20);
}
```

一次调用读取同一可读 image；image 为连续 FP16 NHWC 4×5×16，1×1 核、stride=dilation=1、无 padding，起点为零。显式 groupRows=20 时核级有效行数为 20，各 Bank 的实际输出行数依次为 16、4、0、0；Bank0/1 对应原图按 NHWC 展开的前 16 行和后 4 行。Bank2/3 无有效行可读。

`D` 是 16×16 的 [Local Tile](../terms.md#常用术语)，`G` 是 [GM](../terms.md#常用术语) 的 `global_tensor` 视图。

### 隐式行数与尾片消费

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using Local = VecTileM16<__half, 16, 16, BankDistribution::Contiguous>;
using Image = global_tensor<const __half, RowMajor<20, 16>>;
using Output = global_tensor<__half, RowMajor<20, 16>>;
constexpr TIMG2COLParams image_params() {
  return {uint64_t{4} | (uint64_t{5} << 16) | (uint64_t{16} << 32)
            | (uint64_t{1} << 48) | (uint64_t{1} << 56),
          (uint64_t{1} << 32) | (uint64_t{1} << 37)
            | (uint64_t{1} << 42) | (uint64_t{1} << 48), 0};
}
void implicit_rows(Local &dst, const __half *image) {
  Image src(image);
  auto p = image_params();
  TIMG2COL(dst, src, p.param0, p.param1, p.param2);
}
void tail_to_gm(Local &dst, const __half *image, __half *output) {
  Image src(image);
  auto p = image_params();
  TIMG2COL(dst, src, p.param0, p.param1, p.param2, size_t{20});
  TileReader<Local> reader(dst);
  Output parent(output);
  auto out = parent.subview(0, 0, 20, 16);
  TSTORE(out, reader.read<Local>(0, 20, 16));
}
```

两个函数按单线程设备代码使用。image为连续FP16 NHWC4×5×16，output提供320个可写元素。implicit_rows取静态dst的16作为核级行数，仅Bank0的16行有效；tail_to_gm显式20后，D的20个有效行按Bank分布为16/4/0/0，一次TSTORE写回20×16，等于输入按行展开；Bank2/3无有效行。所有源元素预先定义。

### Shared 单次发布

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using ParentShape = Tile<Location::Vec, __half, 32, 16, BankDistribution::Contiguous,
                         BLayout::RowMajor, 20, 16>;
using Shared = SharedTile<ParentShape>;
using ImageView = global_tensor<const __half, RowMajor<20, 16>>;
void publish_shared(Shared &dst, const __half *image, TIMG2COLParams params) {
  ImageView src(image);
  TIMG2COL<NORM>(dst, src, params);
}
```

params由前例image_params()构造。一次调用读取 GM 并发布完整 parent：Shared 有效 20×16 逐元素等于输入，其余物理尾部保持未定义；parent 物理容量 1024 B。函数按内联设备代码使用，dst 的消费遵守发布/就绪合同。输入同前例。params.param1置bit54时，参数预检拒绝；col_start=1不满足FP16的C0=16要求。示例均为规范推导，未编译或运行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

GM 与目标 dtype 匹配，支持 FP32、TF32、HF32、FP16、BF16、HiF8、E4M3、E5M2、UE8M0、S/U8/16/32。源顺序与目标布局按下表映射到 ISA 布局码。

| SourceOrder | Shared RowMajor | Local CUBE_M16 | Local CUBE_M32 |
| --- | --- | --- | --- |
| NORM | NORM / ND2ND | ND2M16 | ND2M32 |
| DN2ND | DN2ND | ND2M16 | ND2M32 |

GM 从 src.base 开始保存一个连续的 H×W×Cin feature-map；NCHW 元素地址索引为 `(c*H+h)*W+w`，NHWC 为 `(h*W+w)*Cin+c`。GM 寻址使用上述连续布局公式。

| 目标 | 核级 ValidRow | 每 Bank 行块大小 M |
| --- | --- | --- |
| Local M16 | 1..64 | 16 |
| Local M32 | 1..128 | 32 |
| Shared ND | 1..128 | ValidRow≤64 时为 16，否则为 32 |

- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB；Shared 单对象 128 B～256 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| ValidCol、TotalCol | 均须为 1..65535，且 ValidCol≤TotalCol |
| ValidCol、TotalCol、col_start | 都必须是 C0 的整数倍 |
| row_start、col_start | `row_start + ValidRow <= Hout*Wout` 且 `col_start + ValidCol <= K`，使用足够宽的整数检查，不能回绕 |
| 有效窗口空间 | 为空时不能提交非空输出 |
| GM 与目标 dtype | 匹配 |
| `src` | 输入必须已定义 |
| 目标容量 | 须满足布局及 Shared 发布覆盖要求 |

Bank i 的有效行数为 `clamp(ValidRow - i*M, 0, M)`，源窗口起点为 `row_start + min(i*M, ValidRow)`。Local dst 必须能容纳核级有效结果，各 Bank 行块的有效行数为此分配值。零行 Bank 没有可读的有效元素。

例如 FP16、M16、ValidCol=TotalCol=16、groupRows=20 时，Bank0/1/2/3 的实际有效行数分别为 16/4/0/0。C++ 目标对象的库侧有效维度为核级 ValidRow，各 Bank 行块的实际行数由上式分配。后续消费者按核级有效维度绑定读取范围，例如通过 Reader 显式描述有效区域，或使用消费操作的显式有效维度参数。零行 Bank 的行号没有可读的有效元素，不得以构造 Reader 等方式读取不存在的输出。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
