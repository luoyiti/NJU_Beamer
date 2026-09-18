# NJU Beamer Theme

南京大学专属 Beamer 演示文稿主题。

本模版基于[清华大学 Beamer 模版](https://github.com/YangLaTeX/thubeamer)改造，适配南京大学配色与校徽风格。

## 编译效果预览

以下图片来自 `slide.tex` 的实际编译结果，可直接在 GitHub 上浏览，点击图片查看大图。

**[查看完整示例 PDF](docs/preview/slide.pdf)**（包含逐步展示效果，共 26 页，对应 22 张幻灯片）。

| 封面与校徽 | 目录与章节导航 |
| :---: | :---: |
| [![封面：南大紫标题与南京大学校徽](docs/preview/title.png)](docs/preview/title.png) | [![目录：章节列表与顶部导航](docs/preview/contents.png)](docs/preview/contents.png) |
| **表格排版** | **公式与示例块** |
| [![表格：Word 与 LaTeX 对比](docs/preview/table.png)](docs/preview/table.png) | [![公式：无编号公式、多行公式与脚注](docs/preview/equations.png)](docs/preview/equations.png) |
| **图形与分栏** | **代码与排版结果** |
| [![图形：PSTricks 绘图与 PDF 插图分栏](docs/preview/graphics.png)](docs/preview/graphics.png) | [![代码：LaTeX 源码与数学公式效果对照](docs/preview/code.png)](docs/preview/code.png) |

## 文件结构

```
NJU_Beamer/
├── slide.tex      # 主幻灯片文件
├── NJU.sty       # 南京大学主题样式
├── ref.bib       # 参考文献数据库
├── pic/          # 图片目录
│   ├── NJU_Logo.png
│   └── dtmf.pdf   # 示例中使用的矢量插图
├── docs/preview/ # 编译效果截图与完整示例 PDF
└── README.md
```

## 使用方法

### 编译

使用 XeLaTeX 编译：

```bash
xelatex slide.tex
```

或使用 latexmk：

```bash
latexmk -xelatex slide.tex
```

### 自定义内容

1. 编辑 `slide.tex` 中的元信息：
   - `\author` - 作者姓名
   - `\title` - 演示标题
   - `\subtitle` - 副标题
   - `\institute` - 机构名称
   - `\date` - 日期

2. 在 `slide.tex` 中添加或修改幻灯片内容

3. 将图片放入 `pic/` 目录后引用

## 主题特点

- **南京大学配色**：采用南大紫（#63065F）作为主色调
- **校徽支持**：适配南京大学校徽
- **页脚信息**：显示作者、机构、标题及页码
- **分节导航**：自动生成带阴影效果的目录页

## 依赖环境

- XeLaTeX
- ctex 宏包（中文支持）
- beamer 演示文稿框架
- 以下 LaTeX 宏包：amsmath, xcolor, booktabs, graphicx, pstricks, listings 等

## 致谢

本模版改造自[清华大学 Beamer 模版](https://github.com/YangLaTeX/thubeamer)。

更多 Beamer 模板参考：[LaTeX Studio](https://www.latexstudio.net/archives/4051.html)
