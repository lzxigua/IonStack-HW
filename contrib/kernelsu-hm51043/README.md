# KernelSU on HarmonyOS 5.10.43 (kirin990 / TAS-AN00)

Getting upstream KernelSU to **build and load** on Huawei's HarmonyOS 4.2
kernel for the Mate 30 5G.

**Status: the module loads and reaches `initstate=live`.**

```
$ insmod /data/local/tmp/kernelsu.ko klv=0xffffffdc6eabe100
rc=0
$ cat /proc/modules | grep kernelsu
kernelsu 155648 0 - Live 0xffffffdc37fef000 (OE)
$ cat /sys/module/kernelsu/initstate
live
```

Not yet working: the manager cannot talk to the module, because KernelSU's
supercall FD is installed exclusively from a reboot kprobe and this kernel has
`CONFIG_KPROBES` disabled. That is a separate problem from the symbol work and
is **not** covered here.

## Files

| file | what |
|---|---|
| `kernel-side.patch` | diff of `drivers/kernelsu/` against upstream `KernelSU/kernel/` |
| `headers-side.patch` | diff of the five kernel headers that had to be touched |

Neither contains Huawei code; Huawei's kernel source drop (~2.4 GB, GPL-2.0)
is fetched separately from Huawei's open-source site.

## Environment

| item | value |
|---|---|
| source drop | `TAS-AL00_HarmonyOS4.2.0_Opensource` (`kernel/` is **5.10.43**) |
| device | TAS-AN00 (Mate 30 5G), HarmonyOS 4.2.0.136, kirin990 |
| device kernel | `5.10.43-qgki`, `CONFIG_ARM64_VA_BITS=39` |
| toolchain | NDK r29 clang 21 (the factory `clang-r416183b1` is **not** required) |
| `.config` | device's own `/proc/config.gz` (2352 entries) |

## Build

```bash
SRC=<path>/TAS-AL00_HarmonyOS4.2.0_Opensource
cd $SRC/kernel
cp <device>/proc/config.gz -dc > .config

make ARCH=arm64 O=../out LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-android- olddefconfig
make ARCH=arm64 O=../out LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-android- modules_prepare -j$(nproc)
make ARCH=arm64 O=../out LLVM=1 LLVM_IAS=1 CROSS_COMPILE=aarch64-linux-android- security/selinux/ -j$(nproc)   # flask.h

M=$SRC/kernel/drivers/kernelsu
make -C $SRC/out M=$M src=$M ARCH=arm64 LLVM=1 LLVM_IAS=1 \
     CROSS_COMPILE=aarch64-linux-android- modules -j$(nproc)
```

Host packages needed: `bison flex libssl-dev`, plus `libssl-dev` for
`scripts/sign-file` even when not signing.

### Two build config changes that matter

**Turn LTO off.** With `CONFIG_LTO_CLANG_FULL=y` the global optimiser
re-materialises references that the source no longer makes; `init_mm` and
`selinux_state` came back purely through LTO. `CONFIG_LTO_NONE=y` removes them.

**`CONFIG_KSU=m`, not `=y`.** `=y` builds it into the kernel image and
produces no `.ko`.

The source `Makefile` hardcodes
`CLANG_PREBUILTS_PATH = $(srctree)/../../prebuilts/clang/host/linux-x86/clang-r416183b1/`.
Because `srctree` is `kernel/`, `../../` resolves **outside** the source
directory (e.g. `/home/user/prebuilts/...`). Create that path or override the
variable.

`Module.symvers` is **not** required: the image has no `__crc_*` symbols and no
`__versions` section, and `check_version` starts with `cbz x2, <skip>` — the
per-symbol CRC comparison never runs.

## The four problems, in the order they bite

### 1. `depends on KPROBES` in Kconfig

Removed. The core hooks do not need it:

- syscall hooking uses `sys_enter` **tracepoints**
  (`CONFIG_HAVE_SYSCALL_TRACEPOINTS=y` on this kernel);
- LSM hooking walks `security_hook_heads` and rewrites function pointers in
  place, never calling `security_add_hooks()` (which is `__init` anyway).

Only two optional features want kprobes, now behind `#ifdef CONFIG_KPROBES`:

| file | feature | without it |
|---|---|---|
| `supercall/supercall.c` | reboot hook = the only `ksu_install_fd()` caller | no supercall FD |
| `runtime/ksud_integration.c` | `input_event` hook (volume keys) | no key trigger |

**The first one is why the manager still sees nothing.**

### 2. `ebitmap_init()` takes two arguments

HarmonyOS adds a `protectable` flag (HKIP hardening); upstream 5.10 has the
one-argument form. `sepolicy.c` passes `false` for the permissive bitmap.

### 3. 61 symbols exist but carry no `__ksymtab` entry

