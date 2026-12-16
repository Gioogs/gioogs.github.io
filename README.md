# PTO-C 操作页

> **规范状态**
>
> 本站是 PTO-C TileOP 接口规范的独立维护版本，初始内容取自该规范的固定提交 `c55ccbca`，此后由本站独立演进；上游根页规范已由本站取代。该规范声明：本站的 `TileReader` / `TileWriter` 接口及 `Readable` / `Writable` 操作数协议为待实现设计，各页示例未经真实库编译、ASL 执行或硬件验证。照本站示例编译失败时，先确认所用 SDK 是否已实现这套接口；面向现有 0.59 SDK 编写内核时，请查阅 [0.59 实现手册](https://linxisa.github.io/PTO-C/0.59/)。

本仓库收录 Linx TileOP 接口规范的完整参考：131 个操作页加 18 个公共参考页，面向编写 kernel 的工程师。每个操作一页，先说明数学语义和 C++ 接口，再给出示例，然后说明类型、约束和特殊用法；公共参考页定义编程模型、类型系统、操作数协议与各族公共规则。

[![Docs](https://img.shields.io/badge/Docs-在线文档-blue.svg)](https://gioogs.github.io/)

## 项目定位

- 站点完整收录该规范的操作参考与公共参考页：签名、约束、数据类型和示例逐页对应；站内链接自含，ASL 规范源码与 GitHub 依据链接按页面保留。
- 操作页类型表在元素类型后标注“实现待验证”：规范允许这种类型，但不标注实现版本，是否已有 SDK 实现并能运行尚待验证。
- Tile、GM、PE、`Readable` / `Writable` 等公共概念只在[文档导航](docs/zh/README.md#公共概念)中定义一次，操作页首次使用时链接过去。

## 文档导航

- [在线文档](https://gioogs.github.io/)：GitHub Pages 发布的文档站点
- [文档导航](docs/zh/README.md)：操作页用到的公共概念与公共参考入口
- [编程模型](docs/zh/programming-model.md)：TileOP 的基本使用模型
- [公共类型与单位](docs/zh/types.md)、[TileReader](docs/zh/reader.md) 与 [TileWriter](docs/zh/writer.md)：操作页共用的类型系统与 Reader/Writer 片段接口
- [操作数协议](docs/zh/operand-roles.md)、[片段几何](docs/zh/fragment-geometry.md)、[存储边界](docs/zh/storage-boundaries.md)、[数值参考](docs/zh/numerics.md)、[Predicate](docs/zh/predicate.md)、[矩阵 Options](docs/zh/options.md)：公共参考页
- [各族公共规则](docs/zh/elementwise-rules.md)：逐元素、标量、规约、广播、比较转换、序列与索引重排、CUBE 重排、传输、索引 GM、原子、矩阵共 11 个规则页
- [操作列表](docs/zh/isa/README.md)：按类别查看全部 131 个操作页

## 目录结构

```text
├── docs/                        # 文档源文件与示意图
│   ├── zh/
│   │   ├── README.md            # 文档导航
│   │   ├── programming-model.md # TileOP 编程模型
│   │   ├── operand-roles.md     # Tile / Readable / Writable 操作数协议
│   │   ├── types.md             # 公共类型与单位
│   │   ├── reader.md            # TileReader 片段接口
│   │   ├── writer.md            # TileWriter 片段接口
│   │   ├── fragment-geometry.md # Reader/Writer 的片段位置与范围
│   │   ├── storage-boundaries.md# Shared 与矩阵的存储合同
│   │   ├── numerics.md          # 数值、舍入与编码参考
│   │   ├── predicate.md         # Predicate 类型与分片
│   │   ├── options.md           # 矩阵 Options 参考
│   │   ├── *-rules.md           # 各族公共规则页（11 页）
│   │   └── isa/                 # 操作参考，每个操作一页
│   │       ├── README.md        # TileOP 算子接口参考
│   │       ├── TADD.md
│   │       └── ...
│   └── figures/                 # 操作页使用的示意图
├── _config.yml                  # GitHub Pages 站点配置
└── README.md                    # 项目总览（本页）
```

## 文档站点

本仓库同时是 GitHub Pages 站点的源。`main` 分支上的 Markdown 由 GitHub Pages 自动构建并发布到 <https://gioogs.github.io/>，不需要本地构建。
