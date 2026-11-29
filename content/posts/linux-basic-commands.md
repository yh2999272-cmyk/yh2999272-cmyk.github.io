---
title: "Linux 基本命令与目录操作实践"
date: 2026-10-15
draft: false
author: "缪以恒"
categories: ["Linux基础"]
tags: ["Linux", "命令", "目录", "权限"]
summary: "在 VirtualBox 的 Ubuntu 20.04 上完成的基础命令实验：目录与文件操作、文件内容查看、权限设置和网络配置命令，整理为命令说明、示例输出与操作注意事项。"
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

实验环境与课程指导书一致，命令写法与输出格式可以直接对照教材。

## 一、目录与文件操作

登录后先用 `pwd` 查看当前工作目录的绝对路径，再用 `ls -lh` 以长格式、易读单位列出目录内容：

```bash
$ pwd
/home/miaoiyheng2023901716
$ ls -lh
drwxr-xr-x 2 miaoiyheng2023901716 miaoiyheng2023901716 4.0K 10月 12 09:31 Desktop
drwxr-xr-x 2 miaoiyheng2023901716 miaoiyheng2023901716 4.0K 10月 12 09:31 Documents
```

`cd` 的常用形式有三种：`cd ~` 回到用户主目录，`cd -` 返回上一次所在目录，`cd ..` 进入上一级目录。

创建和复制文件时，`mkdir -p` 可以一次建立多层目录，复制目录必须加 `-r`，`mv` 同时用于移动和重命名：

```bash
$ mkdir -p ~/linux-lab/{docs,backup}
$ echo "hello linux" > ~/linux-lab/docs/note.txt
$ cp -r ~/linux-lab/docs ~/linux-lab/backup/
$ mv ~/linux-lab/docs/note.txt ~/linux-lab/docs/readme.txt
```

> 注意：`rm -rf` 删除后无法恢复，执行前应先用 `pwd` 和 `ls` 确认当前目录与目标文件。

## 二、查看文件内容

- `cat`：适合短文件，一次输出全部内容；
- `less`：分页查看长文件，`/关键词` 搜索，`q` 退出；
- `head -n 5` / `tail -n 5`：只显示文件开头或结尾若干行；
- `tail -f`：持续输出文件新增内容，常用于查看服务日志。

```bash
$ head -n 3 /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
```

## 三、权限管理

`ls -l` 输出的第一列共 10 个字符，第 1 位表示文件类型（`-` 为普通文件，`d` 为目录），其后每 3 位依次是属主、属组和其他用户的读、写、执行权限。

```bash
$ touch script.sh
$ chmod 755 script.sh
$ ls -l script.sh
-rwxr-xr-x 1 miaoiyheng2023901716 miaoiyheng2023901716 0 10月 15 10:02 script.sh
```

`755` 对应 `rwxr-xr-x`，即属主可读、写、执行，同组用户和其他用户只读、执行。修改文件属主使用 `chown user:group file`，该命令需要 `sudo` 权限。

## 四、网络相关命令

```bash
$ ip addr show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic enp0s3
$ ping -c 3 www.baidu.com
3 packets transmitted, 3 received, 0% packet loss
$ ssh miaoiyheng2023901716@192.168.56.101
```

`ip addr` 用于查看网卡地址，已取代旧教材中的 `ifconfig`；`ping -c 3` 限定发送次数，避免命令持续输出；`ssh` 连接的是 Host-Only 网卡地址，该地址在宿主机与虚拟机之间保持稳定。

## 小结

上述命令的使用顺序是：用 `pwd` 确认位置，用 `ls` 查看内容，用 `cp`、`mv` 完成文件操作，最后用 `chmod` 调整权限。下一篇文章整理文本处理工具 `grep`、`sed`、`awk` 的用法。
