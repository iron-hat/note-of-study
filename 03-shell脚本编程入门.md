---
title: "Shell 脚本编程入门：从 one2n 到 age_room"
date: 2026-11-25T20:00:00+08:00
draft: false
tags: ["Shell", "Bash", "脚本"]
categories: ["Linux基础", "实验总结"]
---

## 三种运行方式的区别

- `./one2n`：以子进程运行，需要 `chmod +x` 赋予可执行权限，由 shebang（`#!/bin/bash`）指定的解释器执行；
- `bash one2n`：显式指定 bash 在子进程中运行，**不需要**可执行权限；
- `source one2n`：在**当前** Shell 中运行，脚本里的变量、函数、cd 都会影响当前环境。

## 示例：one2n（计算 1+2+...+n）

```bash
#!/bin/bash
if [ $# -ne 1 ]; then
    echo "用法: one2n <n>    (n为大于0的整数)"
    exit 1
fi
n=$1
if ! [[ "$n" =~ ^[1-9][0-9]*$ ]]; then
    echo "错误: 请输入大于0的整数"; exit 1
fi
sum=0
for ((i=1; i<=n; i++)); do sum=$((sum+i)); done
echo "1+2+...+$n = $sum"
```

```bash
chmod +x one2n
./one2n 100      # 输出 1+2+...+100 = 5050
```

## 示例：age_room.sh（年龄分房，if/case）

```bash
#!/bin/bash
read -p "Input your age!  " age
if ! [[ "$age" =~ ^[0-9]+$ ]]; then
    echo "错误：请输入有效的数字！"; exit 1
fi
case $age in
    [2][0-9]) echo "Please go to room 101!" ;;
    [3][0-9]) echo "Please go to room 201!" ;;
    [4][0-9]) echo "Please go to room 301!" ;;
    *)        echo "Please wait at the door!" ;;
esac
```

注意：`[ ]` 两侧必须留空格，数值比较用 `-ge/-le` 而不是 `>/=`。

## 调试与好习惯

- `bash -x 脚本名`：逐行打印执行过程，是排错利器；
- 变量引用加双引号 `"$age"`，防止空格分词；
- 用 `tee -a 日志文件` 让信息同时上屏和写入日志（`-a` 表示追加）；
- 脚本开头做参数检查：`[ $# -eq 0 ] && { echo "用法: $0 ..."; exit 1; }`。
