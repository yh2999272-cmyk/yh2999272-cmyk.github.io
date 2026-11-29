---
title: "Shell 脚本与 Makefile 编译实践"
date: 2026-11-18
draft: false
author: "缪以恒"
categories: ["编程实践"]
tags: ["Shell", "Makefile", "gcc", "脚本"]
summary: "从两个小脚本（判断年龄、tar 备份）到用 Makefile 管理 C语言多文件编译，记录 Shell 的变量、分支、参数判断，以及 make 的依赖、变量和伪目标写法。"
ShowToc: true
TocOpen: false
---

## 一、Shell 脚本基础

脚本第一行 `#!/bin/bash` 指定解释器，保存后用 `chmod +x` 赋予执行权限再运行。变量赋值等号两边**不能有空格**，引用时加 `$`：

```bash
#!/bin/bash
name="缪以恒"
echo "你好，$name"
```

位置参数 `$1`、`$2` 表示传入的参数，`$#` 是参数个数，`$?` 是上一条命令的退出状态。这三个在写健壮的脚本时几乎必用。

## 二、判断年龄的小脚本

需求：读入年龄，小于 18 提示未成年，18 到 60 提示成年，大于 60 提示老年。

```bash
#!/bin/bash
read -p "请输入您的年龄：" age

if [ "$age" -lt 18 ]; then
    echo "未成年人"
elif [ "$age" -le 60 ]; then
    echo "成年人"
else
    echo "老年人"
fi
```

`[` 与 `]` 内侧必须有空格；数字比较用 `-lt`、`-le`、`-gt`、`-eq`，字符串比较用 `=`、`!=`。如果输入的不是数字，`-lt` 会报错，更严谨的写法是先用正则校验：

```bash
if ! [[ "$age" =~ ^[0-9]+$ ]]; then
    echo "请输入数字！"
    exit 1
fi
```

## 三、带参数检查的备份脚本

需求：把指定目录打包成 `tar.gz`，备份到 `~/backup`，并保留时间戳。

```bash
#!/bin/bash
set -e

src_dir="$1"
backup_dir="$HOME/backup"

if [ -z "$src_dir" ]; then
    echo "用法：$0 <要备份的目录>"
    exit 1
fi
if [ ! -d "$src_dir" ]; then
    echo "目录不存在：$src_dir"
    exit 2
fi

mkdir -p "$backup_dir"
tar -czf "$backup_dir/$(basename "$src_dir")_$(date +%Y%m%d_%H%M%S).tar.gz" "$src_dir"
echo "备份完成：$backup_dir"
```

几个要点：

- `set -e` 让命令出错时立刻退出，避免错误累积；
- `[ -z "$src_dir" ]` 判断参数为空，`[ ! -d ... ]` 判断目录不存在；
- `$(basename ...)` 和 `$(date +%Y%m%d_%H%M%S)` 是命令替换，生成唯一文件名。

```bash
$ ./backup.sh ~/linux-lab
备份完成：/home/miaoiyheng2023901716/backup
$ ls ~/backup
linux-lab_20261118_153012.tar.gz
```

## 四、用 Makefile 管理多文件编译

手写 `gcc` 命令编译三个文件很啰嗦，而且改一个文件就要全部重编。Makefile 用“目标 : 依赖”描述关系，`make` 只重新编译发生变化的部分：

```makefile
CC      = gcc
CFLAGS  = -Wall -O2
TARGET  = app
OBJS    = main.o hello.o

$(TARGET): $(OBJS)
	$(CC) -o $@ $^

%.o: %.c
	$(CC) $(CFLAGS) -c $<

clean:
	rm -f $(OBJS) $(TARGET)

.PHONY: clean
```

- `$@` 是目标名，`$^` 是所有依赖，`$<` 是第一个依赖；
- 命令行必须以 **Tab** 开头，用空格会报 `missing separator`；
- `.PHONY` 声明 `clean` 是伪目标，避免目录里恰好有同名文件时被跳过。

```bash
$ make
gcc -Wall -O2 -c -o main.o main.c
gcc -Wall -O2 -c -o hello.o hello.c
gcc -o app main.o hello.o
$ make clean
rm -f main.o hello.o app
```

## 小结

Shell 脚本适合“胶水”工作：批量重命名、定时备份、环境检查；Makefile 适合编译流程的增量管理。两者共同点是——把重复劳动写成可复用的规则，而不是每次手动敲一遍。
