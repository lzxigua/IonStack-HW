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
