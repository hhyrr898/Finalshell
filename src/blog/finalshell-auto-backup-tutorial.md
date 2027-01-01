---
layout: article.njk
title: FinalShell 怎么搞定服务器自动备份？这三个步骤就够了
description: 每次手动备份服务器配置太麻烦？我最近摸索出一套用 FinalShell 配合定时任务实现自动备份的方法，简单几步就能让服务器每天定时打包数据，省去人工操作的烦恼。
date: 2027-01-01
generated: true
category: 工具使用
tags: ["移动端","会话管理","端口转发"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 怎么搞定服务器自动备份？这三个步骤就够了 配图"
---

每次手动备份服务器配置实在太折腾，我一般会先写个简单的打包脚本，再交给系统的定时任务去跑。今天分享一个在 FinalShell 4.5.12 里快速搞定服务器自动备份的轻量方法，不用装一堆复杂的第三方插件。

![服务器运维与自动备份](/static/images/photo-1551288049-bebda4e38f71.jpg)

## 第一步：编写备份脚本

先用 FinalShell 连上你的 Linux 服务器，在根目录下创建一个备份脚本。你可以直接建一个名为 `auto_backup.sh` 的文件，里面写好你要打包的目录和存放路径，比如把网站源码和数据库导出打包压缩。

## 第二步：赋予执行权限

脚本写好后还不能直接跑，需要在终端里给它加个执行权限。输入简单的命令让它变成可执行文件，顺便自己手动运行一次看看能不能正常生成压缩包，确保路径没写错。

## 第三步：添加定时任务

最后一步是让系统每天自动执行这个脚本。通过 crontab 设置好时间，比如每天凌晨两点自动跑一次。如果你在配置过程中不小心把连接配置弄丢了，可以参考这篇关于[会话配置备份](/blog/finalshell-backup-session-config/)的技巧提前防范。要是经常敲重复命令，也可以看看[命令历史使用技巧](/blog/finalshell-command-history-tips/)来提高效率。

## 常见问题

### 备份文件越积越多怎么处理？

你可以在脚本里加一行清理命令，只保留最近七天的压缩包，防止硬盘空间被旧备份撑爆。

### 为什么定时任务跑了却没有生成文件？

多半是脚本里的路径写成了相对路径，在定时任务中最好全部使用绝对路径。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [Linux 批量接入](/blog/finalshell-linux-ssh-setup/)
- [SFTP 发布工作流](/blog/finalshell-sftp-file-transfer/)
- [多环境会话树](/blog/finalshell-session-group-management/)
