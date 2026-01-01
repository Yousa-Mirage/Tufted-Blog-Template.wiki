# Tufted Blog Template Wiki

欢迎来到 Tufted-Blog-Template Wiki 页！

本页面为萌新可能遇到的一些问题提供了参考信息，如果阅读后仍然不能解决，你可以：
- 向 AI 详细描述你遇到的问题，包括你正在干什么、你在哪一步遇到困难等等
- 如果是和模板本身有关的问题，欢迎在 [Issue](https://github.com/Yousa-Mirage/Tufted-Blog-Template/issues) 中查找或提问
- 如果是和模板本身无关的问题，欢迎在 [Discussions](https://github.com/Yousa-Mirage/Tufted-Blog-Template/discussions) 中发言、提问、讨论

## 什么是 PATH 环境变量？如何设置？

在安装 Typst、Python 或其他工具时，你可能会遇到这样的提示：“将可执行文件所在的文件夹添加到 PATH 中 / Add to PATH”。如果跳过这一步，或是没有将程序的路径放入 PATH 环境变量中，当你尝试在终端中运行 `typst` 时便会产生这样的报错：  
```
The term 'typst' is not recognized as a name of a cmdlet, function, script file, or executable program.
command not found: typst
'typst' 不是内部或外部命令，也不是可运行的程序
```

### 📚 什么是 PATH？

简单来说，PATH 就像是操作系统的“通讯录”或“快速查找清单”。

当你打开终端输入一个命令（例如 `typst`）时，操作系统不知道这个程序藏在硬盘的哪个角落（是 C 盘的 Program Files，还是 D 盘的某个下载文件夹，亦或是位于 /home/user/.xxx 路径中？）。

如果不设置 PATH，你必须输入完整路径才能运行它，比如：`D:\Software\typst\typst.exe compile main.typ`。这太麻烦了！

如果你把 `D:\Software\typst\` 这个文件夹添加到了 PATH 中，当你输入 `typst` 时，操作系统就会自动去 PATH 里的每一个路径中查找，当它查找到你添加的 `D:\Software\typst\` 时就会发现 `typst.exe`，然后就能正确运行它。

### 🪟 Windows 用户设置指南

假设你下载了 Typst 的压缩包，并将其解压到了 `D:\typst\` 文件夹中（文件夹里应该有一个 `typst.exe` 文件）。

1. 打开系统搜索，输入“**环境变量**”，点击“**编辑系统环境变量**”
2. 在弹出的“系统属性”窗口中，点击右下角的 **【环境变量(N)...】** 按钮
3. 在新弹出的窗口中，你会看到上下两部分：上面是“**用户变量**”，下面是“系统变量”（影响所有用户）。为了避免奇怪问题，我们修改“系统变量”
4. 在“**系统变量**”列表中，找到变量名为 `Path` 的一行，双击这一行
5. 在弹出的列表中，点击右侧的 **【新建(N)】**
6. 输入你的 Typst 文件夹路径，例如：`D:\typst\`
7. **重要**：连续点击三次 **【确定】**，直到所有设置窗口关闭
8. 重启终端窗口，新添加的 PATH 变量生效。运行 `typst --version`，应该能够显示版本号，说明设置成功。

```bash
$ typst --version
typst 0.14.2 (b33de9de)
```

### 🍎 macOS / 🐧 Linux 用户设置指南

对于 macOS 和 Linux 用户，有两种主要方法。

#### 方法 1：使用包管理器安装（推荐，最简单）

macOS 有常用的包管理器 `brew`，直接在终端运行 `brew install typst`，Typst 会被自动添加到 PATH 中。如果你没有安装 `brew`，你可以从 [](https://brew.sh) 安装。

对于 Linux，你都用 Linux 了，该怎么安装还用我教吗- -。

#### 方法 2：将 Typst 解压到标准目录（推荐）

macOS 和 Linux 系统默认已经将 `/usr/local/bin` 这个目录加入到了 PATH 中。因此，如果你是从[官网](https://typst.app/open-source/#download)下载的可执行文件，你只需要把下载好的 `typst-xxx.tar.xz` 压缩包解压到这个目录里即可。你可能还需要在终端中运行 `chmod +x typst` 赋予可执行权限。

流程结束后，尝试在终端中运行 `typst --version`，如果出现版本号则说明设置成功。

#### 方法 3：手动添加 PATH

如果你不想移动文件，而是想把解压目录（假设为 `~/Downloads/typst-folder`）加入 PATH：

1. 确认你的 Shell 类型： 运行 `echo $SHELL`。
  *  如果是 `/bin/zsh` (macOS 默认)，你需要修改 `~/.zshrc` 文件。
  *  如果是 `/bin/bash` (Linux 常见)，你需要修改 `~/.bashrc` 文件。
2. 编辑配置文件，运行以下命令（以 zsh 为例）：
```bash
echo 'export PATH="$HOME/Downloads/typst-folder:$PATH"' >> ~/.zshrc
```
3. 使配置生效：
```bash
source ~/.zshrc
```