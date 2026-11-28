---
title: "实验二：文件管理与 grep/sed/awk 文本过滤"
date: 2026-11-15T21:30:00+08:00
draft: false
categories: ["Linux"]
tags: ["Linux", "grep", "sed", "awk", "Vim", "正则表达式"]
summary: "从 mkdir、ln 到 Vim 的查找替换，再到 grep / sed / awk 三件套和管道组合，实验二把 Linux 文本处理的基本功过了一遍。"
ShowToc: true
---

## 一、文件管理

```bash
mkdir -p file_experiment/{dir1,dir2,dir3}
cd file_experiment
touch file1.txt file2.txt file3.log
echo "Hello Linux" > file1.txt

cp file1.txt dir1/
cp -r dir1 dir1_backup
mv file3.log dir3/error.log
mv *.txt dir1/
tree .
```

`tree` 的输出很直观：

```text
.
├── dir1
│   ├── file1.txt
│   └── file2.txt
├── dir1_backup
│   └── file1.txt
├── dir2
│   └── file2.txt
└── dir3
    └── error.log
```

## 二、硬链接与符号链接

```bash
ln file1.txt hard_link_file1
ln -s file1.txt soft_link_file1
ls -li
file hard_link_file1 soft_link_file1
```

`ls -li` 显示 `file1.txt` 和 `hard_link_file1` 的 inode 都是 `655684`、链接计数为 2；
而 `soft_link_file1` 的 inode 是 `655679`，权限位以 `l` 开头，后面跟着 `-> file1.txt`。
`file` 命令也把前者认成 `ASCII text`、后者认成 `symbolic link to file1.txt`。

> 硬链接是「同一份数据起第二个名字」，删掉其中一个数据还在；符号链接只是存了一个路径字符串，目标删了它就断了。

## 三、Vim 的查找与替换

```vim
" 普通模式下
:set nu              " 显示行号
/Geology             " 查找，n 下一个、N 上一个
:%s/male/Man/g       " 全文替换
:%s/feMan/female/g   " 把误替换的改回来
:wq                  " 保存退出
```

做 `:%s/male/Man/g` 的时候屏幕提示 `5 substitutions on 5 lines`，但数据里的 `female` 被改成了 `feMan` ——
因为替换是**按子串匹配**的，`male` 正好是 `female` 的后四个字母。解决办法有两个：

- 用词边界：`:%s/\<male\>/Man/g`
- 或者加 `c` 逐个确认：`:%s/male/Man/gc`

这件事让我养成了一个习惯：**改文件前先 `-i.bak` 或者先预览，改完一定要再看一眼结果。**

## 四、grep：找

```bash
grep ComputerScience student_scores.txt    # 按关键字查行
grep -i "geo" student_scores.txt           # 忽略大小写
grep -n female student_scores.txt          # 显示行号
grep -v Man student_scores.txt             # 反向匹配
grep -E "9[0-9]" student_scores.txt        # 扩展正则：90 分以上
grep -c Geology student_scores.txt         # 只输出匹配行数
grep -rn "ssh" /etc/ 2>/dev/null | head -5 # 递归检索配置目录
```

## 五、sed：改

```bash
sed 's/ComputerScience/CS/g' student_scores.txt       # 预览，不改文件
sed -i.bak 's/ComputerScience/CS/g' student_scores.txt # 直接改，同时留 .bak 备份
sed '3d' student_scores.txt                           # 删除第 3 行
sed -n '2,4p' student_scores.txt                      # 只打印 2~4 行
sed '/Geology/d' student_scores.txt                   # 删除包含 Geology 的行
```

`-i.bak` 很好用：改完 `ls -l student_scores.txt*` 会看到原文件 240 字节、改后 201 字节、备份 240 字节。

## 六、awk：算

```bash
awk '{print $1, $2}' student_scores.txt              # 取姓名和分数
awk '$2>80 {print $1, $2}' student_scores.txt        # 条件过滤
awk '{s+=$2} END {printf "Total=%.2f Average=%.2f\n", s, s/NR}' student_scores.txt
awk '{sum[$4]+=$2; count[$4]++} END {for(i in sum) printf "%s: n=%d, avg=%.2f\n", i, count[i], sum[i]/count[i]}' student_scores.txt
```

统计结果：总分 751.00、平均分 83.44；按专业分组是 CS 3 人平均 89.33、Geomatics 2 人平均 94.00、
Geology 2 人平均 80.00、Surveying 2 人平均 67.50。

## 七、管道组合

```bash
grep Man student_scores.txt | awk '{print $1, $2}'
cat student_scores.txt | sort -k2 -n | tail -3
awk '{print $4}' student_scores.txt | sort | uniq -c
grep -E "8[0-9]|9[0-9]" student_scores.txt > high_scores.txt
```

`uniq -c` 只能统计**相邻**重复行，所以前面必须先 `sort`。这条规则我一开始没注意，统计结果是散的。

## 八、小结

三个工具的分工可以用一句话记住：**grep 找、sed 改、awk 算**。
它们的输出都能接进管道，于是「筛选 → 取列 → 排序 → 统计 → 写文件」可以在一行里完成，
这也是 Linux 命令行最迷人的地方。
