---
title: "Shell 脚本与 Makefile 编译实践"
date: 2026-11-18
draft: false
author: "缪以恒"
categories: ["编程实践"]
tags: ["Shell", "Makefile", "gcc", "脚本"]
summary: "两个 Shell 脚本示例（条件判断、目录备份）与 Makefile 管理 C 语言多文件编译的实验记录，说明变量、位置参数、分支结构以及 make 的依赖规则、自动变量和伪目标写法。"
ShowToc: true
TocOpen: false
---

## 一、Shell 脚本基础

脚本首行 `#!/bin/bash` 指定解释器，保存后用 `chmod +x` 添加执行权限再运行。变量赋值时等号两侧不能有空格，引用变量时在名称前加 `$`：

```bash
#!/bin/bash
name="缪以恒"
echo "你好，$name"
```

位置参数 `$1`、`$2` 表示调用脚本时传入的参数，`$#` 为参数个数，`$?` 为上一条命令的退出状态码。这些变量常用于参数校验与错误处理。

## 二、条件判断示例：年龄判断

需求：读入年龄，小于 18 输出“未成年人”，18 到 60 输出“成年人”，大于 60 输出“老年人”。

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

`[` 与 `]` 内侧必须保留空格。数值比较使用 `-lt`、`-le`、`-gt`、`-eq`，字符串比较使用 `=` 与 `!=`。若输入内容不是数字，`-lt` 会报参数错误，可先用正则表达式校验：

```bash
if ! [[ "$age" =~ ^[0-9]+$ ]]; then
    echo "请输入数字！"
    exit 1
fi
```

## 三、参数检查示例：目录备份

需求：把指定目录打包为 `tar.gz` 存入 `~/backup`，文件名包含时间戳。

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

脚本中几个要点：

- `set -e` 使命令返回非零状态时立即退出，避免错误被后续命令掩盖；
- `[ -z "$src_dir" ]` 判断参数是否为空，`[ ! -d ... ]` 判断目录是否存在；
- `$(basename ...)` 与 `$(date +%Y%m%d_%H%M%S)` 为命令替换，用于生成不重复的文件名。

```bash
$ ./backup.sh ~/linux-lab
备份完成：/home/miaoiyheng2023901716/backup
$ ls ~/backup
linux-lab_20261118_153012.tar.gz
```

## 四、用 Makefile 管理多文件编译

多个源文件逐个执行 `gcc` 命令时，每次修改都要重新编译全部文件。Makefile 以“目标 : 依赖”的形式描述文件之间的关系，`make` 只重新构建发生变化的部分：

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

- `$@` 表示目标名，`$^` 表示全部依赖，`$<` 表示第一个依赖；
- 命令行必须以 Tab 开头，使用空格会报 `missing separator`；
- `.PHONY` 声明 `clean` 为伪目标，避免目录中存在同名文件时规则被跳过。

```bash
$ make
gcc -Wall -O2 -c -o main.o main.c
gcc -Wall -O2 -c -o hello.o hello.c
gcc -o app main.o hello.o
$ make clean
rm -f main.o hello.o app
```

## 小结

Shell 脚本适合完成批量重命名、定时备份、环境检查等重复性任务；Makefile 适合管理编译流程中的增量构建。两者的共同点是把重复操作写成可复用的规则文件，减少手工执行命令的次数。
