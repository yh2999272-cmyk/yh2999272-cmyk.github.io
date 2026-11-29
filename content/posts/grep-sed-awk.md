---
title: "grep、sed、awk：Linux 文本三剑客实战"
date: 2026-11-05
draft: false
author: "缪以恒"
categories: ["文本处理"]
tags: ["grep", "sed", "awk", "正则表达式"]
summary: "把课上讲过的 grep 过滤、sed 流编辑和 awk 字段统计串成一条流水线：从水果清单到 /etc/passwd，再到进程信息，记录每个工具最常用的参数和真实输出。"
ShowToc: true
TocOpen: false
---

## 为什么要学这三个工具

Linux 里大量工作都是“对文本做筛选、替换、统计”。图形界面能做的事，命令行里往往一行管道就完成了。`grep` 负责**找**，`sed` 负责**改**，`awk` 负责**算**，三者组合起来几乎没有处理不了的文本任务。

先准备一个练习文件：

```bash
$ cat > fruit.txt <<'EOF'
apple 10 red
banana 5 yellow
cherry 20 red
date 8 brown
grape 15 purple
EOF
```

## 一、grep：按行筛选

常用参数组合：

| 参数 | 作用 |
| --- | --- |
| `-i` | 忽略大小写 |
| `-v` | 反向选择（不包含） |
| `-n` | 显示行号 |
| `-r` | 递归搜索目录 |
| `-c` | 只输出匹配行数 |

```bash
$ grep -n "red" fruit.txt
1:apple 10 red
3:cherry 20 red

$ grep -v "red" fruit.txt
banana 5 yellow
date 8 brown
grape 15 purple

$ grep -c "red" fruit.txt
2
```

递归搜索源码里的关键词时，`grep -rn "TODO" ./src` 比逐个文件打开快得多；配合 `--include="*.c"` 还能限定文件类型。

## 二、sed：流式编辑

`sed` 按行读入、处理后输出，默认**不改原文件**（加 `-i` 才写回）。最常用的是替换：

```bash
$ sed 's/red/green/' fruit.txt      # 每行只替换第一次
apple 10 green
...
$ sed 's/red/green/g' fruit.txt     # 全局替换
$ sed -i 's/apple/APPLE/g' fruit.txt
```

按行号或模式删除、打印：

```bash
$ sed -n '2p' fruit.txt             # 只打印第 2 行
banana 5 yellow
$ sed '/banana/d' fruit.txt         # 删除包含 banana 的行
```

`-n` 与 `p` 搭配是“静默模式 + 打印”，是筛出指定行的标准写法；`-i.bak` 可以在原地修改前自动留一份备份。

## 三、awk：按字段统计

`awk` 把每行按分隔符切成若干字段（默认空白，`-F` 可指定），`$1`、`$2`… 表示各列，`$0` 表示整行。

```bash
$ awk '{print $1, $2}' fruit.txt
apple 10
banana 5
...

$ awk '$2 > 10 {print $1}' fruit.txt
cherry
grape
```

内置变量 `NR`（当前行号）、`NF`（字段数）很好用。统计总价：

```bash
$ awk '{sum += $2} END {print "total =", sum}' fruit.txt
total = 58
```

处理 CSV 时指定逗号分隔，并跳过表头：

```bash
$ awk -F, 'NR > 1 {print $2}' data.csv
```

## 四、三剑客组合

最典型的场景：从 `ps aux` 里找某个进程，再统计内存占用。

```bash
$ ps aux | grep -i "firefox" | grep -v grep | awk '{sum += $6} END {print sum/1024, "MB"}'
```

这里的 `grep -v grep` 是为了排除 `grep` 自己那一行，否则统计结果会多算一条。同样的思路也可以用来分析 `/etc/passwd`：

```bash
$ awk -F: '$3 >= 1000 {print $1, $3}' /etc/passwd
miaoiyheng2023901716 1000
```

## 小结

- `grep` 解决“哪一行符合条件”；
- `sed` 解决“怎么改”；
- `awk` 解决“怎么按列算”。

三个工具都用管道串联时，先想清楚每一步输出的格式，再决定下一步用什么分隔符和字段，比死记参数有用得多。
