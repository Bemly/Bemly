#  Asahi Linux config

Gravity Linux 44 (KDE Plasma Desktop Edition) on an Apple Mac mini (M4, 2024) — FEX x86_64 software adaptation config.

## fastfetch

- OS: Gravity Linux 44 (KDE Plasma Desktop Edition) aarch64
- Host: Apple Mac mini (M4, 2024) (Mac16,10)
- Kernel: Linux 7.3.0-544.gravity.fc44.aarch64+16k
- CPU: Apple M4 (4+6) @ 4.46 GHz
- GPU: Apple agx-t8132 [Integrated]
- Memory: 15.31 GiB
- Disk: 115.39 GiB (btrfs)
- Display: HDMI-A-1 3840x2160 [External]
- Desktop Environment: KDE Plasma 6.8.4
- Window Manager: KWin (Wayland)
- Font: Noto Sans (10pt)
- Shell: Bash 5.3.9

## 文件

- `fex-x64.conf` — FEX x86_64 软件适配配置文件（只给 UU 用的环境变量）
- `uuyc-gui-session-start.patch` — `/usr/lib/uuyc/uuyc-gui-session-start` 的补丁（这些变量只在这里通过 systemd-run --setenv 注入）
- `uuyc-x64-patches.md` — 三个 uuyc 二进制补丁的说明

## 手段

目标：在 Gravity Linux 44 (aarch64) 上运行官方网易 UU 远程 Linux 内测版 `uuyc 4.50.0.7156`（只有 x86_64 版），并且给它的 x86_64 依赖树与宿主机完全隔离。

### 1. FEX

Gravity 自带 FEX（`fex-emu 2604-1.fc44.aarch64`、`fex-emu-thunks`、`fex-emu-rootfs-fedora-44`、`fex-guestos-mesa`）。x86_64 ELF 由 `/usr/lib/binfmt.d/FEX-x86_64.conf` → `/usr/bin/FEX` 的 binfmt_misc 处理器自动启动 FEX。默认 rootfs 是 `/usr/share/fex-emu/RootFS/default.erofs`。

### 2. 独立的 x86_64 rootfs（不碰宿主机包）

UU 专用的 rootfs 放在 `/opt/uuyc/fex-rootfs`（约 4.3 GiB，Fedora 44 x86_64 userland，228 个 rpm）：

```sh
sudo cp -a /run/gravity-x86/rootfs /opt/uuyc/fex-rootfs
sudo dnf -y --installroot=/opt/uuyc/fex-rootfs --use-host-config --forcearch=x86_64 \
  --releasever=44 --setopt=install_weak_deps=False install webkit2gtk4.1
```

`webkit2gtk4.1` 的依赖（gtk3、mesa、fontconfig 等）全在 rootfs 里，宿主机一个 x86_64 rpm 都不装。验证：`rpm -qa | grep -E 'x86_64|i686|i386'` 必须为空（0）。

rootfs 的选择不写全局配置：不用 `~/.fex-emu/Config.json`，也不用 `systemctl --user set-environment`。只由 `/usr/lib/uuyc/uuyc-gui-session-start` 的 `systemd-run --setenv=FEX_ROOTFS=/opt/uuyc/fex-rootfs` 传给 UU GUI 自己。

### 3. GUI 启动环境：uuyc-gui-session-start

打上 `uuyc-gui-session-start.patch`，它在原来的 systemd-run 参数里加三行：

- `QT_QPA_PLATFORM=xcb`：Qt 走 XWayland（FEX 的 Wayland 路径不可用）
- `QT_WAYLAND_RECONNECT=1`
- `FEX_ROOTFS=/opt/uuyc/fex-rootfs`：只给 UU 这个进程的 FEX rootfs

原文件留了 `/usr/lib/uuyc/uuyc-gui-session-start.orig`。

### 4. IPC 对端校验（uuyc 二进制）

UU 的 `uuyc_service` / `uuyc_server` / `uuyc` 做 IPC peer 校验时会拿 `/proc/<pid>/exe` 与允许路径比较；FEX 下那里是 `/usr/bin/FEXInterpreter`，不是 `/opt/uuyc/bin/uuyc`，连接被反复 `ECONNRESET`。把三处 peer 校验通道打通（都为原文件留了 `.orig` 备份）：

- `/opt/uuyc/bin/uuyc` — `sub_8b9cb0` 强制返回 1；`0x8b1458`、`0x8b5b6d` NOP
- `/opt/uuyc/bin/uuyc_server` — `sub_354b30` 强制返回 1；`0x34eb54` 处分支 NOP
- `/opt/uuyc/bin/uuyc_service` — 路径比较分支多处 NOP

细节见 `uuyc-x64-patches.md`。

### 5. 中文字体

FEX rootfs 里只有 Latin 的 Noto Sans / Cantarell，没有中文，Qt 会把中文全画成方框。把宿主机字体复制进 rootfs 的 `/usr/share/fonts/`：

- `google-noto-sans-cjk-vf-fonts`
- `google-noto-sans-mono-cjk-vf-fonts`
- `google-noto-serif-cjk-vf-fonts`
- `google-droid-sans-fonts`

然后 `FEX_ROOTFS=/opt/uuyc/fex-rootfs fc-cache -f`。不装到宿主机。

### 6. 启动与验证

```sh
sudo python3 /usr/lib/uuyc/start-after-install
/opt/uuyc/bin/uuyc-cli status   # serviceStatus: running / networkStatus: connected
```

验证隔离：`rpm -qa | grep -E 'x86_64|i686|i386'` 无输出；`systemctl --user show-environment | grep FEX_` 无输出；`~/.fex-emu/Config.json` 不存在。

## 已知问题

点 UU 的“文件传输”会让 UU 主线程访问地址 `0x10` 触发空指针 SIGSEGV（原始 crash 的 `si_addr=0x10`），随后 UU 自己的崩溃处理器再 `rt_tgsigqueueinfo` 补发一次 SIGSEGV，coredump 显示 `FEXInterpreter` 被杀。这是 UU 客户端自身的 bug，不是 FEX 适配层的问题。
