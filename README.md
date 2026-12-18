# grub4dos

![GitHub](https://img.shields.io/github/license/chenall/grub4dos?style=flat-square) ![GitHub Release Date](https://img.shields.io/github/release-date/chenall/grub4dos?style=flat-square) ![GitHub all releases](https://img.shields.io/github/downloads/chenall/grub4dos/total?style=flat-square)

多功能启动引导管理器

## lowmem 分支（本 fork）

本分支在 0.4.6a 的基础上，把几处写死在 8 MB 以上的内存缓冲区挪到了 8 MB 以下，让 grub4dos 能在只有 8 MB 内存的老机器（386/486）上运行。原版在这类机器上会停在 `A20 Debug: ... done!` 之后不动。

| 区域 | 原版 | lowmem |
|---|---|---|
| insmod 模块区（`GRUB_MOD_ADDR`） | 15 MB | 4 MB |
| 外部命令区 / printf 缓冲（`SYSTEM_RESERVED_MEMORY`） | 32 MB | 5 MB |
| 内存分配表（`mem_alloc_array`） | 8–10 MB | 5.75–6 MB |
| 堆（`MALLOC_ADDR_START`） | 128 MB 起，无上限 | 6 MB 起，到实测内存顶端为止 |

### 测试环境

86Box：ASUS VL/I-486SV2GX4，486DX2-66，8 MB 内存，ISA IDE + ATAPI 光驱。BIOS 不支持光盘引导，用 grub4dos 软盘引导光盘成功。

光驱引导的菜单示例（注意 0.4.6a 中 `(cd0)` 指 BIOS 报告的光驱，`cdrom --init` 找到的 ATAPI 光驱从 `0xC0` 开始编号）：

```
title Boot from ATAPI CD-ROM
cdrom --init
map --hook
chainloader (0xC0)
boot
```

### 编译

386/486 上运行时，必须指定 `-march=i386`，否则新版 gcc 默认生成 i686 指令（如 `cmov`），486 上会卡死：

```
CC="gcc -m32 -march=i386" sh ./build
```

在 Ubuntu 22.04（gcc 11 + gcc-multilib）上编译通过。

### 限制

- **最低内存约 7–8 MB**（只在 8 MB 上测过）。4 MB 以下被 grub4dos 核心占用，4 MB 的机器仍会卡住。
- **不能直接引导 Linux 内核**（`kernel` / `initrd`）：加载内核的临时区（`LINUX_TMP_MEMORY`，38 MB）没有挪动。请链式引导光盘或磁盘，由它们自己的引导程序加载内核。
- **堆只有约 2 MB**（6–8 MB）：图形模式、背景图片、Unicode 字体、大文件处理等需要大块内存的操作可能报 "won't fit"。
- **`map --mem`**：软盘镜像可能还行，光盘 ISO 放不下；不加 `--mem` 的直接映射不受影响。
- **外部命令**：加载区从 5 MB 开始，超过约 512 KB 的程序可能覆盖 5.5 MB 处的 8×16 字体。
- 除光盘链式引导外，上述各项均为根据代码推断，未逐一实测。


## 下载

http://grub4dos.chenall.net/

https://github.com/chenall/grub4dos/releases

## 分支

- [0.4.6a (Legacy BIOS)](https://github.com/chenall/grub4dos/tree/0.4.6a) [更新日志](https://github.com/chenall/grub4dos/blob/0.4.6a/ChangeLog_chenall.txt)
- [0.4.5c (Legacy_BIOS)](https://github.com/chenall/grub4dos/tree/master) [更新日志](https://github.com/chenall/grub4dos/blob/master/ChangeLog_GRUB4DOS.txt)
- [efi (i386-efi/x86_64-efi)](https://github.com/chenall/grub4dos/tree/efi) [更新日志](https://github.com/chenall/grub4dos/blob/efi/ChangeLog_UEFI.txt)

## 外部命令及工具

- [grubutils](https://github.com/chenall/grubutils) grub4dos/grub4efi 外部命令
- [mkimage](https://github.com/grub4dos/mkimage) grub4efi 启动文件生成工具
- [ntloader](https://github.com/grub4dos/ntloader) 启动 Windows WIM/VHD
- [grub4dos-build](https://github.com/chenall/grub4dos-build) grub4dos 编译脚本

## 论坛 / BUG 反馈

- [无忧启动](http://bbs.c3.wuyou.net/forum.php?mod=forumdisplay&fid=60) (Simplified Chinese)
- [GitHub Issues](https://github.com/chenall/grub4dos/issues)

