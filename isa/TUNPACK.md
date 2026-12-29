---
---
# TUNPACK

从每个源 raw word 的 byte offset 处取 byte count 个字节，右对齐并零扩展到输出 word。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TUNPACK](../figures/TUNPACK.svg)

## 数学语义

从每个源 raw word 的 byte offset 处取 byte count 个字节，右对齐并零扩展到输出 word。

control[7:0] 为 byte offset（0..3），[15:8] 为 byte count（1..4），offset+count≤4。[63:32] 须为零，[31:16] 不参与字段选择。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename S>
void TUNPACK(D &&dst, S &&src, uint64_t control);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile；[Writable](../operand-roles.md#三类参数) | 由实参推导 |
| `S` | `src` 的类型，Local Tile；[Readable](../operand-roles.md#三类参数) | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `src` | in | 已定义的输入计算视图 | 必填 |
| `control` | in | 控制字；字段见本节 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = VecTileM16<uint32_t, 16, 32, BankDistribution::Contiguous>;
void example(V &dst, V &src) {
  TUNPACK(dst, src, uint64_t{0x0201});
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 src 的每个 word 为 0x44332211 时，输出 word 为 0x00003322。

`V` 是 [M16 CUBE Tile](../terms.md#常用术语)别名。

### 边界核对

0x0201将0x44332211变为0x3322；offset3/count2非法。 此为固定规范推导；编译及硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 源 backing | 目标 dtype | 布局 |
| --- | --- | --- |
| 非 packed 8/16/32 位；M32 另支持 64 位 | U8/U16/U32；M32 另支持 U64 | [源使用 Local Numeric CUBE_M16/M32](../layout-rules.md#tunpack)，目标与源布局和有效行数相同 |

- 每个源 raw word 生成一个 32 位完整结果 word，目标有效列数为 `raw_words * 4 / sizeof(element_type_t<D>)`。U64 将相邻低/高 word 合成一个元素，要求每行 raw-word 数为偶数。
- 物理有效区域外使用 Null padding，其值保持未定义；只将本次有效输出作为已定义输入使用。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `control` | offset 0..3、count 1..4 且 offset+count≤4；[63:32] 须为零 |
| 选中区间 | 必须落在该 word 的逻辑有效字节范围内，且包含元素已定义；尾 word 可不足四个有效字节，只要所选区间完整有效 |
| 发布 | 所有字段及源验证在发布前完成，非法时整次操作拒绝 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

本接口同时遵守[Layout 公共规则](../layout-rules.md#tunpack)。该页中的规则与本页声明共同构成调用合同。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
