---
title: Vercel 零成本部署 Umami
published: 2026-11-13
description: 统计工具试了一圈，最后选了 Umami。
tags: [Umami]
category: 教程
draft: true
---

# 前言

你要是也在写静态博客，大概熟悉这种状态：文章一篇篇往外发，读者来没来、从哪儿来，只能靠猜。

想给博客补上这块，Umami 丢给 Vercel 跑，数据交给 Neon 送的 Postgres，个人博客那点量绰绰有余。

# 复刻仓库

打开 [Umami](https://github.com/umami-software/umami) 的 GitHub 仓库，点击 `Fork` 复制一份。

# 创建数据库

使用 GitHub 账号登录 Vercel，在首页菜单栏找到 `Storage`，创建 `Neon`，地区推荐选新加坡。

建好点击 `Open in Neon` 进去，在左侧菜单栏找到 `Postgres database` - `Computes`，点击 `Connect` 得到池化连接字符串，再关闭 `Connecttion pooling` 即可获取直连字符串，两条字符串都保存好，后面要用。

![ ](https://img.ax6b.cn/file/1796728195905_deployumami1.webp)

# 配置环境变量并部署

回到 Vercel，点击 `Create New` - `Project`，导入 Umami 仓库，点击 `Import single project` 导入单个项目。

![ ](https://img.ax6b.cn/file/1796729197335_deployumami2.webp)

展开 `Environment Variables`，添加 3 条环境。

1. 变量名称：`DATABASE_URL`，值输入池化连接字符串。

2. 变量名称：`DIRECT_DATABASE_URL`，值输入直连字符串。

3. 变量名称：`APP_SECRET`，值怎么输入你随意，微信密码都行。

![ ](https://img.ax6b.cn/file/1796730420238_deployumami3.webp)

配置齐了，点击 `Create Project`，再点击 `Deploy` 开始部署。

成功后访问 Vercel 分配的域名，默认账号：`admin`，默认密码：`umami`，上去第一件事改密码。

# 总结

部署过程相当简单，后台简洁，最好做自定义域名，默认分配域名基本被墙了。
