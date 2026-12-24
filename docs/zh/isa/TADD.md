---
---
# TADD

将两个 [Local Tile](../terms.md#常用术语) 的对应有效元素相加，写入目标 Tile。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TADD](../../figures/TADD.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = src0[r,c] + src1[r,c]
```

可选有效维度参数不改变元素类型或物理形状。不读取旧 `dst`，不广播，也不进行隐式类型提升。输出有效区域外的值不可依赖。函数返回 `void`，结果位于 `dst`。

整数加法按操作位宽取模；浮点加法与状态位遵守[逐元素执行合同](../numerics.md#逐元素执行合同)。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename A, typename B>
void TADD(D &&dst, A &&src0, B &&src1,
          unsigned UserValidCol = 0, unsigned UserValidRow = 0,
          unsigned UserPhysicalCol = 0);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `A` | `src0` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `B` | `src1` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

三个操作数为独立类型；计算视图的 dtype、物理形状、布局和容量匹配。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src0` | in | 第一数值输入 | 必填 |
| `src1` | in | 第二数值输入 | 必填 |
| `UserValidCol` | in | 本次计算列数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserValidRow` | in | 本次计算行数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserPhysicalCol` | in | 本次物理列数，元素单位；0 保留计算视图物理列 | 0 |

`UserValidCol`、`UserValidRow` 为本次计算的列数、行数（元素单位），`0` 取第一数值输入 `src0` 计算视图的有效维度。`UserPhysicalCol` 为本次物理列数（元素单位），`0` 保留计算视图的物理列描述。三个参数按轴独立选择。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

下面的[设备函数](../terms.md#常用术语)将 [GM](../terms.md#常用术语)（全局内存）中两个 32×32 的 FP32 矩阵逐元素相加，并把结果写回 GM。调用者提供两个已初始化的输入区域和一个独立的可写区域，每个区域容纳 1024 个 float。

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

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64（实现待验证） | 普通 RowMajor 或持久 Local CUBE_M16/M32，三个参数必须一致 |

**数值语义限制**　当前引用的 [TADD 指令规范](https://github.com/PTO-ISA/pto-spec/blob/a89a53d48f5708328be609fe2e6296ac8bdb4bc2/docs/tile/elementwise-tile-tile/arithmetic/TADD.md#L62) 允许 TF32、HF32、E4M3 和 E5M2，但该版本的 ASL 参考模型未定义这四种类型的逐元素加法结果。计算、舍入及溢出行为的规范依据仍待确认。详见[数值规则](../numerics.md#逐元素执行合同)。

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](../elementwise-rules.md#readerwriter-与别名)。
- 三个操作数为独立类型；计算视图的 dtype、物理形状、布局和容量匹配。
- 存储为 Local；不接受 Shared 作为普通逐元素输入。
- 有效区域装入物理载体；Local 活动[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `UserValidCol`、`UserValidRow` | 按每一轴独立选择有效维度：非零参数为本次覆写，零参数取第一数值输入计算视图的有效维度 |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `src0`、`src1` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| `UserPhysicalCol` | 非零值以元素为单位，须覆盖本次有效列且不超过类型 `Cols`，并满足布局及容量规则。它改变本次操作的[寻址几何](../types.md#物理列覆写)，不执行裁剪或布局转换 |
| 同名或重复的源 | 同一调用重复使用一个已定义源合法。普通目标与源同名时执行 read-old/write-new |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](../elementwise-rules.md#readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