`insmod` fails with `Unknown symbol X (err -2)` for every one of them. They are
all present in `kallsyms`, so the address is knowable at runtime.

Solution: `selinux/symshim.[ch]`. The loader passes **one** address —

```
insmod kernelsu.ko klv=<kallsyms_lookup_name>
```

— and everything else is resolved into `ksu_p_<name>` and called as
`KSU_P(name)(...)`. Same approach as the P50 Pro port's KSUFIX.

Getting `kallsyms_lookup_name` on the device: `kptr_restrict=2` hides it even
from uid 0, so either `echo 1 > /proc/sys/kernel/kptr_restrict` as root, or have
the exploit chain write the resolved address out.

Data symbols get accessor helpers instead of pointers:
`ksu_selinux_state()`, `ksu_selinux_blob_sizes()`, `ksu_mntns_operations()`.

### 4. The `static inline` problem — this is the hard one

`security/selinux/ss/context.h` has:

```c
static inline void mls_context_destroy(struct context *c)
{
    ebitmap_destroy(&c->range.level[0].cat);   /* not exported */
    ebitmap_destroy(&c->range.level[1].cat);
}
```

Those bodies are macro-expanded **the moment the header is parsed**. By the
time any `.c`-level `#define ebitmap_destroy(...)` exists it is too late, and
defining it earlier rewrites the prototypes in `ebitmap.h` into garbage.

`#define` cannot win here. The five headers are therefore patched directly:

| header | change |
|---|---|
| `ss/context.h` | declares the shadow pointers, calls them instead of `ebitmap_destroy`/`cmp` |
| `ss/hashtab.h` | `hashtab_insert()` inline calls the shadow pointer |
| `ss/sidtab.h` | `sidtab_search()` inline calls the shadow pointer |
| `ss/mls_types.h` | `ebitmap_cmp`/`contains` via shadow pointers |
| `include/objsec.h` | `selinux_blob_sizes` becomes `(*ksu_shadow_blob_sizes_ptr)` |

The pointers are defined in `symshim.c` and filled by `ksu_shadow_sync()` at
the end of `ksu_symshim_load_all()`.

Two more references came from macros rather than inline functions:

**`__tracepoint_sys_enter`** — `register_trace_prio_sys_enter()` expands to
`&__tracepoint_sys_enter`. Replaced with a runtime lookup plus the exported
`tracepoint_probe_register_prio()`:

```c
struct tracepoint *tp = (struct tracepoint *)ksu_sym("__tracepoint_sys_enter");
tracepoint_probe_register_prio(tp, ksu_sys_enter_handler, NULL, INT_MIN);
```

**`__arm64_sys_close` / `setns` / `unshare`** — `include/util.h`'s `ksyscall()`
macro declares and calls them. Rewritten to stringify the name and resolve it:

```c
ksu_sys_fn fn = (ksu_sys_fn)ksu_sym(KSU_STR(KSU_SYS_PREFIX(name)));
```

`__flush_dcache_area`, `__set_fixmap` and `__hashtab_insert` were the remaining
one-off sites and are now `KSU_P()` calls.

Three syscall entries (`__arm64_sys_close/setns/unshare`) also sat in
`KSU_SYM_LIST` but were never called — deleted.

## Result

```
未定义符号 162 个, 其中未导出 0, 完全缺失 0
```

Every remaining undefined symbol is a normal exported one, resolved by the
module loader.

## Loading

`sig_enforce` must be 0. That is not a KernelSU problem — HarmonyOS builds with
`CONFIG_MODULE_SIG_FORCE=y`, so *no* unsigned module loads until the variable is
cleared. The IonStack exploit chain does it (see IonStack-HW
`docs/TAS-AN00.md`, the `gate:` log line).

```
[+] gate: sig_enforce=0 (w=4) modules_disabled=0 (w=4) blacklist=0
$ insmod kernelsu.ko klv=0xffffffdc6eabe100
```

Expect `(OE)` in `/proc/modules` — that is the unsigned marker, same as P50
Pro's `kernelsu.ko`.

## What is still missing

`ksu_install_fd()` runs only from the reboot kprobe. Without it `ksud` scans
`/proc/self/fd` for `anon_inode:[ksu_driver]`, finds nothing, and every ioctl
fails — which is what a manager shows as `KernelSU version: 0` with all
features `NOT_SUPPORTED`.

Possible directions, none implemented:

1. have the module create the FD during init instead of on `sys_reboot`;
2. hook `sys_reboot` through the syscall table (already available — the module
   hooks `read`/`fstat` that way) instead of a kprobe;
3. install the table entry from the exploit's configfs primitive before the
   module loads.

## Licensing

The patches modify KernelSU (GPL-2.0). Huawei's kernel source is GPL-2.0 and is
not redistributed here.

