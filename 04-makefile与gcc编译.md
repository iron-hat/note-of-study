---
title: "gcc 编译四步曲与 Makefile 实践"
date: 2026-11-28T18:00:00+08:00
draft: false
tags: ["gcc", "Makefile", "C语言"]
categories: ["Linux基础", "实验总结"]
---

## gcc 编译的四个步骤

用 gcc 把 C 程序编译成 ELF 可执行文件要经过四步：

1. **预处理**（`gcc -E`）：处理 `#include` 和 `#define` 宏展开，生成 `.i`；
2. **编译**（`gcc -S`）：生成汇编代码 `.s`；
3. **汇编**（`gcc -c`）：生成目标文件 `.o`；
4. **链接**（`gcc`/`ld`）：把目标文件和库文件链接成可执行文件。

```bash
gcc -E main.c -o main.i
gcc -S main.i -o main.s
gcc -c main.s -o main.o
gcc main.o -o main        # 一步到位：gcc main.c -o main
```

**静态库（.a）**在链接时把库代码复制进可执行文件，运行时无依赖但体积大；**动态库（.so）**运行时由动态链接器加载，可共享、升级方便，但必须保证运行环境有对应库。

## Makefile 基础

make 根据 Makefile 中的"目标: 依赖 + 命令"规则自动构建，**只重新编译发生变化的文件**：

```makefile
CC = gcc
CFLAGS = -Wall -g -O2
TARGET = hello
OBJS = main.o hello.o

all: $(TARGET)
$(TARGET): $(OBJS)
	$(CC) $(CFLAGS) -o $@ $^
%.o: %.c hello.h
	$(CC) $(CFLAGS) -c $< -o $@
clean:
	rm -f $(TARGET) $(OBJS)
.PHONY: all clean
```

常用自动变量：`$@` 目标名、`$<` 第一个依赖、`$^` 所有依赖。**命令行必须以 Tab 开头**，否则报 `missing separator`；`clean`、`all` 这类不产生文件的目标要声明为 `.PHONY`。

```bash
make        # 编译
make clean  # 清理
```

除了 make，常用的构建工具还有 CMake、Ninja、Meson、GNU Autotools 等。

## 总结

Makefile 把繁琐的编译命令集中管理，配合增量编译大大提高效率，是以后编译大型 C/C++ 项目的基本功。
