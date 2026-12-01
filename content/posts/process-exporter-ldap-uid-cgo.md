---
title: "Grafana 里 UID 全是数字：一次 process-exporter 的 LDAP 用户名排障"
date: 2026-12-01T17:00:00+08:00
tags: ["process-exporter", "Prometheus", "LDAP", "SSSD", "CGO", "Go"]
categories: ["知识库"]
summary: "Grafana 进程面板上，本该显示用户名的 groupname 标签全是 1000009 这样的纯数字 UID。根因是 process-exporter 的官方二进制是 CGO_ENABLED=0 的静态编译，Go 的纯实现只读 /etc/passwd，走不到 NSS/SSSD 去解析 LDAP 用户。重新开 CGO 编译就好，但还踩了第二个坑：编译机 glibc 太新，二进制在 Ubuntu 20.04 上直接起不来。"
draft: false
---

## 现象：面板上的用户名变成了数字

一台接入了公司 LDAP 统一认证的 Ubuntu 服务器，Grafana 进程资源面板上的指标长这样：

```
namedprocess_namegroup_memory_bytes{groupname="ide:1000009:trae-server"} 123456
namedprocess_namegroup_memory_bytes{groupname="other:1000001"} 78901
```

`1000009`、`1000001` 是域账号的 UID，正常应该显示成 `ide:alice:trae-server`、`other:bob`。本地账号显示正常，只有 LDAP 账号是数字。

## 根因：静态编译的 Go 程序绕过了 NSS

这台机器的域账号由 SSSD 接管认证，通过系统 NSS（Name Service Switch）接口动态解析：

```bash
getent passwd 1000009
# alice:x:1000009:1000009:Alice:/home/alice:/bin/bash
```

`getent` 能查到，但 `/etc/passwd` 里并没有这一行——域账号从来不写本地 passwd 文件。

而机器上跑的 `/usr/local/bin/process-exporter` 是官方预编译二进制，默认 `CGO_ENABLED=0` 静态编译。Go 的 `os/user` 包有两套实现：

- **CGO 开启时**：调 libc 的 `getpwuid` / `getpwnam`，走 NSS → `libnss_sss.so` → SSSD → LDAP，域账号能解析。
- **CGO 关闭时**：纯 Go 实现，只直接读 `/etc/passwd` 和 `/etc/group`，根本不调 NSS。域账号查不到，就回退显示原始 UID。

一句话：**静态二进制和 NSS 是互斥的**。NSS 的本质是 glibc 在运行时 `dlopen` 加载 `libnss_*.so` 模块，静态链接的程序没有这个能力。

确认方法很直接：

```bash
ldd /usr/local/bin/process-exporter
# not a dynamic executable
```

## 修复：开 CGO 重新编译

```bash
git clone --branch v0.8.7 https://github.com/ncabatoff/process-exporter.git
cd process-exporter
CGO_ENABLED=1 go build -o process-exporter ./cmd/process-exporter
ldd process-exporter
# libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6
```

替换部署、重启服务后验收：

```bash
curl -s http://localhost:9256/metrics | grep namedprocess_namegroup
# groupname="ide:alice:trae-server"，用户名回来了
```

注意一个细节：这个仓库的 `Makefile` 里 `build` 目标写死了 `CGO_ENABLED=0` 和 `-tags netgo`，直接跑 `make build` 会把 CGO 又关回去。按上面这样直接 `go build`，或者改 Makefile 再编。

## 第二个坑：编译机 glibc 太新

第一版编完在目标机上直接起不来：

```
process-exporter: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.34' not found
```

编译机是 glibc 2.39，编出的动态二进制要求 `GLIBC_2.34`；目标机是 Ubuntu 20.04，glibc 只有 2.31。CGO 二进制会把编译机的 glibc 版本要求带过去，**新机编、老机跑，必然翻车**。

当时手头没有 Docker，也没有现成的 20.04 编译环境，最后用 Zig 解决：Zig 自带了多个版本 glibc 的头文件，可以指定目标 glibc 版本交叉编译：

```bash
CGO_ENABLED=1 CC="zig cc -target x86_64-linux-gnu.2.31" go build -o process-exporter .
```

验证新二进制的要求：

```bash
readelf --version-info process-exporter | grep -oE 'GLIBC_[0-9.]+' | sort -Vu | tail -2
# GLIBC_2.2.5
# GLIBC_2.3.2
```

最高只要 `GLIBC_2.3.2`，在 20.04 上顺利启动，用户名也正常显示了。

## 经验总结

1. **凡是依赖 NSS 解析用户、组信息的场景，Go 程序必须开 CGO 编译**，静态二进制天生看不到 LDAP/AD 域账号。
2. `ldd` 输出 `not a dynamic executable` 就是静态编译的铁证，排障时先看这个。
3. CGO 二进制有 glibc 版本下限：**在比目标机更新的系统上编译，大概率在目标机上跑不起来**。要么在同版本或更老的系统上编，要么用 Zig 指定目标 glibc 版本。
4. 替换系统服务前先备份原二进制，起不来能立刻回滚——这次就用上了。