---

# 续：supercall 通道（未完成，2026-12-16 夜）

目标：让管理器能拿到 `anon_inode:[ksu_driver]`。**当前状态：模块能加载，但
`ksu_symshim_load_all()` 返回非零，init 提前退出，`supercalls_init()` 从未执行。**

## 已完成

`supercall/supercall.c` 增加了 `#ifndef CONFIG_KPROBES` 分支，用 syscall table
替代 reboot kprobe：

```c
ksu_syscall_table_hook(__NR_reboot, ksu_reboot_hook, &ksu_orig_reboot);
```

比 kprobe 版**更简单**：接管整个 syscall 后 `copy_to_user` 直接可用，不需要
`task_work_add` 延后回写。真实 reboot 转发给 `ksu_orig_reboot`。

前提已验证：

| 前提 | 状态 |
|---|---|
| `ksu_syscall_hook_init()` 在 late-load 下执行 | ✅ `core/init.c:159`，两个分支之前 |
| `supercalls_init()` 在其后 | ✅ `core/init.c:171` |
| `sys_call_table` 可解析 | ✅ `0x02e17aa0`，`ksu_resolve_symbol_for_functable_hook` |
| `ksud` 调用约定 | ✅ `syscall(SYS_reboot, M1, M2, 0, &fd)` ↔ `PARM1/2/4` |

## 卡点

`kernelsu_init()` 里的 `ksu_symshim_load_all()` 失败，反汇编确认：

```asm
  1c: bl  printk
  20: bl  ksu_symshim_load_all
  24: cbnz w0, 8c          ← 走这里，直接返回错误
```

**但 `klv` 地址是对的**：

```
_text                = 0xffffffe329c80000
kallsyms_lookup_name = 0xffffffe329ebe100
offset               = 0x23e100   ✅ 与符号表一致
init_task            = 0xffffffe32d1147c0
offset               = 0x34947c0  ✅ 一致
```

所以是 `ksu_sym()` 里调 `kallsyms_lookup_name` 时某个符号没找到，或调用本身
出问题。已加文件诊断（见下）待确认。

## 回来第一件事

设备上加载的是旧模块，需要**重启**后重跑（模块**不能 `rmmod`**，会 panic）：

```bash
cd ~/IonStack-HW
adb -s 192.168.31.96:5555 reboot && sleep 60
./retry-exploit.sh --rounds 4          # 拿 root
# 手动加载并读诊断
KLV=$(adb -s 192.168.31.96:5555 shell '/dev/.hagisk_dev/hu -c "echo 1 > /proc/sys/kernel/kptr_restrict; grep -m1 \" kallsyms_lookup_name\$\" /proc/kallsyms"' | awk '{print $1}' | tr -d '\r')
adb -s 192.168.31.96:5555 push ~/TAS-AL00_HarmonyOS4.2.0_Opensource/kernel/drivers/kernelsu/kernelsu.ko /data/local/tmp/kernelsu.ko
adb -s 192.168.31.96:5555 shell "/dev/.hagisk_dev/hu -c \"insmod /data/local/tmp/kernelsu.ko klv=0x$KLV\""
adb -s 192.168.31.96:5555 shell '/dev/.hagisk_dev/hu -c "cat /data/local/tmp/symshim.txt"'
```

`symshim.txt` 会写 `klv=... missing=N`，`missing` 是未解析符号数；配
`dmesg | grep MISSING` 就能看到具体名字。

## 两个踩过的坑

**1. 构建必须清 `out/drivers/kernelsu/`**

`M=` 构建把 `.o` 放在源码目录，但 `out/drivers/kernelsu/` 里的旧 `.o` 会被优先
链接，导致改了代码却跑的是旧逻辑（表现为新加的日志字符串在 `.o` 里但不在
`.ko` 里）。每次改代码要：

```bash
rm -rf out/drivers/kernelsu
find kernel/drivers/kernelsu -name "*.o" -delete
```

**2. 模块日志前缀是 `KernelSU:` 不是 `kernelsu:`**

`include/klog.h` 用 `pr_fmt(fmt) "KernelSU: " fmt`。用 `dmesg | grep kernelsu`
会漏掉模块自己的日志，用 `-i` 或大写才对。另外 `dmesg -c` 清空后要**立刻**读，
否则 WiFi/PCIe 的刷屏会把它挤出去。

## 已知风险

- **`rmmod kernelsu` 会 panic**：一次实测触发设备重启。只 `insmod`，换版本就重启。
- exploit 成功率约 30-50%，`retry-exploit.sh` 会自动重试并在失败偶数轮重启。
- 设备 loadavg 常态 40+，内存紧张时 UAF 可能连续失败（`errno=25`）。
