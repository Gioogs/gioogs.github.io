# TGPR2T

将四个 GPR 中的谓词位按行打包为 U8 Tile。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TGPR2T)）。

## 指令示意图

![TGPR2T](../../figures/TGPR2T.svg)

## 数学语义

输出是普通 Numeric U8，固定使用 ByteOffset0 和 Zero padding。令 `g[0..3]` 依次表示 gpr0..gpr3，`bit(g,k)=(g>>k)&1`：

| 布局与有效形状 | 输出映射 |
| --- | --- |
| M32，32×4 | `dst[r,0] = sum(bit(g[p/2], r+32*(p%2)) << p, p=0..7)` |
| M16，16×8 | `dst[r,j] = sum(bit(g[p/4], r+16*(p%4)) << b, b=0..7)`，其中 `j=0,1`、`p=8*j+b` |

上述除法为整数除法。M32 的其余列 1..3、M16 的其余列 2..7 写零。M32 的每个 GPR 容纳两个 32-bit plane，M16 的每个 GPR 容纳四个 16-bit plane；各 plane 的第 r 位对应第 r 行。四个 GPR 在发布前取值，结果写入独立输出。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D>
void TGPR2T(D &&dst, uint64_t gpr0, uint64_t gpr1,
            uint64_t gpr2, uint64_t gpr3);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `gpr0` | in | 第 0 个 64-bit plane carrier | 必填 |
| `gpr1` | in | 第 1 个 64-bit plane carrier | 必填 |
| `gpr2` | in | 第 2 个 64-bit plane carrier | 必填 |
| `gpr3` | in | 第 3 个 64-bit plane carrier | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = VecTileM16<uint8_t, 16, 8>;
void example(V &dst) {
  TGPR2T(dst, uint64_t{1} << 16, 0, uint64_t{1}, 0);
}
```

该 M16 示例将 plane 1 的第 0 行和 plane 8 的第 0 行设为 1，因此 dst[0,0]=2、dst[0,1]=1，其余元素为 0。这里的下标表示结果的逻辑坐标。

`V` 是 [M16 CUBE Tile](../README.md#公共概念)别名。

### 边界核对

M16 gpr0=1<<16、gpr2=1，得到[0,0]=2、[0,1]=1，其余零；M32 gpr3 bit63对应[31,0]的bit7。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 输出元素类型 | 布局与有效形状 |
| --- | --- |
| U8 | [Local U8，完整有效形状为 M32 32×4 或 M16 16×8](https://linxisa.github.io/PTO-C/#LayoutRules--tgpr2t) |

- 输出是普通 Numeric U8，固定使用 ByteOffset0 和 Zero padding。
- 目标物理容量须容纳完整结果。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果；Writer Part 同样须提供该固定输出几何 |
| `gpr0`..`gpr3` | 四个 GPR 在发布前取值，结果写入独立输出 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Layout 公共规则](https://linxisa.github.io/PTO-C/#LayoutRules--tgpr2t)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
