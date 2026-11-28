---
title: "实验一：Linux 安装与基本命令练习"
date: 2026-11-10T20:00:00+08:00
draft: false
categories: ["Linux"]
tags: ["Linux", "VirtualBox", "SSH", "虚拟机"]
summary: "在 VirtualBox 里装两台 Ubuntu，配好仅主机网络，再用 SSH 从 node1 连到 node2 —— 实验一的操作记录与踩坑。"
cover:
  image: ""
ShowToc: true
---

## 一、环境

- 宿主机：Windows 11，Oracle VirtualBox 7.2.16
- 客户机：Ubuntu 20.04.6 LTS（内核 5.15.0-139-generic）
- 两台机器：node1 `192.168.56.101`、node2 `192.168.56.102`，网卡 1 走 NAT 上网，网卡 2 用「仅主机」互访

虚拟机配置：内存 3078 MB、2 个虚拟 CPU、40 GB 的 SATA 虚拟硬盘，安装时选「清除整个磁盘并安装 Ubuntu」，
自动分区得到 `/dev/sda1`（挂 `/`，13 GB）、`/dev/sda5`（swap，1.9 GB）、`/dev/sda6`（挂 `/home`，24.3 GB）。

## 二、验证安装

```bash
lsb_release -a
uname -a
lsblk
df -h /
```

`uname -a` 输出里的主机名已经是 `node1`，说明安装和改名都生效了。

## 三、基本命令

```bash
pwd          # 当前目录
cd /etc      # 切到系统配置目录
ls -l        # 详细信息
ls -la       # 连同隐藏文件
cd ~         # 回主目录
```

一个常用的观察：`ls -l` 只显示普通文件，`.bashrc`、`.config` 这类以「.」开头的隐藏文件要加 `-a` 才看得到。

## 四、网络与 SSH

网卡地址确认：

```bash
ip addr show
hostname -I
ping -c 4 www.baidu.com
systemctl status ssh --no-pager -l
```

第一次从 node1 连 node2：

```bash
ssh clr2024900462@192.168.56.102
```

会提示 `The authenticity of host ... can't be established`，输入 `yes` 接受指纹，再输入对端口令即可。
登录后提示符变成 `clr2024900462@node2`，用 `hostname`、`uname -a` 验证确实在对端，`exit` 退出。

免密登录：

```bash
ssh-keygen -t rsa -b 2048      # 三次回车，口令留空
ssh-copy-id clr2024900462@192.168.56.102
ssh clr2024900462@192.168.56.102 'hostname; whoami; date'
```

## 五、踩过的坑

1. **两台机器 ping 不通**：客户机里 `ip addr` 明明有 `192.168.56.101`，但宿主机和另一台都 ping 不到。
   原因是「仅主机」网卡绑定到了 `VirtualBox Host-Only Ethernet Adapter #2`（网段 `192.168.104.0/24`），
   和客户机静态地址不在一个网段。在虚拟机设置的「网络 → 网卡 2」里改选 `VirtualBox Host-Only Ethernet Adapter`
   后恢复正常。
2. **克隆后要重新生成 MAC**：否则同一网段里会出现 MAC 冲突，网络时通时不通。
3. **克隆后主机名和 IP 要改**：`hostnamectl set-hostname node2`，再改 netplan 里的静态地址为 `.102`。

## 六、小结

实验一让我把「虚拟机 → 系统 → 网络 → 远程登录」这条链路走通了。最有价值的不是命令本身，
而是那次网络排查：先看链路（网卡是否 UP）、再看地址（是否同网段）、最后看服务（sshd 是否在跑），
这个顺序后来在实验三里排查 SSH 问题又用上了。
