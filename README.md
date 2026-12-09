# PTO-C 操作页

> **规范状态**
>
> 本站的操作页取自 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)。该规范开头声明：“本规范定义待实现的 `TileReader` / `TileWriter` 接口及 `Readable` / `Writable` 操作数协议。面向现有 0.59 SDK 编写内核时，请查阅 0.59 实现手册。”本站各页的接口和示例都属于这套待实现的规范。该规范还声明：示例未经过真实库编译、ASL 执行或硬件验证。照本站示例编译失败时，先确认所用 SDK 是否已实现这套接口；使用现有 SDK 时查阅 [0.59 实现手册](https://linxisa.github.io/PTO-C/0.59/)。

本仓库收录 Linx TileOP 接口的操作参考页，面向编写 kernel 的工程师。每个操作一页，先给可以照着写的最小例子，再说明参数、类型、约束和特殊用法。

[![Docs](https://img.shields.io/badge/Docs-在线文档-blue.svg)](https://gioogs.github.io/)

## 项目定位

- 页面内容以 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)为唯一语义来源：签名、约束、数据类型和示例均取自该规范。本站自行推导的内容在各页以“说明”标出。
- 每个操作页按固定的顺序组织，结构说明见[文档导航](docs/zh/README.md)。
- Tile、GM、PE、`Readable` / `Writable` 等公共概念只在[文档导航](docs/zh/README.md#公共概念)中定义一次，操作页首次使用时链接过去。矩阵 Options 等公共规则的完整内容不在收录范围内，需要时查阅该规范。
- 目前收录 5 个操作页：`TADD`、`TLOAD`、`TSTORE`、`TMATMUL`、`TROWSUM`。该规范共 131 个操作页，其余操作页尚未收录。

## 文档导航

- [在线文档](https://gioogs.github.io/)：GitHub Pages 发布的文档站点
- [文档导航](docs/zh/README.md)：公共概念、操作页结构与目录说明
- [操作列表](docs/zh/isa/README.md)：按类别查看已收录的操作页

## 目录结构

```text
├── docs/                        # 文档源文件与示意图
│   ├── zh/
│   │   ├── README.md            # 文档导航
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
