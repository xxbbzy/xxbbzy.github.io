---
title: "用 Zig 给老 glibc 交叉编译 CGO 程序：不用 Docker 也能打老版本包"
date: 2026-12-01T17:00:00+08:00
tags: ["Zig", "CGO", "Go", "交叉编译", "glibc"]
categories: ["知识库"]
summary: "CGO 程序在 glibc 2.39 的机器上编出来，到 glibc 2.31 的 Ubuntu 20.04 上就起不来。手头没有 Docker 和老系统时，Zig 是最轻的解法：一行 CC 参数指定目标 glibc 版本，编出的二进制最高只要求 GLIBC 2.3.2。"
draft: false
---

## 问题：新机器编的 CGO 程序，老机器跑不起来

动态链接的 CGO 程序会把编译机的 glibc 版本要求带进二进制。编译机 glibc 2.39，编出的东西可能要求 `GLIBC_2.34`；目标机是 Ubuntu 20.04（glibc 2.31），启动就报错：

```
/usr/local/bin/process-exporter: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.34' not found
```

常规解法是去目标版本系统上编译：Docker 里拉一个 `ubuntu:20.04` 镜像，或者准备一台老系统编译机。但如果手头既没有 Docker，也没有老系统呢？

## 解法：Zig 当 C 编译器

Zig 自带了多个版本 glibc 的头文件和链接支持，可以直接指定目标 glibc 版本做交叉编译。装一个 Zig（单文件解压即用，不用安装），然后把它当作 Go 的 C 编译器：

```bash
# 下载解压即用
curl -fsSL -o zig.tar.xz https://ziglang.org/download/0.15.2/zig-x86_64-linux-0.15.2.tar.xz
tar -xf zig.tar.xz

# 关键：CC 指向 zig cc，并指定目标 glibc 2.31
CGO_ENABLED=1 CC="/path/to/zig cc -target x86_64-linux-gnu.2.31" \
  go build -o process-exporter ./cmd/process-exporter
```

就这一行，没有容器、没有虚拟机、不用另外装旧版系统。

## 验证：要求降到了 GLIBC 2.3.2

```bash
ldd process-exporter
# libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6
# libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0
# libresolv.so.2 => /lib/x86_64-linux-gnu/libresolv.so.2

readelf --version-info process-exporter | grep -oE 'GLIBC_[0-9.]+' | sort -Vu | tail -3
# GLIBC_2.2.5
# GLIBC_2.3.2
```

最高只要求 `GLIBC_2.3.2`，远低于目标机的 2.31。拷到 Ubuntu 20.04 上正常启动，CGO 的 NSS 解析能力也保留着——动态链接没丢，只是链接目标变老了。

顺带一提，`file` 命令会显示这个二进制是动态链接的，`ldd` 能看到 `libc.so.6`、`libpthread.so.0`、`libresolv.so.2`，说明 CGO 确实生效了。

## 为什么 Zig 能做到

Zig 的工具链内置了 libc 的头文件和符号表，覆盖从很老到很新的多个 glibc 版本。`-target x86_64-linux-gnu.2.31` 就是告诉它：按 glibc 2.31 的符号集来编译链接。程序只会用到 2.31 及更早的符号，自然能在 2.31 的系统上跑。

同理，目标机如果是 Ubuntu 22.04（glibc 2.35），就把 target 改成 `x86_64-linux-gnu.2.35`；目标是 CentOS 7（glibc 2.17）就改成 `2.17`。一个 Zig 能覆盖所有这些目标。

## 和其它方案的对比

| 方案 | 优点 | 缺点 |
|---|---|---|
| Docker 老镜像里编译 | 最正统，和目标环境完全一致 | 需要 Docker |
| 老系统编译机 | 最稳妥 | 需要维护一台老机器 |
| Zig 指定 glibc 版本 | 无需容器和额外机器，一个命令 | 需要下载 Zig；极少数 C 库边界行为可能和原生编译有细微差异 |
| 静态编译 | 到处能跑 | 失去 NSS 等 CGO 能力，不适用 |

## 注意事项

- Zig 版本更新较快，下载链接里的版本号按官网当期稳定版替换，本文用的是 0.15.2。
- 这个方法只解决 glibc 版本问题；如果程序依赖目标机上特有的系统库路径，仍需另行处理。
- 编完务必用 `readelf --version-info` 核对最高 GLIBC 要求，再部署，别只看 `ldd`。
- 构建环境本身如果是易失的（比如云端临时虚拟机），把 Go 和 Zig 装到持久目录里，免得下次部署换环境又要重装。
