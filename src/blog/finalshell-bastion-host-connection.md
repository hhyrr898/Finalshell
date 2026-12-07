---
layout: article.njk
title: FinalShell 怎么通过跳板机连内网？多级跳转其实不难
description: 公司内网服务器只能通过跳板机访问？本文教你用 FinalShell 轻松搞定多级 SSH 跳转配置，让你在本地电脑直接管理内网机器，告别繁琐的手动登录步骤。
date: 2026-12-07
generated: true
category: 运维工具
tags: ["服务器运维","移动端","SSH连接"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 怎么通过跳板机连内网？多级跳转其实不难 配图"
---

平时上班想连内网服务器，总得先登跳板机再跳转，步骤特别繁琐。今天我就手把手带大家用 FinalShell 把这个过程简化，直接从本地连上目标机器。

## 什么是 FinalShell 的跳板机连接？

简单来说，跳板机（也叫堡垒机）就是进入内网的唯一大门。正常的 SSH 连接是本地直接连目标服务器，而跳板机模式则是让 FinalShell 帮你在中间搭一座桥，先连上跳板机，再通过它自动转发到内网的目标机器上。这样你就不需要每次都手动输两次账号密码了。

## FinalShell 支持多级跳转吗？

支持的。我在测试时发现，不管是简单的一级跳板机，还是需要连过两三台机器的复杂网络环境，FinalShell 都能应付。只要你把每一层的 IP、端口和登录凭证按顺序填好，它就能像多米诺骨牌一样自动完成串联登录。

## 怎么在 FinalShell 里配置跳板机连接？

如果你使用的是 4.5.2 版本，配置过程其实挺直观的，跟着下面这三步走就行：

1. 先在连接管理器里，正常新建一个目标服务器的 SSH 连接信息，填好内网 IP 和账号密码。
2. 找到设置里的“高级”或者“网关机”选项（不同小版本叫法微调），勾选通过代理或跳板机连接。
3. 在弹出的跳板机配置里，把跳板机的 IP、端口、用户名以及密钥或密码填进去，保存后双击连接即可。

配置好基础连接后，如果你还需要管理其他服务器的备份文件，可以参考[FinalShell会话配置备份与迁移指南](/blog/finalshell-backup-session-config/)，避免换电脑时又要重新配一遍。

## 连上去之后终端卡顿或者乱码怎么办？

通过多级跳转后，网络稍微不稳定就容易遇到卡顿或者输出乱码。遇到这种情况，通常是因为编码格式没对齐。你可以右键点击会话标签，把终端编码手动改成 UTF-8。如果经常需要敲一长串命令，还可以利用[FinalShell历史命令搜索与快捷技巧](/blog/finalshell-command-history-tips/)来提升平时的操作效率。

## 登录时提示连接超时是怎么回事？

提示超时一般有两个原因：要么是你的跳板机本身连不上，要么是跳板机到内网目标机器之间的网络不通。你可以先单独测试能不能连上跳板机。另外，如果你平时还喜欢在服务器上跑一些容器服务，建议顺便看看[FinalShell连接与管理Docker容器技巧](/blog/finalshell-docker-container-access/)，能省去不少切窗口的麻烦。

![FinalShell跳板机配置界面](/static/images/photo-1486406146926-c627a92ad1ab.jpg)

## 常见问题

问：跳板机用的是密钥登录，怎么在 FinalShell 里绑定？
答：在跳板机设置页面，认证方式选择“Public Key”，然后点击右侧的文件夹按钮导入你的私钥文件（.pem 或私钥文本），如果有 passphrase 顺便填上就行。

问：手机端能用这个跳转功能吗？
答：如果你用的是安卓设备，部分高级跳转特性可能受限，具体可以参考[FinalShell安卓客户端SSH连接教程](/blog/finalshell-android-ssh-client/)了解移动端的实际支持情况。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [SSH 密钥轮换](/blog/finalshell-ssh-key-configuration/)
- [隧道端口映射](/blog/finalshell-port-forwarding-guide/)
- [多环境会话树](/blog/finalshell-session-group-management/)
