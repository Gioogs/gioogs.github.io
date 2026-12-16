# TSELS

计算 `dst[r,c] = predicate[r,c] ? src_true[r,c] : false_scalar`，不读取旧 dst。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`（[接口规范](https://linxisa.github.io/PTO-C/#TSELS)）。

## 指令示意图

![TSELS](../../figures/TSELS.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
dst[r,c] = predicate[r,c] ? src_true[r,c] : false_scalar
```

predicate 为 true 时复制 src_true 的原始载体位；为 false 时复制 false_scalar 规范化后的低位载体编码。选择保留选中编码，包括 NaN payload；数值状态保持不变。谓词、数值源与标量在目标发布前快照，payload、padding definedness 和描述符共同发布。默认 PadValue=Null。

[TSEL](TSEL.md) 的 false 输入为 Tile/Readable，TSELS 的 false 输入为显式标量。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
template <typename D, typename P, typename S>
void TSELS(D &&dst, P &&predicate, element_type_t<S> false_scalar,
           S &&src_true);
```

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 的类型，Local Tile | 由实参推导 |
| `P` | `predicate` 的类型，PredicateTile | 由实参推导 |
| `S` | `src_true` 的类型，Local Tile | 由实参推导 |

D/P/S 独立推导；谓词逻辑有效形状和布局与 payload 匹配；比较 basis 不限制 payload 位宽，数值源目标 dtype 相同。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，结果存储与布局按本页合同 | 必填 |
| `predicate` | in | Predicate 输入 | 必填 |
| `false_scalar` | in | 谓词为 false 时使用的标量 | 必填 |
| `src_true` | in | 谓词为 true 时的数值输入 | 必填 |

标量和控制枚举不接受片段。操作的有效维度来自 src。维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = VecTileM32<float, 32, 8>;
using P = PredicateTile<V>;
void example(V &dst, V &src, P &predicate) {
  TSELS(dst, predicate, 0.0f, src);
}
```

src 和 predicate 均已定义，predicate 的 basis 与 V 匹配，dst 独立。 谓词为 true 的位置取 src，其余位置为 0。

`V` 是 M32 CUBE 布局的 [Tile](../README.md#公共概念)别名，`P` 是以 `V` 为 basis 的[谓词类型](https://linxisa.github.io/PTO-C/#Predicate--predicate-类型与分片)。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| FP64、FP32、TF32、HF32、FP16、BF16、E4M3、E5M2、S/U 8、16、32、64（实现待验证） | Local RowMajor、CUBE_M16/M32；b64 CUBE 使用 M32 |

- 源计算 dtype 与目标相同，等宽 backing 解释通过 [reinterpret_tile](../types.md#reinterpret_tile) 显式表达。
- 数值输入与谓词输入分别使用 Readable 和 PredicateReadable；数值输出为 Writable。具体 basis、容量及分片约束见[Predicate](https://linxisa.github.io/PTO-C/#Predicate--predicate-类型与分片)。
- [M16 排除 b64，M32 的 b64 使用双 CELL](https://linxisa.github.io/PTO-C/#ScalarRules--编码发布与边界)。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 本次计算区域 | 两轴均须为正，不超过各计算视图的物理行列 |
| `predicate` | 输入 predicate 须具有合法谓词描述符及已定义的规范值；比较及支持谓词输出的逻辑操作均可生产它。普通同 dtype 数值载体不自动获得谓词角色 |
| `src_true` | 输入必须已定义。有效区域须覆盖本次计算区域 |
| `dst` | 输出有效区域为本次结果形状，物理容量须容纳结果 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

完整 Tile 的合法性和分配检查在发布前完成，payload、definedness、描述符和适用数值状态一起发布；预检失败无本次输出效果，见[Scalar 编码、发布与边界](https://linxisa.github.io/PTO-C/#ScalarRules--编码发布与边界)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
