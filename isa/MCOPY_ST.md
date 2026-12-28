---
---
# MCOPY_ST

在 GM 与当前 Core 的 Shared Memory 之间按字节搬运 `rowBytes × rows` 矩形区域的写回入口：Shared Memory 写回 GM。反方向读入见 [MCOPY_LD](MCOPY_LD.md)。声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`。

## 指令示意图

![MCOPY_ST](../figures/MCOPY_ST.svg)

## 数学语义

对 `0 ≤ r < rows`、`0 ≤ j < rowBytes`：

```
GM[global.base + r*global.pitchBytes + j] = SM[shared.offset + r*shared.pitchBytes + j]
```

按字节复制，不做类型转换与舍入。第 r 行从源起点加 r×源行距读取 `rowBytes` 个字节，写到目标起点加 r×目标行距；行距单位均为字节，两侧可以不同。

## C++ 接口

声明于 `<common/pto_tileop.hpp>`，命名空间 `pto`：

```cpp
struct SharedRows { uint64_t offset;   uint64_t pitchBytes; };  // SM 偏移与行距（字节）
struct GlobalRows { uint64_t base;     uint64_t pitchBytes; };  // GM 基址与行距（字节）
struct Copy2D     { unsigned rowBytes; unsigned rows; };        // 搬运区域

// MCOPY_ST(dst, src, region)：Shared Memory → GM
void MCOPY_ST(GlobalRows dst, SharedRows src, Copy2D region);
```

### 模板参数

本接口为普通函数，无模板参数；地址与区域由值类型结构体传入。

### 参数

| 参数 | 方向 | 含义及单位 | 默认值 |
| --- | --- | --- | --- |
| `dst` | out | GM 侧目标矩形的基址与行距，字节 | 必填 |
| `src` | in | Shared Memory 侧源矩形的偏移与行距，字节 | 必填 |
| `region` | in | `rowBytes × rows` 的搬运区域 | 必填 |

[MCOPY_LD](MCOPY_LD.md) 以 Shared Memory 为目标，[MCOPY_ST](MCOPY_ST.md) 以 GM 为目标；实参类型区分地址空间，对调时编译期拒绝；汇编绑定顺序不因 C++ 实参顺序而调换。

## 示例

```cpp
#include <common/pto_tileop.hpp>
using namespace pto;
void store_rect(void *gmOut, uint64_t smOffset) {
  SharedRows buf{smOffset, 80};
  GlobalRows out{reinterpret_cast<uint64_t>(gmOut), 64};
  Copy2D rect{32, 4};
  MCOPY_ST(out, buf, rect);  // 4 行 × 32 字节从 SM 写回 GM，行距 80 → 64
}
```

接 [MCOPY_LD](MCOPY_LD.md) 的结果：写回后输出 GM 各行起点为 0/64/128/192，有效 128 字节与 Shared 中的数据逐一相等，GM 每行其余 32 字节保持 0xA5 不变。

### 边界核对

按字节复制，无数值边界。绑定或范围非法、源字节不可用或访存失败时，当前步骤不写入目标，也不推进重启位置。 这些结果由固定规范推导；编译和硬件运行未执行。

## 类型、布局与容量

| 项目 | 说明 |
| --- | --- |
| 元素类型 | 按字节复制，无元素类型约束 |
| Tile 操作数 | 不绑定 Tile 操作数，不分配 Local Tile 容量 |
| 维度 | `B.DIM` 传入：`LB0 = RowBytes`、`LB1 = Rows`，均须非零 |

## 约束

| 约束的对象 | 条件 |
| --- | --- |
| 操作数绑定 | 绑定方向、两个维度、两个起点和两个行距均须显式给出：两条 `B.IOR`，第一条传 GM 基址、共享偏移、GM 行距，第二条传共享行距 |
| 范围 | LB0 与 LB1 均须非零；两侧完整访问范围合法，地址计算不得溢出 |
| 常量维度 | 实现若要求常量维度，需用编译期区域参数或常量检查，禁止静默截断 |
| 地址空间 | Shared Memory 按字节偏移寻址，不能传入 SharedTile 寄存器号；两个实参同属一个地址空间（如同为 GM 或同为 SM）时拒绝 |
| 失败行为 | 绑定或范围非法、源字节不可用或访存失败时，当前步骤不写入目标，也不推进重启位置 |

绑定、范围和地址空间检查在搬运启动前完成；运行时地址及资源状态由调用者满足相应[调用合同](../types.md#类型与调用检查)。
