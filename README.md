# PTO-C 操作页

> **规范状态**
>
> 本站的操作页取自 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)。该规范开头声明：“本规范定义待实现的 `TileReader` / `TileWriter` 接口及 `Readable` / `Writable` 操作数协议。面向现有 0.59 SDK 编写内核时，请查阅 0.59 实现手册。”本站各页的接口和示例都属于这套待实现的规范。该规范还声明：示例未经过真实库编译、ASL 执行或硬件验证。照本站示例编译失败时，先确认所用 SDK 是否已实现这套接口；使用现有 SDK 时查阅 [0.59 实现手册](https://linxisa.github.io/PTO-C/0.59/)。

本仓库收录 Linx TileOP 接口的操作参考页，面向编写 kernel 的工程师。每个操作一页，先说明数学语义和 C++ 接口，再给出示例，然后说明类型、约束和特殊用法。

[![Docs](https://img.shields.io/badge/Docs-在线文档-blue.svg)](https://gioogs.github.io/)

## 项目定位

- 页面内容以 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)为唯一语义来源：签名、约束、数据类型和示例均取自该规范。
- 操作页类型表在元素类型后标注“实现待验证”：接口规范允许这种类型，但该规范不标注实现版本，是否已有 SDK 实现并能运行尚待验证。
- Tile、GM、PE、`Readable` / `Writable` 等公共概念只在[文档导航](docs/zh/README.md#公共概念)中定义一次，操作页首次使用时链接过去。
- 目前收录全部 131 个操作页。

## 文档导航

- [在线文档](https://gioogs.github.io/)：GitHub Pages 发布的文档站点
- [文档导航](docs/zh/README.md)：操作页用到的公共概念
- [公共类型与单位](docs/zh/types.md)、[TileReader](docs/zh/reader.md) 与 [TileWriter](docs/zh/writer.md)：操作页共用的类型系统与 Reader/Writer 片段接口
- [操作列表](docs/zh/isa/README.md)：按类别查看已收录的操作页

## 目录结构

```text
├── docs/                        # 文档源文件与示意图
│   ├── zh/
│   │   ├── README.md            # 文档导航
│   │   ├── types.md             # 公共类型与单位
│   │   ├── reader.md            # TileReader 片段接口
│   │   ├── writer.md            # TileWriter 片段接口
│   │   └── isa/                 # 操作参考，每个操作一页
│   │       ├── README.md        # 操作列表
│   │       ├── TADD.md
│   │       └── ...
│   └── figures/                 # 操作页使用的示意图
├── _config.yml                  # GitHub Pages 站点配置
└── README.md                    # 项目总览（本页）
```

## 文档站点

本仓库同时是 GitHub Pages 站点的源。`main` 分支上的 Markdown 由 GitHub Pages 自动构建并发布到 <https://gioogs.github.io/>，不需要本地构建。
