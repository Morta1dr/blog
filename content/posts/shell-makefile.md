---
title: "实验三：Shell 脚本与 Makefile 实践"
date: 2026-11-20T19:00:00+08:00
draft: false
categories: ["Linux"]
tags: ["Shell", "Makefile", "gcc", "bash"]
summary: "写两个 Bash 脚本（按年龄分房、带时间戳的备份与日志），再用 bash -x 调试，最后用 Makefile 管理 C 程序的编译流程。"
ShowToc: true
---

## 一、脚本一：age_room.sh

脚本做的事很简单：读一个年龄，判断落在哪个区间，输出对应的房间号。

```bash
#!/bin/bash
clear
echo "====================================="
echo "      欢迎使用年龄分房系统"
echo "====================================="
read -p "Input your age！ " age

# 判断年龄是否为正整数
if ! [[ "$age" =~ ^[0-9]+$ ]]; then
    echo "错误：请输入有效的数字！"
    exit 1
fi

if [ "$age" -ge 20 ] && [ "$age" -le 29 ]; then
    echo "Please go to room 101！"
elif [ "$age" -ge 30 ] && [ "$age" -le 39 ]; then
    echo "Please go to room 201！"
else
    echo "Please wait at the door！"
fi
```

测试结果（25 → 101、35 → 201、55 → 401、70 → 门口等待、`abc` → 提示输入无效）：

| 输入 | 输出 |
| --- | --- |
| 25 | Please go to room 101！ |
| 35 | Please go to room 201！ |
| 55 | Please go to room 401！ |
| 70 | Please wait at the door！ |
| abc | 错误：请输入有效的数字！ |

几个容易错的地方：

1. `[` 和 `]` 两侧必须有空格，数值比较要用 `-ge`/`-le` 而不是 `>`/`<`；
2. 变量引用一定加双引号（`"$age"`），否则空值会让 `[` 报 `unary operator expected`；
3. 用正则 `^[0-9]+$` 先挡掉非数字输入，否则 `abc -ge 20` 会直接报错。

## 二、脚本二：test2_backup.sh

```bash
#!/bin/bash
LOG_DIR="./backup_logs"
mkdir -p "$LOG_DIR"
TS=$(date +"%Y-%m-%d-%H-%M-%S")
LOG_FILE="$LOG_DIR/$TS.log"

echo "Backup Process Begins" | tee -a "$LOG_FILE"

for item in "$@"; do
    if [ -e "$item" ]; then
        cp -r "$item" "${item}.bak.$TS"
        echo "$TS  SUCCESS in backup file/directory($item)" | tee -a "$LOG_FILE"
    else
        echo "$TS  FAILED: $item not found" | tee -a "$LOG_FILE"
    fi
done

echo "Backup Process Ends" | tee -a "$LOG_FILE"
```

运行：

```bash
chmod +x test2_backup.sh
mkdir -p test_dir && touch file2.c
./test2_backup.sh test_dir file2.c
ls -la | grep bak
cat backup_logs/*.log
```

输出里每行都带时间戳，`tee -a` 让同一句话既出现在屏幕、又追加进日志。
备份文件名是 `test_dir.bak.2026-11-28-15-46-48` 这种带时间戳的形式，多次运行不会互相覆盖。

## 三、调试：bash -x

```bash
bash -x age_room.sh
```

每一行执行前会以 `+` 开头打印出来，变量展开后的值也一并显示。
输入 35 时能清楚看到 `[ "$age" -ge 30 ]`、`[ "$age" -le 39 ]` 两个判断依次通过，
最后进入 room 201 的分支。比在脚本里到处插 `echo` 高效得多。

## 四、Makefile

三个 C 文件：`main.c` 调用 `print_hello()`，`hello.c` 实现它，`hello.h` 做声明和头文件保护。
增强版 Makefile 用变量管理编译参数：

```make
CC = gcc
CFLAGS = -Wall -g -O2
LDFLAGS = -lm
TARGET = hello
SRCS = main.c hello.c
OBJS = $(SRCS:.c=.o)
DEPS = hello.h

all: $(TARGET)

$(TARGET): $(OBJS)
	@echo "  开始链接 $(TARGET) (版本 $(VERSION))"
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)

%.o: %.c $(DEPS)
	$(CC) $(CFLAGS) -c $< -o $@

run: $(TARGET)
	./$(TARGET)

clean:
	rm -f $(TARGET) $(OBJS)

.PHONY: all run clean distclean depends help
```

跑一遍：

```bash
make help      # 打印可用目标
make all       # 编译 main.c、hello.c 并链接
make run       # 编译并运行
make depends   # 查看变量展开后的源文件/目标文件/依赖
make clean     # 清理 .o 和可执行文件
```

`make all` 的实际输出：

```text
编译 main.c ...
gcc -Wall -g -O2 -c main.c -o main.o
编译 hello.c ...
gcc -Wall -g -O2 -c hello.c -o hello.o
=========================================
  开始链接 hello (版本 1.0)
=========================================
gcc -Wall -g -O2 -o hello main.o hello.o -lm
```

## 五、踩过的坑

1. **Makefile 的命令行必须用 Tab 缩进**，用空格会报 `*** missing separator`；
2. **`$(SRCS:.c=.o)` 是替换引用**，比手写 `OBJS = main.o hello.o` 更省事，加源文件时只改 `SRCS`；
3. **`$@`、`$^`、`$<` 分别是目标、全部依赖、第一个依赖**，配合 `%.o: %.c` 模式规则就不用为每个文件写一条规则；
4. **伪目标要写 `.PHONY`**，否则目录里恰好有个 `clean` 文件时，`make clean` 会认为「已是最新」而不执行。

## 六、小结

脚本适合把重复的命令流程固化，Makefile 适合管理有依赖关系的构建。
两者结合起来，就是 Linux 下最基础也最实用的自动化。
写脚本时我现在会先加参数检查和日志，再用 `bash -x` 跑一遍，出错时能少走很多弯路。
