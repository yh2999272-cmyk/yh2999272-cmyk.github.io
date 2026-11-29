---
title: "grep、sed、awk：Linux 文本处理实践"
date: 2026-11-05
draft: false
author: "缪以恒"
categories: ["文本处理"]
tags: ["grep", "sed", "awk", "正则表达式"]
summary: "grep 按行筛选、sed 流式编辑、awk 按字段统计三个工具的实验记录，包含常用参数说明、示例输出以及三者在管道中的组合用法。"
ShowToc: true
TocOpen: false
---

## 工具分工

Linux 中的文本处理大多可以归为三类操作：筛选符合条件的行、修改行内容、按字段统计。`grep` 负责筛选，`sed` 负责编辑，`awk` 负责分段计算，三者常通过管道组合使用。

以下示例使用同一个练习文件：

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

常用参数：

| 参数 | 作用 |
| --- | --- |
| `-i` | 忽略大小写 |
| `-v` | 反向选择（输出不匹配的行） |
| `-n` | 显示行号 |
| `-r` | 递归搜索目录 |
| `-c` | 只输出匹配的行数 |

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

在源码目录中查找关键字时，可使用 `grep -rn "TODO" ./src`，一次完成目录遍历与行号显示；加上 `--include="*.c"` 可以限定只搜索指定类型的文件。

## 二、sed：流式编辑

`sed` 按行读入并处理，默认把结果输出到标准输出，不修改原文件；加 `-i` 才会写回文件。最常用的操作是替换：

```bash
$ sed 's/red/green/' fruit.txt      # 每行只替换第一次匹配
apple 10 green
...
$ sed 's/red/green/g' fruit.txt     # 全局替换
$ sed -i 's/apple/APPLE/g' fruit.txt
```

按行号或文本模式删除、打印：

```bash
$ sed -n '2p' fruit.txt             # 只打印第 2 行
banana 5 yellow
$ sed '/banana/d' fruit.txt         # 删除包含 banana 的行
```

`-n` 与 `p` 组合是“关闭默认输出并打印指定行”的固定写法。使用 `-i.bak` 可以在修改原文件前保留一份 `.bak` 备份。

## 三、awk：按字段统计

`awk` 将每行按分隔符切分为若干字段，默认分隔符为空白字符，可用 `-F` 指定。`$1`、`$2` 依次表示各字段，`$0` 表示整行。

```bash
$ awk '{print $1, $2}' fruit.txt
apple 10
banana 5
...

$ awk '$2 > 10 {print $1}' fruit.txt
cherry
grape
```

内置变量 `NR` 表示当前行号，`NF` 表示字段数。下面的命令对各行的第二列求和：

```bash
$ awk '{sum += $2} END {print "total =", sum}' fruit.txt
total = 58
```

处理 CSV 文件时可用 `-F,` 指定逗号分隔，并用 `NR > 1` 跳过表头：

```bash
$ awk -F, 'NR > 1 {print $2}' data.csv
```

## 四、组合使用

常见的组合场景是从进程列表中筛选指定进程并统计其内存占用：

```bash
$ ps aux | grep -i "firefox" | grep -v grep | awk '{sum += $6} END {print sum/1024, "MB"}'
```

其中 `grep -v grep` 用于排除 `grep` 自身的命令行，否则统计结果会多出一行。同样的方法可用于解析 `/etc/passwd`：

```bash
$ awk -F: '$3 >= 1000 {print $1, $3}' /etc/passwd
miaoiyheng2023901716 1000
```

## 小结

- `grep` 判断哪一行符合条件；
- `sed` 决定如何修改行内容；
- `awk` 完成按字段的提取与计算。

三者串联时，需要先确定每一步输出的分隔符与字段位置，再选择下一步使用的参数。
