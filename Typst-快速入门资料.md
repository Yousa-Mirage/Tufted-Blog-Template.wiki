## 什么是 Typst？

[Typst](https://typst.app/) 是一个新兴的、现代化的标记语言排版系统，由 Rust 编写。它旨在成为 LaTeX 的现代化替代品，同时比 LaTeX 更简单易学、编译更快、使用更友好。

- **🚀 编译速度极快**：相比 LaTeX 需要数秒甚至数分钟的编译时间，Typst 通常在毫秒级完成编译，支持实时预览
- **📝 语法简洁直观**：语法设计受 Markdown 启发，比 LaTeX 更容易上手，学习曲线平缓
- **🎨 精美的排版效果**：内置优秀的排版算法，输出高质量的 PDF、SVG 等格式
- **🔧 强大的脚本能力**：内置编程语言支持，可以实现条件判断、循环、函数等功能，进而实现极为丰富的排版效果
- **📦 现代化的包管理**：通过 [Typst Universe](https://typst.app/universe/) 可以方便地使用和分享第三方包和模板
- **🌐 HTML 导出支持**：实验性支持导出为 HTML，为构建网站提供了可能（本项目正是基于此功能）

<img width="853" height="459" alt="图片" src="https://github.com/user-attachments/assets/14e868c3-26e0-45c6-a17f-a933abe5208d" />

使用 VS Code 编写 Typst 文档并实时预览

<img width="853" height="459" alt="图片" src="https://github.com/user-attachments/assets/98dd5aac-4214-45a2-a816-5fcdcc4fcfee" />

使用 Zed 编写 Typst 文档并在浏览器中实时预览

## 为什么本项目使用 Typst？

本项目使用 Typst 作为内容编写语言，有以下几个原因：

1. **简单易学**：相比直接编写 HTML/CSS，Typst 的标记语法更简洁，学习成本更低
2. **专注内容**：使用标记语言编写内容，可以让你**专注于内容本身**，而不是纠结排版细节
3. **多种输出**：Typst 可以将源文件编译为网页（HTML）、文档（PDF）或图片（SVG、PNG）等多种格式，适配不同场景
    * 例如：在使用 Typst 编写网页版简历的同时，还可以编写 PDF 简历并添加到网站中，格式固定、易于维护、下载方便
4. **功能强大**：支持数学公式、代码高亮、图表、参考文献等常用功能
5. **排版优雅**：基于 Tufte CSS 样式，配合 Typst 的排版能力，可以创建优雅、专业的网页
6. **快速迭代**：极快的编译速度让你可以实时看到修改效果，防止打断心流状态，提高写作体验

## Typst 学习资源

对于本模板用户来说，你不需要了解什么高级用法，只要学习到能看懂 `content/` 中的示例文档，你就可以开始编写你自己的网站了。

如果你之前从未接触过 Typst 和标记语言，推荐按以下顺序学习：

### 📚 入门必读

1. **[Typst 中文教程（小蓝书）](https://typst-doc-cn.github.io/tutorial/)**
   - **强烈建议**至少学习 `导引`、`1. 标记模式`、`2. 脚本模式` 三节
   - 这会让你了解 Typst 的基本思想和编写模式，理解本项目的内容
   - 建议使用 **VS Code + Tinymist 插件**编写 Typst，体验良好，也方便管理项目、运行命令。

2. **[面向 Word 用户的快速入门向导](https://typst-doc-cn.github.io/guide/word.html)**
   - 建议阅读学习，能够了解和 Word 等排版软件的差异
   - 进一步了解 Typst 的标记语言特性和用法

3. **Typst 功能速览与样例**
   - 项目模板的 `content/` 中自带的一篇文档，完成编译、预览后就能看到网页效果
   - 详细展示了各种 Typst 元素在当前网页模板下的渲染效果，顺带展示在 Typst 中的写法
   - 你编写网站时 95% 的用例都不会超过这篇文档及其他样例文档的范畴

学习完**前两个入门资料后**，你应该就了解了：
- 什么是 Typst 以及如何使用它
- 标记模式和脚本模式的区别
- 如何编写标题、段落、列表、链接等基本元素
- 如何使用函数和变量

这些知识足以让你看懂本项目 `content/` 目录中的所有 `.typ` 源文件，此时，你就可以开始尝试编写你自己的 Typst 文档和网页了，在编写中不断熟练和探索高级用法。

### 📖 参考文档

- **[Typst 常见问题](https://typst-doc-cn.github.io/guide/FAQ.html)** - 遇到问题（特别是中文排版问题）时查阅
- **[Typst 中文文档](https://typst-doc-cn.github.io/docs/)** - 中文参考文档
- **[Typst 官方文档](https://typst.app/docs/)** - 官方英文文档（最新、最全）
- **[Typst Universe](https://typst.app/universe/)** - 第三方包和模板市场
- **推荐 AI：**Gemini 3.0 Pro，Claude Sonnet/Opus 4.5，[Typst DeepWiki](https://deepwiki.com/typst/typst)
  - DeepWiki 中的 AI 读取了 Typst 源代码，通常结果准确

## 在本项目中使用 Typst

### 查看示例

本项目在 `content/Docs/typst-example/index.typ` 中提供了一份详细的示例文档 **“Typst 功能速览与样例”**，展示了：

- 文本修饰（粗体、斜体、下划线等）
- 多级标题
- 链接和交叉引用
- 列表结构
- 边栏注释和脚注（Tufte 样式最大特点！）
- 图片和表格
- 代码块
- 数学公式
- 引用块和特殊段落样式
- 嵌入 Markdown
- 更多功能...

你可以对照网页和 `.typ` 源文件学习这些 Typst 要素的使用和在本模板中的效果。

### 实践方式

1. **先运行项目**：按照 `README.md` 中的说明构建并预览网站
2. **对照学习**：在浏览器中查看渲染效果，同时打开对应的 `.typ` 源文件查看代码
3. **动手修改**：尝试修改示例文档，重新构建并查看效果
4. **创建内容**：在 `content/` 目录下创建你自己的 `.typ` 文件

### 快速参考

```typ
= 一级标题
== 二级标题

*粗体* _斜体_ `行内代码`

- 无序列表
+ 有序列表

#link("https://example.com")[链接文字]

#image("path/to/image.png")

#footnote[这是脚注]

$ E = m c^2 $ // 行内公式
$ sum_(i=1)^n i = (n(n+1))/2 $ // 块级公式
```

## 其他资源

- **[Typst Web App](https://typst.app/)**：在线编辑器，无需安装即可尝试 Typst
- **[Typst 中文社区](https://github.com/typst-doc-cn/)**：中文文档维护组织
- **[Awesome Typst](https://github.com/qjcg/awesome-typst)**：精选的 Typst 资源列表

欢迎在项目的 [Issues](https://github.com/Yousa-Mirage/Tufted-Blog-Template/issues) 或 [Discussions](https://github.com/Yousa-Mirage/Tufted-Blog-Template/discussions) 中提问和讨论。
