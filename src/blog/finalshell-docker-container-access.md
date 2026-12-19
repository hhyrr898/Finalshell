---
layout: article.njk
title: FinalShell 怎么连 Docker 容器？查看日志和进容器其实很简单
description: 用 FinalShell 连服务器看 Docker 容器日志总是手忙脚乱？本文教你如何快速进入容器内部排查问题，并用最顺手的方式实时查看日志，告别繁琐的命令行切换。
date: 2026-12-19
generated: true
category: 实用技巧
tags: ["Linux环境","开发调试","移动端"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 怎么连 Docker 容器？查看日志和进容器其实很简单 配图"
---

昨天重装系统后，我差点忘了怎么在 FinalShell 里直接看 Docker 容器的实时日志。每次都要先 SSH 连上服务器，再敲一堆命令，实在太麻烦了。其实只要用对小技巧，管理容器可以变得很轻松。

## 经常有人问的 Docker 容器连接与日志查看问题

### FinalShell 能不能不登录宿主机直接看 Docker 日志？

当然可以。很多新手习惯先用 SSH 连上服务器，然后敲 `docker logs -f`。其实你可以借助 FinalShell 的可视化面板或者配合 [finalshell-command-history-tips](/blog/finalshell-command-history-tips/) 记录的常用命令来提效。如果你安装的是 4.5.2 版本，在左侧的主机树形菜单展开后，配合内置的终端标签页，把常用的查看日志命令保存为快捷键，点一下就能自动发送到终端执行，不用每次都手输长串命令。

### 怎么在 FinalShell 里面快速进入正在运行的容器？

如果你需要直接修改容器内的配置文件或者排查死机问题，进容器是家常便饭。操作步骤其实非常简单：
1. 打开 FinalShell 并成功连接到你的 Linux 远程服务器。
2. 在下方或右侧的终端窗口中，输入命令 `docker ps` 查出你想要进入的目标容器 ID 或名称。
3. 输入进入容器的标准命令 `docker exec -it 你的容器名称 /bin/bash`（如果报错找不到 bash，可以把最后的 `/bin/bash` 换成 `/bin/sh`），回车后就能直接切进容器内部开始干活了。

![服务器运维与容器管理日志](/static/images/photo-1518770660439-4636190af475.jpg)

### 容器里的中文日志在 FinalShell 里显示乱码怎么办？

这个问题我上周刚踩过坑。由于容器内部的默认编码和 FinalShell 客户端的不一致，输出中文时经常变成一堆问号或方块。最直接的解决办法是检查并调整字符集。你可以顺便参考 [finalshell-encoding-charset-fix](/blog/finalshell-encoding-charset-fix/) 里面的具体调整方法。通常在 FinalShell 的连接属性里，把编码改成 UTF-8，同时在容器启动时加上环境变量 `LANG=C.UTF-8`，就能彻底告别乱码困扰。

### 多个 Docker 容器同时报错，怎么在 FinalShell 里分屏对比日志？

当线上服务出故障时，往往需要同时盯着两个甚至三个容器的日志输出。FinalShell 自带的分屏功能这时候就派上用场了。你可以在现有的终端标签页上点击鼠标右键，选择“垂直分屏”或者“水平分屏”。这样就能在一个窗口里，左边跑着网关服务的 `docker logs -f`，右边跑着数据库容器的实时输出，排查问题时一眼就能看出是哪个环节先出了异常。

### 误关了 FinalShell 窗口，里面正在跑的容器日志会断开吗？

这是很多人担心的数据安全问题。好消息是，这完全取决于你的启动方式。如果你直接在终端敲 `docker logs -f`，一旦客户端强制关闭，日志输出确实就停了。为了避免这种情况，建议把容器的输出配合 `screen` 或者 `tmux` 工具，或者直接把日志重定向到宿主机的指定日志文件中。这样哪怕你直接关闭软件，后台的容器依然在稳稳运行，等你重新打开软件连上服务器后，随时可以再次查看日志文件。

## 常见问题

- **为什么用 FinalShell 的文件传输功能找不到 Docker 挂载的目录？**
  因为容器内部的目录结构和宿主机是隔离的。你在 FinalShell 的 SFTP 视图里看到的默认是宿主机的根目录。如果你想管理容器里的文件，必须先在宿主机上找到对应挂载的绝对路径，或者直接通过前面提到的进入容器方式来进行操作。
- **如果服务器性能比较差，开多个容器日志监控会让 FinalShell 卡顿吗?**
  确实会有影响。`docker logs -f` 如果输出的数据量太大，终端不断刷新会占用一定的客户端内存和 CPU。建议在排查完问题后及时按 `Ctrl + C` 停止日志滚动，或者在命令后面加上 `--tail 100` 只看最后 100 行，避免客户端界面出现假死。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [Linux 批量接入](/blog/finalshell-linux-ssh-setup/)
- [SFTP 发布工作流](/blog/finalshell-sftp-file-transfer/)
- [负载异常判读](/blog/finalshell-server-monitoring-basics/)
