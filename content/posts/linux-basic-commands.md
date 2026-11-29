---
title: "Linux 基本命令与目录操作实践"
date: 2026-10-15
draft: false
author: "缪以恒"
categories: ["Linux基础"]
tags: ["Linux", "命令", "目录", "权限"]
summary: "在VirtualBox里装好Ubuntu 20.04后，从pwd、ls、cd这些最基础的命令开始，把文件操作、权限管理和网络命令完整过了一遍，本文是这次实验的命令速查与踩坑记录。"
ShowToc: true
TocOpen: false
---

## 实验环境

| 项目 | 配置 |
| --- | --- |
| 宿主机 | Windows 11，VirtualBox 7.2 |
| 虚拟机 | Ubuntu 20.04.6 LTS，4 核 / 4 GB 内存 |
| 登录用户 | `miaoiyheng2023901716` |
| 网络 | NAT（`10.0.2.15`）+ Host-Only（`192.168.56.101`） |

选择 Ubuntu 20.04 是因为课程实验指导书以它为例，apt 源里的软件版本和老师演示的完全一致，少了很多“版本对不上”的麻烦。

## 一、目录与文件操作

登录后第一件事是搞清楚“我在哪”。`pwd` 打印当前绝对路径，`ls -lh` 用长格式、人类可读的单位列出目录内容：

```bash
$ pwd
/home/miaoiyheng2023901716
$ ls -lh
drwxr-xr-x 2 miaoiyheng2023901716 miaoiyheng2023901716 4.0K 10月 12 09:31 Desktop
drwxr-xr-x 2 miaoiyheng2023901716 miaoiyheng2023901716 4.0K 10月 12 09:31 Documents
```

`cd` 的几个高频写法：`cd ~` 回家目录，`cd -` 回到上一次的目录，`cd ..` 上一级。

创建和复制文件时，`mkdir -p` 能一次建出多层目录，`cp -r` 才能递归复制目录，`mv` 既能移动也能改名：

```bash
$ mkdir -p ~/linux-lab/{docs,backup}
$ echo "hello linux" > ~/linux-lab/docs/note.txt
$ cp -r ~/linux-lab/docs ~/linux-lab/backup/
$ mv ~/linux-lab/docs/note.txt ~/linux-lab/docs/readme.txt
```

> 踩坑：`rm -rf` 一定要先 `pwd` 确认位置。我有一次在 `~/linux-lab` 里敲 `rm -rf *`，幸好只是测试目录，但也足够吓人。

## 二、查看文件内容

- `cat`：适合短文件，一次全部输出；
- `less`：长文件分页查看，`/关键词` 搜索、`q` 退出；
- `head -n 5` / `tail -n 5`：只看头尾；
- `tail -f`：实时跟踪日志，排查服务问题时最常用。

```bash
$ head -n 3 /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
```

## 三、权限管理

`ls -l` 第一列的 10 个字符就是权限位：第 1 位是文件类型（`-` 普通文件、`d` 目录），后面每 3 位分别是属主、属组、其他人的 `rwx`。

```bash
$ touch script.sh
$ chmod 755 script.sh
$ ls -l script.sh
-rwxr-xr-x 1 miaoiyheng2023901716 miaoiyheng2023901716 0 10月 15 10:02 script.sh
```

`755` 即 `rwxr-xr-x`：属主可读写执行，同组和其他人只能读和执行。改属主用 `chown user:group file`，需要 `sudo`。

## 四、网络相关命令

```bash
$ ip addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3
$ ping -c 3 www.baidu.com
3 packets transmitted, 3 received, 0% packet loss
$ ssh miaoiyheng2023901716@192.168.56.101
```

`ip addr` 取代了老教材里的 `ifconfig`；`ping -c 3` 限制次数，避免一直刷屏；`ssh` 连的是 Host-Only 网卡的地址，这样从宿主机访问虚拟机最稳定。

## 小结

这些命令单独看都很简单，但真正串起来用才会形成手感：先用 `pwd` 确认位置，再用 `ls` 看清内容，然后用 `cp`/`mv` 操作，最后 `chmod` 调整权限。下一步准备把 `grep`、`sed`、`awk` 这三个文本工具系统整理一遍。
