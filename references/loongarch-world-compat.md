# LoongArch 新旧世界兼容

LoongArch 存在两套互不兼容的用户态 ABI：**旧世界**（old world）和**新世界**（new world）。
在 `loong64` 上打包或排查玲珑应用前，先确认输入属于哪个世界，再选对应的打包流程：

- 新世界 → [新世界应用打包](loongarch-newworld-packaging.md)
- 旧世界 → [旧世界应用打包](loongarch-oldworld-packaging.md)

## 两个世界

| | 旧世界 | 新世界 |
|---|---|---|
| 来源 | Loongson 早期以二进制发布的商业生态（UOS、麒麟、Loongnix） | 上游开源生态（deepin 25 及以后、AOSC、Debian） |
| glibc | 2.28（厂商移植版） | 2.36 及以上（上游） |
| 内核头 `_NSIG` | 128 | 64 |
| glibc 基线符号版本 | `GLIBC_2.27` | `GLIBC_2.36` |
| ELF 解释器 | `/lib64/ld.so.1` | `/lib64/ld-linux-loongarch-lp64d.so.1` |
| 玲珑 base | `org.deepin.foundation/20.0.0` | `org.deepin.base/25.2.x` |
| 玲珑 runtime | `org.deepin.Runtime/20.0.0` | `org.deepin.runtime.dtk`、`org.deepin.runtime.webengine` |

只有厂商未重新编译的闭源软件停留在旧世界（微信、QQ、WPS 的龙芯版本等）。
同一进程里不能混用两个世界的库，结构体布局不同，混用会崩溃。

## 判别方法

对二进制或 deb 里的可执行文件：

```bash
file /path/to/binary
```

| 输出含 | 世界 |
|---|---|
| `interpreter /lib64/ld.so.1`、`for GNU/Linux 4.15.0` | 旧世界 |
| `interpreter /lib64/ld-linux-loongarch-lp64d.so.1`、`for GNU/Linux 5.19.0` | 新世界 |

也可以看符号版本依赖：

```bash
readelf -W --version-info /path/to/binary | grep -oE 'GLIBC_2\.[0-9]+' | sort -V -u
```

要求 `GLIBC_2.27` / `GLIBC_2.28` 的是旧世界；要求 `GLIBC_2.36` 及以上的是新世界。

## 旧世界应用在新世界系统上无法启动

### 症状

```
[ERROR:signals.cc(147)] sigaction 6: Invalid argument (22)
[ERROR:signals.cc(147)] sigaction 7: Invalid argument (22)
...
Error -1: cli run: run command failed: /usr/bin/ll-box ... retval=34048
```

- 报错里的源文件名随应用而变（`signals.cc`、`scoped_ptrace_attach.cc`、`trap.cc` 都是 Chromium/Crashpad 的文件），
  不要据此怀疑 `ll-box`
- `retval >> 8` 是退出码：`34048 >> 8 = 133`（128 + SIGTRAP），`35584 >> 8 = 139`（128 + SIGSEGV）

### 根因

新世界内核对信号相关的系统调用（`rt_sigaction`、`rt_sigprocmask` 等）检查 `sigsetsize`。
旧世界 glibc 传 16，新世界内核只接受 8，于是返回 `EINVAL`。

### 解决

在**宿主机**上安装内核模块，不需要修改玲珑包，也不需要运行时配置：

```bash
sudo apt install liblol-dkms -y
sudo modprobe la_ow_syscall
```

`la_ow_syscall` 让内核同时接受新旧世界两套系统调用 ABI，旧世界应用可以在玲珑沙箱内按原有方式运行。

- `modprobe` 立即生效；包里带 `modules-load.d` 配置，重启后自动加载
- 模块随内核编译（DKMS），内核升级后自动重新编译；若升级后缺失，重新执行上面的命令
- deepin `crimson/main` 仓库已包含该包

验证：

```bash
lsmod | grep la_ow_syscall
```

## 排查原则

**先确认模块已加载，再做其它排查。**

```bash
lsmod | grep la_ow_syscall || echo "未加载: sudo modprobe la_ow_syscall"
```

模块未加载时会出现一连串看似无关的崩溃（SIGTRAP、SIGSEGV、`Failed to configure SIGSYS handler`、
子进程反复重启等），沿着这些现象去查会得出错误结论。

兼容问题不要在包这一侧解决，以下做法都无效：

| 做法 | 为什么不行 |
|---|---|
| 把旧世界应用重新打包到 `org.deepin.base` | 旧世界二进制要求 `GLIBC_2.27`，新世界 glibc 不提供，动态链接阶段就失败 |
| 把 liblol 的 glibc 注入沙箱或做成 extension | liblol 的 glibc 会与 base 的旧世界库（glib、fontconfig 等）混用而崩溃 |
