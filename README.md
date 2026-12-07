# PTO-C 操作页

本仓库收录 Linx TileOP 接口的操作参考页，面向编写 kernel 的工程师。每个操作一页，给出语义、C++ 接口、示例、约束以及对应的指令 bundle。

[![Docs](https://img.shields.io/badge/Docs-在线文档-blue.svg)](https://gioogs.github.io/)

## 项目定位

- 页面内容以 [PTO-C TileOP 接口规范](https://linxisa.github.io/PTO-C/)为唯一语义来源：签名、约束、数据类型、示例与 Bundle 绑定均取自该规范。
- 每个操作页按固定的七节组织，结构说明见[文档导航](docs/zh/README.md)。
- 操作页只讲操作本身。Reader / Writer 的完整合同、矩阵 Options 等公共规则页不在收录范围内，需要时查阅该规范。
- 目前收录 5 个操作页：`TADD`、`TLOAD`、`TSTORE`、`TMATMUL`、`TROWSUM`。该规范共 131 个操作页，其余操作页尚未收录。

## 文档导航

- [在线文档](https://gioogs.github.io/)：GitHub Pages 发布的文档站点
- [文档导航](docs/zh/README.md)：文档分类、操作页结构与目录说明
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
