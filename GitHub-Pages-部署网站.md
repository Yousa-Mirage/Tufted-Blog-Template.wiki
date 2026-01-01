# 如何使用 GitHub Pages 免费部署你的网站？

你已经能在本地预览网站了，现在是时候把它发布到互联网上，让所有人都能访问了！

本模板使用 **GitHub Pages** 配合 **GitHub Actions** 来实现完全自动化的部署。

## ⚙️ 步骤 1：开启 GitHub Pages (仅需一次)

默认情况下，GitHub 仓库的 Pages 功能可能是关闭的，或者配置不正确，你需要手动启用和配置 GitHub Pages 功能：

1. 进入你自己的 GitHub 仓库页面。
2. 点击顶部导航栏最右侧的 **⚙️ Settings (设置)** 。
3. 在左侧侧边栏中，找到 **Code and automation** 区域，点击 **Pages**。
4. **关键设置**：
    * 在 **Build and deployment (构建与部署)** 中找到 **Source (来源)** 选项。
    * 将其从 "Deploy from a branch" 修改为 **GitHub Actions**。

## 🖱️ 步骤 2：触发第一次部署

修改完设置后，网站可能不会立即出现。你需要做一个“动作”来激活它。

1. 回到你的电脑上，**修改任意文件**（比如在 `README` 里加个句号，或者写一篇新文章）。
2. 将修改提交并推送到 GitHub (**git commit & git push**)。
3. *或者，如果你只是想测试，可以直接在 GitHub 网页上点击 Actions 选项卡手动触发：*
    * 点击仓库顶部的 **Actions** 选项卡
    <img width="724" height="70" alt="图片" src="https://github.com/user-attachments/assets/f34ef262-d8aa-4245-86e0-35b83499fb32" />
    
    * 在左侧 "Actions" 部分，你应该能看到一个名为 "Deploy" 的工作流，旁边带有一个 "Trigger manually" 按钮
    <img width="243" height="121" alt="图片" src="https://github.com/user-attachments/assets/6b9ddd8d-96ba-4108-99fe-734b6c7dcd7c" />
    
    * 点击 "Trigger manually" 按钮，在弹窗中点击绿色的 "Run workflow" 按钮
    <img width="242" height="124" alt="图片" src="https://github.com/user-attachments/assets/7d6ea1ff-fae8-42f8-ab4b-c01a89dd8fab" />

## 👀 步骤 3：查看部署进度

当你触发部署工作流后：

1. 点击仓库顶部的 **Actions** 选项卡。
2. 在 "All workflows " 中，你应该能看到一个正在运行的工作流，旁边有一个转圈的黄色图标 🟡。
<img width="222" height="59" alt="图片" src="https://github.com/user-attachments/assets/6c8bb039-8118-40d2-ac75-5aac131ab06c" />

3. 等待约 1 分钟（Typst 编译极快）。
4. 当图标变成绿色的对勾 ✅ 时，说明部署成功了！
<img width="222" height="59" alt="图片" src="https://github.com/user-attachments/assets/2a203785-d000-4f50-8ff7-ce5ca5fe04bb" />

## 🌐 访问网站

部署成功后，你就可以访问你的网站。GitHub Pages 默认为你提供了一个免费域名：`https://<your-github-name>.github.io/`。例如我的 GitHub 用户名是 `Yousa-Mirage`，那么我的网站就是 [`https://yousa-mirage.github.io/`](https://yousa-mirage.github.io/)。

## 🧠 为什么提交后网站会自动更新？

你可能会好奇：“为什么我只是在电脑上改了代码，然后提交到 GitHub，GitHub 就能自动帮我把网站生成好并发布出去？”

这是因为我在项目里内置了一个 **“机器人”**。在你的项目里，有一个 `.github/workflows/deploy.yml` 文件，它就是给 GitHub 服务器的指令说明，提供了基于 GitHub Actions 的 **CI/CD (持续集成/持续部署)** 流程。

1.  **监听**：一旦有人向 `main` 分支推送了代码，整个流程就开始工作。
2.  **启动环境**：GitHub 会临时给你分配一台云端的虚拟电脑（通常是 Linux 系统）。
3.  **安装工具**：按照指令说明，这台虚拟电脑会自动安装 uv 和 Typst（就像你在自己电脑上做的一样，但这里是自动的）。
4.  **编译构建**：机器人运行 `uv run build.py` 命令。它会读取你的 `.typ` 文章，把它们编译成 HTML 网页和 PDF 文件，存放在 `_site` 文件夹里。
5.  **上传发布**：最后，机器人把 `_site` 文件夹里的内容打包，上传到 GitHub Pages 服务器，生成你的网站。

这就是为什么你不需要手动上传生成的网页文件。你只管写文章（`.typ`）和本地编译预览，然后把你写好的文章（`.typ`）提交到 GitHub，剩下的繁琐工作全由“机器人”在云端搞定。