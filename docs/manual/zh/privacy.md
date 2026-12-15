---
title: "隐私"
description: "本分支不收集或发送使用统计"
sidebar:
  order: 150
---

本分支不收集或发送使用统计。检查和下载更新会访问 [GitHub Releases](https://github.com/yunis-du/shell-rs/releases)。

- **开始页的推广**：开始页显示时，最多每 3 小时向 shellrs.com 读一次推广内容和它的图片（图片也只在 shellrs.com 上），只发送 ShellRS 的版本号、操作系统和 CPU 架构，同检查更新。没有开关；读不到就不显示。

## 同步

开启「同步」后，ShellRS 把加密后的数据写进你选的文件夹（由网盘自己的程序上传），或直接上传到你填的 WebDAV 服务器或 S3 存储桶；ShellRS 不连接自己的同步服务器。文件整个加密，连设备名称（电脑名）、系统和 ShellRS 版本也在密文里，见「同步」。
