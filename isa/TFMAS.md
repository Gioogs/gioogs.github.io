---
---
# TFMAS

带一个标量的融合乘加：恰好两个同形 Tile 源和一个标量，按数学表达式的顺序传参，逐元素计算 `dst[r,c] = a[r,c] × b[r,c] + c`。三个输入都是 Tile 时使用 [TFMA](TFMA.md)。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![TFMAS](../figures/TFMAS.svg)

## 数学语义

对 `0 ≤ r < R`、`0 ≤ c < C`：

```
TFMAS(dst, s, x, y):   dst[r,c] = s      * x[r,c] + y[r,c]
TFMAS(dst, x, s, y):   dst[r,c] = x[r,c] * s      + y[r,c]
TFMAS(dst, x, y, s):   dst[r,c] = x[r,c] * y[r,c] + s
```

标量的实参位置表达计算意图（第一个乘数、第二个乘数或加数），前两种顺序的逐元素结果相同。结果写入新目标，不读取旧 `dst`。

| 标量角色 | C++ 调用 | 逐元素计算 | 标量槽位 |
| --- | --- | --- | --- |
| 第一个乘数 | `TFMAS(dst, s, X, Y)` | `s × X + Y` | 0 |
| 第二个乘数 | `TFMAS(dst, X, s, Y)` | `X × s + Y` | 1 |
| 加数 | `TFMAS(dst, X, Y, s)` | `X × Y + s` | 2 |

绑定次序：标量经 `B.IOR`、Tile 经 `B.IOT`；标量居中（槽位 1）时保留前后两次 Tile 绑定。TFMAS 共用 [TFMA](TFMA.md) 的类型与形状检查；普通和视图重载共享检查，视图入口保留原偏移。

浮点结果执行融合乘加：乘积保持中间精度，最后按目标 numeric profile 舍入一次，不得拆成两条分别舍入的乘法和加法。整数结果按目标位宽取模。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
// TFMAS(dst, s, x, y)：标量为第一个乘数
template <typename D, typename E>
void TFMAS(D &&dst, E s, D &&x, D &&y);

// TFMAS(dst, x, s, y)：标量为第二个乘数
template <typename D, typename E>
void TFMAS(D &&dst, D &&x, E s, D &&y);

// TFMAS(dst, x, y, s)：标量为加数
template <typename D, typename E>
void TFMAS(D &&dst, D &&x, D &&y, E s);
```

三个重载按标量所在实参位置选择。

### 模板参数

| 模板参数 | 含义或约束 | 默认值 / 推导 |
| --- | --- | --- |
| `D` | `dst` 与两个 Tile 源共用的类型，Local Tile；[Writable](../operand-roles.md#三类参数) / [Readable](../operand-roles.md#三类参数) | 由实参推导 |
| `E` | 标量类型；与 `D` 的元素类型一致，独立推导后比较，避免无意窄化 | 由实参推导 |

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | 目标，Local Tile；有效形状与两个源相同 | 必填 |
| `x`、`y` | in | 两个同形 Local Tile 源 | 必填 |
| `s` | in | 标量；类型与 dst 的元素类型一致 | 必填 |

维度选择、计算区域校验及输出元数据遵守[公共有效维度规则](../types.md#有效维度与输出元数据)。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
using V = Tile<Location::Vec, float, 8, 8, BankDistribution::Continuous>;
void example(V &dst, V &x, V &y) {
  float s = 10.0f;
  TFMAS(dst, s, x, y);   // 10*2+3 = 23（槽位 0）
  TFMAS(dst, x, s, y);   // 2*10+3 = 23（槽位 1）
  TFMAS(dst, x, y, s);   // 2*3+10 = 16（槽位 2）
}
```

输入 Tile 已初始化，输出与输入使用不同对象。 x 全为 2、y 全为 3、s 为 10 时，前两种调用得到 23，第三种调用得到 16。

`V` 是元素为 float、形状 8×8 的 [Tile](../terms.md#常用术语)。

### 边界核对

FP32 融合判据：`(1+2⁻²³)×(1−2⁻²³)−1` 的融合结果为 −2⁻⁴⁶，若拆成乘、加两次分别舍入则得 0。整数元素必须有定义；浮点源元素和浮点标量必须具有合法编码。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

Tile 类型与布局的编写（`Tile` 模板参数与 `BLayout` 取值、常用 CUBE 别名、`SharedTile` 与 `global_tensor` 视图）见[公共类型与单位](../types.md)。

| 元素类型 | 布局 |
| --- | --- |
| S16、U16、S32、U32、S64、U64、FP16、BF16、FP32 | 普通 RowMajor 或持久 Local CUBE_M16/M32，各操作数一致 |

- [M16 使用非 b64 backing，M32 的 b64 每逻辑列占两个 CELL](../elementwise-rules.md#readerwriter-与别名)。
- S8、U8、FP64 拒绝。
- Local 单对象[分配容量](../types.md#local-与-shared-分配容量) 128 B～64 KiB。

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 操作数构成 | 恰好两个 Local Tile 源和一个标量；两个或三个标量在重载选择阶段拒绝 |
| 形状与类型 | 各源 Tile 和目标的有效形状、运算类型必须相同；目标须有足够容量；标量类型须与元素类型一致 |
| `src`（两个 Tile 源） | 两个源的全部有效元素须已定义 |
| 融合语义 | 浮点不得拆成两条分别舍入的乘法和加法 |
| 失败行为 | 上述检查失败时，在读取源快照前拒绝执行，目标和数值状态保持不变 |
| 调用后的 `dst` | 除操作页明确规定库侧元数据更新外，输出对象的库侧维度保持原值，getter 不自动读回硬件形状 |

输入合法性、definedness、维度、容量和分配检查在发布前完成。[静态非法调用应诊断，动态非法绑定按架构 fault 处理](../elementwise-rules.md#readerwriter-与别名)。

编译期已知的类型与常量条件可在实例化时检查；运行时维度、偏移、地址及资源状态由调用者满足相应调用合同，见[类型与调用检查](../types.md#类型与调用检查)。
