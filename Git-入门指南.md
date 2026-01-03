# 什么是 Git？Git 怎么用？

如果你想搭建个人博客或参与开源项目，Git 是你必须掌握的工具。不过放心，对于普通用户来说，你只需要学会最基础的 **“提交 Commit”（即保存存档）** 和 **“推送 Push”（即上传到 GitHub）** 操作即可。

除阅读本页面外，本人推荐学习 **[给傻子的Git教程](https://www.bilibili.com/video/BV1Hkr7YYEh8)**，该视频在 VS Code 中讲解 Git，没有太多可怕的命令行操作，并且一并讲解了与 GitHub 的协作。

## 1. 为什么必须用 Git？

想象一下你在写论文时的场景：

* `论文_初稿.doc`
* `论文_修改版.doc`
* `论文_打死不改版.doc`
* `论文_最终版_真的不改了.doc`

这种管理方式不仅文件混乱，而且一旦覆盖就无法找回旧内容。

**Git 的核心作用：**
1.  记录每一次修改，随时“穿越”回以前的任何一个版本。
2.  配合 GitHub，将你的代码和修改记录托管在云端，方便在不同电脑上工作。

## 2. 环境配置

### 2.1 安装 Git

* 🪟 Windows 用户
  1.  前往官网下载：[git-scm.com](https://git-scm.com)
  2.  安装提示：安装过程中选项非常多，一路狂点 "Next" (下一步) 即可，默认设置是最安全的。
  3.  安装完成后，打开终端运行 `git --version`，出现版本号说明安装成功。
* 🍎 macOS 用户
  1.  打开终端 (Terminal)，输入 `git`。
  2.  如果已安装，会显示帮助信息。
  3.  如果未安装，系统会自动弹窗提示安装“命令行开发者工具”，点击确认安装即可。

### 2.2 配置 Git 身份信息

Git 需要知道是谁在修改代码。这是**必须做**的步骤，而且只需要做一次。

打开终端，依次运行以下两行命令：

```bash
# 1. 设置你的名字 (建议用你的 GitHub 用户名)
git config --global user.name "<Your Name>"

# 2. 设置你的邮箱 (必须填你注册 GitHub 时的邮箱)
git config --global user.email "<your.email@example.com>"
```

## 3. 日常操作流程

在使用本模板写博客时，你的工作流程由 **“初始化”** 和 **“日常循环”** 两部分组成。

### 🟢 阶段一：初始化 (只需一次)

首先进入你想要下载到的路径中，打开终端，把你的 GitHub 上的项目下载到你的电脑里。

```bash
git clone https://github.com/你的用户名/你的用户名.github.io.git
```

*运行后，你的目标路径中会多出一个文件夹，这就是你的“本地仓库”。*同时，由于你是从 GitHub clone 的仓库内容，还会默认将你的 GitHub 仓库添加为远程仓库。也就是说，你的本地文件夹和 GitHub 的仓库默认链接在一起了，你可以用 `git push` 命令将你本地仓库保存到修改记录上传到 GitHub。

### 🟡 阶段二：日常循环

**！！！注意：实际工作中推荐使用下面提到的 VS Code 中的 Git 功能，可视化界面，更加友好、方便、清晰。**

每当你写完文章或修改了代码，想要发布时，请在终端中依次执行：

**第 1 步：添加到暂存区 (Add)**
告诉 Git：我修改了这些文件，请准备打包。
```bash
git add .
```
> **注意**：`add` 后面有一个空格和一个点 `.`，代表“当前目录下的所有文件”。

**第 2 步：提交存档 (Commit)**
告诉 Git：把暂存区的文件正式存档，并写上备注。
```bash
git commit -m "这里写你的备注，比如：新增了一篇博客"
```

**第 3 步：推送到云端 (Push)**
告诉 Git：把本地的存档上传到 GitHub 服务器。
```bash
git push
```

如果你是第一次使用 Git，可能会需要你提供用户名和密码，如图所示：
<img width="500" height="70" alt="image" src="https://github.com/user-attachments/assets/003f8473-f3a4-4ee6-87ae-b66b982dd4ba" />

此时，输入你的 GitHub 用户名和密码，即可上传成功。

**注意：此处要填写的密码不是你的 GitHub 登录密码，而是需要你去申请一个 Token，操作流程如下。** 因此更推荐使用下面在 VS Code 中使用。

<details>
<summary>申请 Token 流程</summary>

1. 点击 GitHub 右上角的头像，点击 `Settings`
2. 左侧的导航栏最下方，点击 `Developer settings`
3. 点击左侧的 `Personal access tokens`，然后点击 `Tokens (classic)`
4. 点击 `Generate new token (classic)`
5. 在 `Note` 中填写该 Token 的用处，例如“git 同步”
6. `Expiration` 中选择 `No expiration`，防止 Token 过期，避免麻烦
7. 下方的 `Select scopes`中，选择 `repo` 即可，然后点击 `Generate Token`
8. **立刻复制生成的 Token，离开页面后无法再找到该 Token。**
9. 粘贴到 `Password for ... :` 之后（不会显示内容），确认，就可以正常推送
10. 你可能需要配置一个 Git Credential Manager 才能将用户名和 Token 密码保存在本地，具体操作可自行搜索或询问 AI。

</details>

你可以这样理解 Git 的工作流：

| 区域 | 状态 | 说明 | 对应命令 |
| :--- | :--- | :--- | :--- |
| **工作区** | 已修改 (Modified) | 你正在编辑的文件（你看到的文件夹）。 | (你直接编辑文件) |
| **暂存区** | 已暂存 (Staged) | 你挑选好、准备提交的文件清单。 | `git add .` |
| **本地仓库** | 已提交 (Committed)| 已经生成版本号的永久记录（在你电脑上）。 | `git commit` |
| **远程仓库** | 已推送 (Pushed) | GitHub 服务器上的记录（别人能看到的）。 | `git push` |

### **（推荐）** 在 VS Code 中使用 Git

如果你使用 VS Code 或类似的编辑器，你可以在左侧的“源代码管理”中找到 Git 面板，你可以看到当前修改的文件、曾经的提交记录等，也可以在这里可视化地完成暂存并提交、推送等操作。**首先，你需要在 VS Code 中登录你的 GitHub 账号。**

<img width="446" height="264" alt="图片" src="https://github.com/user-attachments/assets/0828e4ed-b7dc-4301-aeaa-d85d44c39f0b" />

如上图所示，我目前修改了 `content/Docs/index.typ` 文件，Git 捕捉到了这些修改。此时，我可以在上方消息框中填入提交备注，然后点击“提交”。这样便创建了一次新的 Git 提交，我当前项目的状态就被完整地记录到这次提交中，仿佛游戏在此时新建了一个存档点。

<img width="450" height="241" alt="图片" src="https://github.com/user-attachments/assets/55196d1d-b9e5-4c2d-812c-5255cbfa5370" />

由于在运行 `git clone` 命令时自动连接到了 GitHub 远程仓库，在我本地提交之后，本地的提交记录就比远程仓库超前一个提交。此时可以点击“同步更改”，将这次提交记录推送到 GitHub，从而实现本地和远程的同步。对于本模板来说，当你推送更改到 GitHub 时，不但将你的修改内容上传到了 GitHub，而且还会触发 GitHub Actions 工作流，自动重新构建、部署你最新的网站。

如果是第一次提交，VS Code 会弹出窗口让你登录 GitHub 账号：

<img width="264" height="92" alt="image" src="https://github.com/user-attachments/assets/be08729d-53de-48ff-880e-c29b47ef2f7b" />

此时点击你的 GitHub 账号登录即可，无需再手动配置用户名和 Token。


## 4. 常见问题

### ❓ 场景 1：我在公司电脑改了代码，回家电脑怎么同步？

如果你在另一台设备（或网页端）修改了代码，回到当前电脑时，**必须**先**拉取**最新代码，否则会报错。

```bash
# 在开始工作前，先运行这一句
git pull
```
这会从远程仓库同步最新的代码并更新本地仓库，从而让你的本地代码保持最新。

### ❓ 场景 2：`git push` 报错，提示 "rejected"

通常是因为远程仓库有你本地没有的更新（忘了运行上面的 `git pull`）。先运行 `git pull`，解决可能出现的冲突，再次 `push`。

如果你确认远程仓库的内容是错误的，想要用本地的代码覆盖，可以运行 `git push --force` 强制推送（命令有风险，操作需谨慎）。

---

## 5. 其他学习资源

* **[廖雪峰 Git 教程](https://liaoxuefeng.com/books/git/introduction/index.html)**
* **[Learn Git Branching](https://learngitbranching.js.org/?locale=zh_CN)**：一个非常棒的网页互动游戏，通过可视化动画教你 Git 命令。