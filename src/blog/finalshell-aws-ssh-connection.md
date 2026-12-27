---
layout: article.njk
title: FinalShell 怎么连 AWS？用密钥对登录不报错的笨办法
description: 手把手教你用 FinalShell 连上 AWS 云服务器。针对 2026 年最新版本，解决密钥对下载、文件权限和连接报错的问题，告别白屏和超时的烦恼。
date: 2026-12-27
generated: true
category: 运维工具
tags: ["Windows客户端","SFTP传输","密钥登录"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 怎么连 AWS？用密钥对登录不报错的笨办法 配图"
---

刚买完 AWS 云服务器，兴冲冲地下载了 FinalShell 准备开搞，结果卡在登录这一步？别慌，AWS 默认不让用密码登录，必须靠密钥对。我测试时发现，只要漏掉一个文件权限设置，连接就会无限转圈或者直接报错。

## 准备工作

在动手之前，确保你的电脑上已经安装了最新版 FinalShell（比如 2026 年初发布的 v4.5.6 版本）。另外，在 AWS 控制台创建实例时，那个后缀名为 `.pem` 的私钥文件你肯定已经下载到本地了。如果还没下，赶紧去 AWS 后台重新生成一个，这东西丢了可就找不回来了。

## 第一步：检查并转换私钥文件权限

AWS 生成的 `.pem` 私钥文件，默认权限往往太开放了。FinalShell 对这个查得很严，如果权限不对，它根本不让你用。

1. 把下载好的 `your-key.pem` 放到一个安全且容易找到的文件夹里。
2. 如果你用的是 Mac 或 Linux，记得在终端敲一行 `chmod 400 your-key.pem` 把权限降下来。如果是 Windows 系统，右键点击文件属性，把其他用户的读取权限全关掉，只留当前用户可读。

## 第二步：在 FinalShell 里新建连接

打开软件，咱们开始正式配置。

1. 点击左上角的文件夹图标，打开会话管理器，然后点击左上角的“+”号新建连接，选择“SSH连接（Linux）”。
2. 在连接弹窗右下角的“基本设置”里，填入你的 AWS 服务器公网 IP 地址。名称随便起一个好认的。
3. 用户名这里特别注意：Ubuntu 系统默认是 `ubuntu`，CentOS 系统通常是 `ec2-user`，千万别傻乎乎地填 `root`。

## 第三步：配置密钥并成功登录

关键的一步来了，我们要把刚刚的私钥塞进软件里。

1. 在连接设置页面，找到“认证方式”这一栏，把它从默认的密码改成 `publickey`（公钥）。
2. 紧接着在“用户密钥”选项后面，点击文件夹按钮，把你刚才准备好的 `.pem` 私钥文件选进去。
3. 配置好后点击确定保存。双击左侧会话树里的刚建好的服务器名字，如果看到终端开始滚动输出欢迎信息，那就说明连上了。

![FinalShell 连接 AWS 密钥配置界面](/static/images/photo-1518770660439-4636190af475.jpg)

如果在连接过程中遇到了乱码或者编码问题，可以参考这篇 [FinalShell 编码字符集修复教程](/blog/finalshell-encoding-charset-fix/) 来调整终端显示。要是你以后换了电脑，记得提前看下 [FinalShell 备份会话配置方法](/blog/finalshell-backup-session-config/)，免得好不容易配好的服务器列表全丢了。

## 常见问题

1. **点击连接后一直显示“连接超时”怎么办？**
   九成是 AWS 的安全组（防火墙）没放行 22 端口。去 AWS 控制台的安全组入站规则里，添加一条自定义 TCP 规则，端口填 22，来源改成你的本地 IP 或者 `0.0.0.0/0`。

2. **提示“Permissions for ... are too open”怎么处理？**
   这就是我前面强调的私钥权限问题。FinalShell 拒绝读取权限过于宽松的私钥文件，按照第一步的提示重新收紧文件权限就能解决。

3. **连上去之后发现找不到以前敲过的命令了？**
   这是因为 AWS 新实例默认使用 ec2-user 登录，环境变量和之前的环境不同。你可以看看 [FinalShell 命令行历史技巧](/blog/finalshell-command-history-tips/) 来找回那些常用的操作记录。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [Linux 批量接入](/blog/finalshell-linux-ssh-setup/)
- [SSH 密钥轮换](/blog/finalshell-ssh-key-configuration/)
- [SFTP 发布工作流](/blog/finalshell-sftp-file-transfer/)
