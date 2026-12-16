# TEXPANDS

将目标有效区域的每个元素设为 s，不读取旧 dst；这是标量填充。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TEXPANDS)）。

## 指令示意图

![TEXPANDS](../../figures/TEXPANDS.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = s
```

把目标有效区域每个元素设为 s，不读取旧 `dst`。有效形状来自目标类型或对象；padding 不属于初始化保证。TEXPANDS 复制标量的低元素位宽，不转换数值；M16/M32 的有效行数分别至多16/32。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D>
void TEXPANDS(D &&dst, element_type_t<D> s,
              unsigned UserValidCol = 0, unsigned UserValidRow = 0,
              unsigned UserPhysicalCol = 0);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |

D 推导目标计算视图；dst 为 out，s 为 in。没有数值输入；默认有效维度取目标计算视图。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `s` | in | 标量值，类型与声明中的计算元素类型匹配 | 必填 |
| `UserValidCol` | in | 本次计算列数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserValidRow` | in | 本次计算行数，元素单位；0 使用该操作默认维度来源 | 0 |
| `UserPhysicalCol` | in | 本次物理列数，元素单位；0 保留计算视图物理列 | 0 |

非零 UserValidCol/UserValidRow 分别指定本次列数、行数；`0` 取目标计算视图的有效维度。`UserPhysicalCol` 为本次物理列数（元素单位），`0` 保留计算视图的物理列描述。三个参数按轴独立选择。

操作的有效维度来自 dst。维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, uint32_t, 32, 32>;
void example(V &dst) {
  TEXPANDS(dst, uint32_t{7});
}
```

输出无需预先初始化。 有效输出全为 7。

`V` 是元素为 uint32_t、形状 32×32 的 [Tile](../README.md#公共概念)。

### 边界核对

M16 的有效行数上限为16；静态17行调用应诊断。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| FP64/32、TF32、HF32、FP16、BF16、E4M3、E5M2；S/U 8、16、32、64（实现待验证） | 一致的 RowMajor 或已支持的 Local CUBE_M16/M32 |

- [M16 排除 b64，M32 的 b64 使用双 CELL](https://linxisa.github.io/PTO-C/#ScalarRules--编码发布与边界)。
- 输出 dtype 等于操作 dtype；M16/M32 的有效行数分别至多16/32。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| `UserValidCol`、`UserValidRow` | 按每一轴独立选择有效维度：非零参数为本次覆写，零参数取目标计算视图的有效维度 |
| 本次计算区域 | 两轴均须为正，不超过目标计算视图的物理行列 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| `UserPhysicalCol` | 非零值以元素为单位，须覆盖本次有效列且不超过类型 `Cols`，并满足布局及容量规则。它改变本次操作的[寻址几何](../types.md#物理列覆写)，不执行裁剪或布局转换 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

完整 Tile 的合法性和分配检查在发布前完成，payload、definedness、描述符和适用数值状态一起发布；预检失败无本次输出效果，见[Scalar 编码、发布与边界](https://linxisa.github.io/PTO-C/#ScalarRules--编码发布与边界)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
