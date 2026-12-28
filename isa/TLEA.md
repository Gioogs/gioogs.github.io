---
---
# TLEA

将元素索引转换为 64 位字节位移，不访问 GM。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TLEA](../figures/TLEA.svg)

## 数学语义

所有参数必填。源为有符号时符号扩展，无符号时零扩展；结果为 `extend64(src[r,c]) * (element_bits / 8)` 的低 64 位，不饱和、不产生溢出 fault。element_bits 必须为 8、16、32、64，不接受 0 或 packed 4-bit。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename S>
void TLEA(D &&dst, S &&src, unsigned element_bits);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile，S64/U64 输出；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `S` | `src` 的类型，Local Tile，S32/S64/U32/U64 索引；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |
| `element_bits` | in | 目标元素位宽，bit 单位 | 必填 |

D/S 独立推导输出与输入视图类型；`dst` 为 out，`src` 为 in，`element_bits` 为普通参数，均无默认实参。

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using I = Tile<Location::Vec, int32_t, 8, 32, BankDistribution::Continuous>;
using O = Tile<Location::Vec, int64_t, 8, 32, BankDistribution::Continuous>;
void offsets(O &dst, I &index) { TLEA(dst, index, 16); }
```

index 为 -1、0、3 时结果分别为 -2、0、6 字节。

`I` 与 `O` 是元素为 int32_t / int64_t、形状 8×32 的 [Tile](../terms.md#常用术语)。

### 边界核对

S32 -1、element_bits64得到S64 -8；element_bits4非法。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| src dtype | dst dtype | 扩展方式 |
| --- | --- | --- |
| S32、S64 | S64 | 符号扩展到 64 位 |
| U32、U64 | U64 | 零扩展到 64 位 |

表中列出全部类型配对，结果保留缩放乘积的低 64 位。

- 源目标为 Local，相同 RowMajor 或 CUBE_M32 布局、相同有效形状；目标容量和物理几何按 64 位 dtype 独立推导。
- Shared、M16、N8 不允许。
- S64/U64 直接 alias 读取旧源。
- 输出 padding 按数值 padding 合同。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `element_bits` | 必须为 8、16、32、64，不接受 0 或 packed 4-bit |
| `src` 的 dtype | S32、S64、U32 或 U64，与 `dst` 的配对见类型表 |
| `src` | 输入必须已定义 |
| `src`、`dst` 的布局 | 源目标为 Local，相同 RowMajor 或 CUBE_M32 布局、相同有效形状；Shared、M16、N8 不允许 |
| `src`、`dst` 同名 | S64/U64 直接 alias 读取旧源 |
| `dst` | 目标容量和物理几何按 64 位 dtype 独立推导 |
| 结果 | 保留缩放乘积的低 64 位，不饱和、不产生溢出 fault |
| 输出 padding | 按数值 padding 合同 |

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
