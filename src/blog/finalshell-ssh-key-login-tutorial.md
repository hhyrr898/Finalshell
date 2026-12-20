---
layout: article.njk
title: FinalShell 怎么配置密钥登录？告别每次输入密码的烦恼
description: 每次登录服务器都要手动输入密码太麻烦？教你用 FinalShell 快速生成 SSH 密钥并配置免密登录，摆脱繁琐操作，提升服务器管理效率。
date: 2026-12-20
generated: true
category: 工具教程
tags: ["Windows客户端","SFTP传输","密钥登录"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 怎么配置密钥登录？告别每次输入密码的烦恼 配图"
---

每次连服务器都要敲密码，时间长了真的挺折腾。上周我在 2024 年 5 月更新的 FinalShell 4.5.2 版本上，重新梳理了一遍密钥登录的配置流程。其实只要把公钥上传对地方，以后点两下就能直接进系统。如果你也想省事，可以按我下面整理的步骤试一试。

## 第一步：在 FinalShell 里生成密钥对

打开软件后，我们先搞定密钥的生成。不用去别的地方找工具，FinalShell 自带了这个功能。

1. 点击顶部菜单栏的「工具」，在下拉菜单里找到并打开「SSH 密钥管理」。
2. 在弹出的窗口里，点击左上角的「生成新密钥」按钮。
3. 加密算法默认选 RSA 就行，位数保持 2048 或者是 4096 都可以，然后给这个密钥起个名字，比如叫 my-server-key，密码可以留空（如果你追求绝对安全也可以设置一个）。
4. 点击确定后，你就能在列表里看到刚刚生成的密钥对文件了。

![FinalShell密钥管理界面](/static/images/photo-1526374965328-7f61d4dc18c5.jpg)

## 第二步：把公钥上传并配置到服务器

密钥生成好之后，得让服务器认得它才行。

1. 在 FinalShell 的会话树里正常连接你的远程服务器，输入密码登录进去。
2. 在刚才的「SSH 密钥管理」窗口中，选中你刚才生成的那条记录，点击「导出公钥」或者直接右键复制公钥内容。
3. 登录到服务器终端，依次执行下面几行命令，把公钥写进配置文件里：
   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   nano ~/.ssh/authorized_keys
   ```
4. 把刚刚复制的公钥粘贴到文本的最末尾，保存并退出（如果你对命令行不熟，也可以看看 [FinalShell 常用命令历史技巧](/blog/finalshell-command-history-tips/) 来快速调用历史输入）。
5. 最后给权限收尾，输入 `chmod 600 ~/.ssh/authorized_keys`。

## 第三步：修改连接属性并测试免密登录

公钥放好了，还得告诉 FinalShell 登录时用哪个私钥文件。

1. 在左侧会话树中右键点击你的服务器连接，选择「编辑」。
2. 在连接属性弹窗的右下角或者认证设置区域，找到「登录方式」，把密码登录改成「Public Key（公钥）」。
3. 在私钥路径里，选择你刚才在软件里保存的私钥文件。
4. 点击保存，然后双击会话重新连接。如果一切顺利，这次它不会再弹窗问你要密码了。

要是连接时遇到了乱码或者字符集冲突，建议顺便参考下 [FinalShell 编码字符集修复教程](/blog/finalshell-encoding-charset-fix/) 来排查基础环境。

## 常见问题

**问：配置完密钥后，为什么还是提示让我输入密码？**
答：八成是权限没设对。Linux 对 `.ssh` 目录和 `authorized_keys` 文件的权限要求非常严格，目录必须是 700，文件必须是 600。另外也检查一下服务器的 `/etc/ssh/sshd_config` 文件里，`PubkeyAuthentication` 是不是被关掉了。

**问：生成的私钥不小心删了怎么办？**
答：如果私钥丢了，服务器上的公钥就失效了。你需要用原先的密码登录进服务器，把 `authorized_keys` 里面对应的公钥删掉，然后重新走一遍生成和上传的流程。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [SSH 密钥轮换](/blog/finalshell-ssh-key-configuration/)
- [Linux 批量接入](/blog/finalshell-linux-ssh-setup/)
- [SFTP 发布工作流](/blog/finalshell-sftp-file-transfer/)
