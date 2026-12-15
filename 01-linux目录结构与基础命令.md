---
title: "Linux 目录结构与基础命令入门"
date: 2026-11-20T10:00:00+08:00
draft: false
tags: ["Linux", "命令", "入门"]
categories: ["Linux基础"]
---

## 什么是 Linux

Linux 是一套免费使用和自由传播的类 Unix 操作系统，支持多用户、多任务、多线程和多 CPU。它继承了 Unix 以网络为核心的设计思想，是一个性能稳定的多用户网络操作系统。常见的 Linux 发行版有 Ubuntu、Debian、CentOS、Fedora、openSUSE 等。

与 Windows 相比，Linux 最大的特点是**开源免费**、**命令行功能强大**、**权限管理严格**，软件安装通常通过包管理工具（如 apt）完成，而不是运行 exe 安装程序。

## 目录结构

Linux 采用**单根树形目录结构**，一切目录和文件都从根目录 `/` 分枝：

| 目录 | 作用 |
|------|------|
| `/bin` `/sbin` | 基本命令 / 系统管理命令 |
| `/etc` | 系统配置文件 |
| `/home` | 普通用户主目录 |
| `/root` | 超级用户（root）主目录 |
| `/usr` | 应用程序及文件 |
| `/var` | 日志等可变数据 |
| `/tmp` | 临时文件 |
| `/dev` | 设备文件 |

**绝对路径**从 `/` 开始写起，如 `/home/guo/a.txt`；**相对路径**相对于当前目录，如 `./a.txt`（当前目录）、`../a.txt`（上级目录）。普通用户下 `~` 表示自己的主目录。

## 常用基础命令

```bash
pwd            # 显示当前目录绝对路径
cd /etc        # 切换目录（cd ~ 回主目录，cd .. 回上级）
ls -la         # 列出目录内容（-l 详细信息，-a 含隐藏文件）
mkdir -p a/b   # 递归创建目录
cp -r dir1 dir2_backup   # 复制（-r 递归复制目录）
mv a.txt b.txt # 移动/重命名
rm -rf 目录    # 删除（谨慎！）
cat file.txt   # 查看文件内容
```

## 小结

初学 Linux 的关键是理解"一切皆文件"和树形目录结构，先熟练掌握 pwd、cd、ls 三件套，再逐步扩展到文件操作与权限管理。更多命令可参考[菜鸟教程 Linux 命令大全](https://www.runoob.com/linux/linux-command-manual.html)。
