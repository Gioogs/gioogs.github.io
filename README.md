# PTO-C 操作页

> **规范状态**
>
> 本站是 PTO-C TileOP 接口规范的独立维护版本，初始内容取自该规范的固定提交 `c55ccbca`，此后由本站独立演进；上游根页规范已由本站取代。该规范声明：本站的 `TileReader` / `TileWriter` 接口及 `Readable` / `Writable` 操作数协议为待实现设计，各页示例未经真实库编译、ASL 执行或硬件验证。照本站示例编译失败时，先确认所用 SDK 是否已实现这套接口；面向现有 0.59 SDK 编写内核时，请查阅 [0.59 实现手册](https://linxisa.github.io/PTO-C/0.59/)。

本仓库收录 Linx TileOP 接口规范的完整参考：131 个操作页、20 个公共参考页、编程模型、变体索引与辅助接口，面向编写 kernel 的工程师。站点目录树与上游站点一致：操作总览、编程模型、变体索引、辅助接口、公共参考与 13 个操作分类。每个操作一页，先说明数学语义和 C++ 接口，再给出示例，然后说明类型、约束和特殊用法；公共参考页定义编程模型、类型系统、操作数协议与各族公共规则。

[![Docs](https://img.shields.io/badge/Docs-在线文档-blue.svg)](https://gioogs.github.io/)

## 项目定位

- 站点完整收录该规范的操作参考与公共参考页，目录树与上游站点镜像：签名、约束、数据类型和示例逐页对应；站内链接自含，ASL 规范源码与 GitHub 依据链接按页面保留。
- 操作页类型表在元素类型后标注“实现待验证”：规范允许这种类型，但不标注实现版本，是否已有 SDK 实现并能运行尚待验证。
- Tile、GM、PE、`Readable` / `Writable` 等公共概念只在[文档导航](docs/zh/README.md#公共概念)中定义一次，操作页首次使用时链接过去。

## 文档导航

- [在线文档](https://gioogs.github.io/)：GitHub Pages 发布的文档站点
- [操作总览](docs/zh/README.md)：文档目录、公共参考与操作索引
- [编程模型](docs/zh/programming-model.md)：TileOP 的基本使用模型
- [变体索引](docs/zh/variants.md)：Writer 输出及需要显式选择的操作变体
- [辅助接口](docs/zh/helpers.md)：分片读取、分阶段写入、公共类型与选项
- [公共参考](docs/zh/README.md#公共参考)：[TileReader](docs/zh/reader.md)、[TileWriter](docs/zh/writer.md)、操作数协议、片段几何、存储边界、公共类型、数值、谓词、矩阵 Options 与 11 个族规则页
- [操作列表](docs/zh/isa/README.md)：按 13 个类别查看全部 131 个操作页

## 目录结构

```text
├── docs/                        # 文档源文件与示意图
│   ├── zh/
│   │   ├── README.md            # 操作总览：文档目录、公共参考与操作索引
│   │   ├── variants.md          # TileOP 变体索引
│   │   ├── helpers.md           # TileOP 辅助接口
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
├── _layouts/
│   └── default.html             # 全站布局：左侧目录树 + 右侧正文
├── _includes/
│   └── sidebar.html             # 左侧目录树（5 入口 + 公共参考 20 页 + 13 分类 131 算子）
└── README.md                    # 项目总览（本页）
```

## 文档站点

本仓库同时是 GitHub Pages 站点的源。`main` 分支上的 Markdown 由 GitHub Pages 自动构建并发布到 <https://gioogs.github.io/>，不需要本地构建。

两个约定保证页面正常渲染：

- 三个入口页（根 `README.md`、`docs/zh/README.md`、`docs/zh/isa/README.md`）通过 `_config.yml` 的 permalink 使用目录地址（`/`、`/docs/zh/`、`/docs/zh/isa/`）。
- 其余每个 Markdown 页面以空 front matter（一行 `---`、再一行 `---`）开头。没有 front matter 的文件会被 Jekyll 当作静态文件原样输出，不生成网页。

全站共用 `_layouts/default.html` 渲染：左侧目录树（上游站点的侧栏形态），右侧为页面正文；当前页在树中高亮，展开的分类跨页记忆。目录树本体在 `_includes/sidebar.html`，新增页面后把链接加进对应分组即可。
