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

- `home/.fex-emu/Config.json` — FEX 用户级配置文件样例（对应 `~/.fex-emu/Config.json`，`Rootfs` → `/opt/uuyc/fex-rootfs`；当前正式环境未启用该文件，见下）
- `usr/lib/binfmt.d/FEX-x86_64.conf`、`usr/lib/binfmt.d/FEX-x86.conf` — FEX 的 binfmt_misc 注册配置（对应 `/usr/lib/binfmt.d/`）
- `usr/lib/uuyc/uuyc-gui-session-start`、`usr/lib/uuyc/uuyc-gui-session-start.patch` — 打补丁后的启动脚本及补丁（对应 `/usr/lib/uuyc/uuyc-gui-session-start`）
- `uuyc-x64-patches.md` — 三个 uuyc 二进制补丁的说明
- `etc/NetworkManager/conf.d/99-connectivity-check.conf` — NetworkManager 联网自检配置（对应 `/etc/NetworkManager/conf.d/99-connectivity-check.conf`）
- `etc/hostname` — 静态主机名（对应 `/etc/hostname`）
- `etc/fonts/conf.d/65-lxgw-wenkai.conf` — 中文默认字体 fontconfig 配置：霞鹜文楷优先、苹方简兜底（对应 `/etc/fonts/conf.d/65-lxgw-wenkai.conf`，见「字体」一节）
- `etc/flatpak/installations.d/external.conf` — 外置盘上的 Flatpak 安装位置注册（对应 `/etc/flatpak/installations.d/external.conf`，路径已脱敏为 `/run/media/<user>/<卷标>/`，见踩坑 6）
- `home/.config/` — 桌面 `.config` 的脱敏镜像（KDE、GTK、fcitx5、autostart、plasma-workspace/env 等，已剔除浏览器/代理/密钥/运行时数据并按路径存放）
- `home/.local/share/applications/dsh-next.desktop` — DSH NEXT 桌面启动项（对应 `~/.local/share/applications/dsh-next.desktop`）

## 手段

目标：在 Gravity Linux 44 (aarch64) 上运行官方网易 UU 远程 Linux 内测版 `uuyc 4.50.0.7156`（只有 x86_64 版），并且给它的 x86_64 依赖树与宿主机完全隔离。

### 1. FEX

Gravity 自带 FEX（`fex-emu 2604-1.fc44.aarch64`、`fex-emu-thunks`、`fex-emu-rootfs-fedora-44`、`fex-guestos-mesa`）。x86_64 ELF 由 `/usr/lib/binfmt.d/FEX-x86_64.conf` → `/usr/bin/FEX` 的 binfmt_misc 处理器自动启动 FEX。默认 rootfs 是 `/usr/share/fex-emu/RootFS/default.erofs`。FEX 的原生用户级配置路径是 `~/.fex-emu/Config.json`（仓库里按该路径放了 `home/.fex-emu/Config.json`，`Rootfs` 指向 `/opt/uuyc/fex-rootfs`）；本次最终方案不启用这个全局文件，只给 UU 传 `FEX_ROOTFS`（见下）。应用补丁示例：`cd / && sudo patch -p1 < Asahi/usr/lib/uuyc/uuyc-gui-session-start.patch`。

### 2. 独立的 x86_64 rootfs（不碰宿主机包）

UU 专用的 rootfs 放在 `/opt/uuyc/fex-rootfs`（约 4.3 GiB，Fedora 44 x86_64 userland，228 个 rpm）：

```sh
sudo cp -a /run/gravity-x86/rootfs /opt/uuyc/fex-rootfs
sudo dnf -y --installroot=/opt/uuyc/fex-rootfs --use-host-config --forcearch=x86_64 \
  --releasever=44 --setopt=install_weak_deps=False install webkit2gtk4.1
```

`webkit2gtk4.1` 的依赖（gtk3、mesa、fontconfig 等）全在 rootfs 里，宿主机一个 x86_64 rpm 都不装。验证：`rpm -qa | grep -E 'x86_64|i686|i386'` 必须为空（0）。

rootfs 的选择不写全局配置：最终环境没有 `~/.fex-emu/Config.json`，也不用 `systemctl --user set-environment`。只由 `/usr/lib/uuyc/uuyc-gui-session-start` 的 `systemd-run --setenv=FEX_ROOTFS=/opt/uuyc/fex-rootfs` 传给 UU GUI 自己。

### 3. GUI 启动环境：uuyc-gui-session-start

打上 `usr/lib/uuyc/uuyc-gui-session-start.patch`，它在原来的 systemd-run 参数里加三行：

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

### 5. FEX rootfs 内的中文字体（宿主字体）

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

## 字体

把中文默认字体换成霞鹜文楷，苹方简做兜底，等宽用霞鹜文楷等宽。全部装在 `/usr/share/fonts/` 下由 fontconfig 统一管理，不装成 dnf 包。

### 最终状态

| 项 | 内容 |
|---|---|
| 中文默认 | 霞鹜文楷 LXGW WenKai v1.530（Light / Regular / Medium） |
| 中文兜底 | 苹方-简 PingFang SC（Ultralight → Semibold 六档字重） |
| 最后兜底 | Noto Sans CJK SC |
| 等宽 | 霞鹜文楷等宽 LXGW WenKai Mono |
| 字体目录 | `/usr/share/fonts/lxgw-wenkai/`、`/usr/share/fonts/pingfang/` |
| 配置 | `/etc/fonts/conf.d/65-lxgw-wenkai.conf` + `~/.config/kdeglobals` |

### 1. 安装字体文件

```sh
sudo mkdir -p /usr/share/fonts/lxgw-wenkai /usr/share/fonts/pingfang
sudo install -m 644 LXGWWenKai-{Light,Regular,Medium}.ttf \
                  LXGWWenKaiMono-{Light,Regular,Medium}.ttf /usr/share/fonts/lxgw-wenkai/
sudo install -m 644 OFL.txt /usr/share/fonts/lxgw-wenkai/
sudo install -m 644 PingFangSC-{Ultralight,Thin,Light,Regular,Medium,Semibold}.otf /usr/share/fonts/pingfang/
sudo fc-cache -f
```

霞鹜文楷是 SIL OFL 1.1（`OFL.txt` 随字体一起放）；苹方是 Apple 的 macOS 系统字体，仅供本机自用，不要随系统镜像或发行版分发。

### 2. fontconfig：全局中文优先与兜底

`etc/fonts/conf.d/65-lxgw-wenkai.conf`（对应 `/etc/fonts/conf.d/65-lxgw-wenkai.conf`，`fc-conflist` 里显示为 `65-lxgw-wenkai.conf: Default Chinese font ...`）做两件事：

- 把 `sans-serif` / `serif` / `monospace` 三个通用族的 `prefer` 列表改成 `LXGW WenKai`（等宽为 `LXGW WenKai Mono`）→ `PingFang SC` → `Noto * CJK SC`；
- 用一条 `lang contains zh` 的 `match` 给显式指定了拉丁族的应用追加中文兜底，避免应用只要 `Noto Sans` 时中文掉到默认字体。

编号 `65` 是刻意的：落在 fontconfig 默认的 `60-latin.conf` / `65-nonlatin.conf` 之后、`69-language-selector-*.conf` 之前，能覆盖发行版默认的中文排序，又不会被后面的语言选择器重置。改完 `fc-cache -f` 生效，不必重启。

验证：

```sh
fc-match sans-serif              # 期望 LXGWWenKai-Regular.ttf: "霞鹜文楷" "Regular"
fc-match serif                   # 同上
fc-match monospace               # 期望 LXGWWenKaiMono-Regular.ttf: "霞鹜文楷等宽" "Regular"
fc-match 'sans-serif:lang=zh-cn' # 期望 霞鹜文楷
fc-conflist | grep lxgw          # 确认配置已被读到
```

### 3. KDE Plasma 侧

fontconfig 只管「请求一个族时怎么解析」，KDE 的字体值是直接写死在 `~/.config/kdeglobals` 里的，必须同时改，否则系统设置里仍显示旧字体：

```ini
[General]
font=LXGW WenKai,10,400,50,0
menuFont=LXGW WenKai,10,400,50,0
toolBarFont=LXGW WenKai,10,400,50,0
windowTitleFont=LXGW WenKai,11,400,50,0
```

字段依次是 `族,磅值,字重,??,??`（`400` 是 Regular；`50` 与末尾 `0` 是 KDE 的排版字段，照抄系统设置写出的值即可）。窗口标题比正文大 1pt。这项只对 KDE/Qt 应用生效，GTK 应用仍走 fontconfig；纯 Wayland 下的 xdg-desktop-portal 文件对话框跟随 GTK，需要时另配 `~/.config/gtk-3.0/settings.ini` 的 `gtk-font-name`。

改 `kdeglobals` 后已打开的应用不会自动刷新，注销重登最稳妥；只改字体的话 `kbuildsycoca6` 加重启 Plasma 也行。

## 踩坑记录

### 1. NetworkManager 联网自检误报「受限」，Discover 显示 Offline

- 现象：`nmcli general status` → 状态「已连接（仅站点）」，CONNECTIVITY「受限」（Connectivity=3）；Discover 弹 “Discover is Offline”。
- 机制：Discover 启动时要求 `QNetworkInformation.reachability == Online`；Linux 上这个值取自 NetworkManager state。`CONNECTED_SITE` 被映射为 Site 而不是 Online，所以被判为离线。
- 根因：Fedora 默认的联网检测会请求 `http://fedoraproject.org/static/hotspot.txt`，而且探测请求绑定 `wld0`，不走 Mihomo 的 TUN。开 Mihomo 后该域名解析到 fake-IP（198.18.x.x），探测走 wld0 只能超时。开 TUN 前是 CONNECTED_GLOBAL，开 TUN 后变成 CONNECTED_SITE；普通 curl 走 TUN 是 200 OK，所以不是代理的问题。
- 修复：新增 `/etc/NetworkManager/conf.d/99-connectivity-check.conf`，把检测地址换成 `http://www.msftconnecttest.com/connecttest.txt`（期望响应 `Microsoft Connect Test`），并重载 NetworkManager。之后 `nmcli general status` 为已连接/完全，Connectivity 4（full），日志 CONNECTED_GLOBAL。Mihomo 和 TUN 的配置没有改动。配置文件：`etc/NetworkManager/conf.d/99-connectivity-check.conf`。

### 2. KDE Plasma 6.8.4 的窗口标题栏按钮（原生设置）

- 设置位置：系统设置 → 外观与风格 → 窗口装饰 → 标题栏按钮（Window Decorations → Titlebar Buttons）。
- 可以把按钮从右侧拖到左侧、调整前后顺序或拖出去移除。类似 macOS 的布局：左侧从左到右为 关闭 → 最小化 → 最大化，右侧不放按钮；默认在左侧的「窗口菜单」按钮（窗口图标）也可拖走或移除。
- 注意：KDE 标题栏按钮里没有独立的「全屏」按钮，最接近的是最大化；只对 KWin 绘制的标题栏生效，部分 GTK/GNOME 自绘标题栏的应用可能不跟随；它只改按钮位置和顺序，不会变成红黄绿圆灯，可另装 macOS 风格的窗口装饰主题。
- 对应配置：`~/.config/kwinrc` 的 `[org.kde.kdecoration2]` 段（`ButtonsOnLeft` / `ButtonsOnRight`），见 `home/.config/kwinrc`。当前值：`ButtonsOnLeft=XIA`、`ButtonsOnRight=SM`。

### 3. 临时主机名被 NetworkManager 反查地址改成 LAN IP

- 现象：系统开始时主机名是 `gravity`，但 `/etc/hostname` 不存在，`HostnameSource: transient`。
- 原因：NetworkManager 通过反查 IP 地址把临时主机名改成了 `<LAN-IP>`：`policy: set-hostname: set hostname to '<LAN-IP>' (from address lookup)`。`/etc/os-release` 里的 `DEFAULT_HOSTNAME="gravity"` 只是系统默认值，不是已生效的静态主机名。
- 修复：`sudo hostnamectl set-hostname gravity`。之后 `StaticHostname: gravity`、`HostnameSource: static`，`hostname` 返回 `gravity`；有静态主机名后 NetworkManager 不会再覆盖它。配置文件：`etc/hostname`。

### 4. KDE Wayland 下 fcitx5 / WowType 中文输入法「调不出来」

- 现象：候选框出不来、输入法没反应。分两层原因：
  1. 只启动 fcitx5 不够：KWin 在 Wayland 下必须在 `~/.config/kwinrc` 里把输入法指向 launcher，才会建立 `zwp_input_method` 连接。
  2. **不要**再放 `~/.config/autostart/fcitx5-wayland-launcher.desktop`：它和 KWin 自己按 `kwinrc` 拉起的 launcher 冲突，会让 Wayland 输入上下文掉到 0、输入法失效。保持由 KWin 单一路径拉起即可。
- 修复（`/VirtualKeyboard` 的 `available=true`，`Group [wayland:] has 2 InputContext(s)`，`state=2 im=wowtype`，`voice-input.service` 正常）：
  - `~/.config/kwinrc`：
    ```ini
    [Wayland]
    InputMethod=/usr/share/applications/fcitx5-wayland-launcher.desktop
    VirtualKeyboardEnabled=true
    ```
  - `~/.config/plasma-workspace/env/fcitx5-im.sh`：`XMODIFIERS=@im=fcitx`、`GTK_IM_MODULE=fcitx`、`QT_IM_MODULE=fcitx`
  - 装 `fcitx5-qt5`（Qt5 前端模块），`~/.config/fcitx5/config` 加 `[Behavior] ShareInputState=All`
  - 切到 WowType：`fcitx5-remote -s wowtype`
- 相关配置见 `home/.config/kwinrc`、`home/.config/plasma-workspace/env/fcitx5-im.sh`、`home/.config/fcitx5/`。
- 快捷键：左 Shift = WowType 中英切换（`AltTriggerKeys=` 空，把单按 Shift 让给 WowType）；Ctrl+空格 = 切换输入法（WowType ↔ 英文键盘）；右 Alt =  WowType 语音输入（按住说话）；`-` / `=` 候选翻页，空格/数字上屏。
- 关于「你正在使用 KDE，但是 FEX 5 的配置工具未被找到」：缺的是 `kcm-fcitx5`（KDE 系统设置的 Fcitx 5 配置模块）。Gravity 的 `qt6-qtbase 6.11.3` 与 Fedora 官方源 `fcitx5-qt6` 依赖的 `6.11.2`/`6.10.2` 冲突，dnf 装不上；不影响打字，WowType 用它自己的「WowType 设置」应用管理即可（`wowtype-config --self-test` 全部通过）。
- 若候选框仍未出现，注销重登让 `plasma-workspace` 环境变量彻底生效。
- 以后输入法再掉时，用 `kwriteconfig6` 清空再写回 `InputMethod` 触发 KWin 重新拉起 launcher：
  ```sh
  kwriteconfig6 --notify --file kwinrc --group Wayland --key InputMethod ""
  kwriteconfig6 --notify --file kwinrc --group Wayland --key InputMethod /usr/share/applications/fcitx5-wayland-launcher.desktop
  ```

### 5. Electron 桌面应用（DSH NEXT）里 `sudo` 报 `no new privileges`，以及数据目录切换弹窗

- 现象：在 DSH NEXT 的工具里执行 `sudo` 直接失败：
  ```text
  sudo: 已设置“no new privileges”标志，它阻止 sudo 以 root 身份运行。
  ```
  输入正确密码也不行；同时应用偶尔提示数据目录与上次不同。
- 根因：`PR_SET_NO_NEW_PRIVS`（`/proc/<pid>/status` 的 `NoNewPrivs: 1`）是 Linux 内核的单向锁，一旦设置就无法在运行中的进程里清除。Electron/Chromium 在 Linux 上为沙箱初始化会设置它，并且**所有子进程继承**；DSH 主进程和工具子进程都是从 Electron 主进程派生出来的，因此内核会忽略 `sudo` 的 setuid 位。DSH 的重启 helper 同样带这个标志，所以应用内 HMR 重启后也会继承。这与密码、sudo 配置或容器无关。
- 为什么不直接去掉：Chromium 的 zygote/renderer/GPU 子进程仍需要这把锁来启用 seccomp-bpf 并防止沙箱进程借 setuid 提权；`--no-sandbox` 下桌面主进程其实不需要它，但重启链会带进来。
- 修复：改启动包装脚本 `~/Applications/DSH-Next/launch.sh`（`.desktop` 仍指向它），做两件事：
  1. 显式固定数据目录环境变量（`DSH_DESKTOP_NEXT_HOME` / `DSH_HOME` 指向自己的数据目录），避免从没有该变量的终端/Electron 进程启动时回落到默认的 `~/.dsh`，与上次启动记录不一致而弹出「数据目录与上次不同」。
  2. 若自身继承了 `NoNewPrivs=1`，通过 `systemd-run --user --pipe --wait` 重新以干净环境启动自己（用户级 systemd 拉起的进程 `NoNewPrivs=0`），再 exec Electron 主程序。
  ```sh
  #!/bin/sh
  export DSH_DESKTOP_NEXT_HOME="${DSH_DESKTOP_NEXT_HOME:-<你的 DSH NEXT 数据目录>}"
  export DSH_HOME="$DSH_DESKTOP_NEXT_HOME"

  if [ -z "$DSH_CLEAN_LAUNCHED" ] && grep -q '^NoNewPrivs:[[:space:]]*1$' /proc/self/status 2>/dev/null; then
      export DSH_CLEAN_LAUNCHED=1
      exec systemd-run --user --pipe --wait \
          --setenv=DSH_CLEAN_LAUNCHED=1 \
          --setenv=DSH_DESKTOP_NEXT_HOME="$DSH_DESKTOP_NEXT_HOME" \
          --setenv=DSH_HOME="$DSH_HOME" \
          -- /bin/sh "$0" "$@"
  fi

  exec <DSH NEXT 安装目录>/dsh-desktop-next --no-sandbox "$@"
  ```
  完全退出并重新打开应用后生效。核对方法：看主进程与 Host 进程的 `/proc/<pid>/status` 中 `NoNewPrivs` 是否为 `0`；Chromium 的 zygote/renderer/GPU 子进程仍为 `1` 属正常。`sudo` 恢复可用；数据目录记录位于 `~/.config/DSH NEXT/home/desktop-next-last-home.json`，保持一致就不会再弹切换提示。
- 临时绕过（不想改启动项时）：用 `systemd-run --user --pipe --wait sudo -S -p '' <命令>` 从无该标志的用户服务里提权，不必重启桌面。
- 另一个小坑：`sudo` 在带 `NoNewPrivs=1` 的 shell 里失败时，容易误以为是密码错或容器限制，先看 `grep NoNewPrivs /proc/self/status` 再排查。

### 6. 外置盘上的 Flatpak 安装位置：应用装了但开始菜单里没有

- 现象：`flatpak install` 到非默认位置（外置盘）成功，`flatpak list` 能看到，但开始菜单和 KRunner 搜索里找不到；已有的默认位置应用正常。
- 不是 Flatpak 没导出入口：`<安装根>/exports/share/applications/` 下确实有 `.desktop`，图标也在 `exports/share/icons/`。问题在 **KDE 现在跑的 `plasmashell` 进程环境里没有这个 `exports/share`**。
  ```sh
  tr '\0' '\n' < /proc/<plasmashell pid>/environ | grep '^XDG_DATA_DIRS='
  # /home/<user>/.local/share/flatpak/exports/share:/var/lib/flatpak/exports/share:/usr/local/share:/usr/share
  ```
  缺少 `/run/media/<user>/<卷标>/Flatpak/exports/share`。
- 根因：会话的 `XDG_DATA_DIRS` 由用户级 systemd 环境生成器 `/usr/lib/systemd/user-environment-generators/60-flatpak` 在**登录时**算好——它执行 `flatpak --print-updated-env`，把每个安装位置的 `exports/share` 拼进去；`/etc/profile.d/flatpak.sh` 里的 shell 版本同理。外置安装位置是本次登录**之后**才注册的（`/etc/flatpak/installations.d/external.conf`），所以当前会话的变量还是旧值。`systemctl --user set-environment` 也只影响之后启动的进程，不会回写已在运行的 `plasmashell`。
  ```ini
  # /etc/flatpak/installations.d/external.conf
  [Installation "external"]
  Path=/run/media/<user>/<卷标>/Flatpak
  DisplayName=External Drive
  StorageType=harddisk
  ```
- 修复（当前会话立刻生效）：把入口和图标链进 KDE 必然会扫描的用户级目录，重建菜单缓存。
  ```sh
  base=/run/media/<user>/<卷标>/Flatpak/exports/share
  for f in "$base"/applications/*.desktop; do
      ln -sf "$f" ~/.local/share/applications/
  done
  for f in "$base"/icons/hicolor/*/*/*; do        # 保持 hicolor 的 <尺寸>/<类别>/ 层级
      rel=${f#"$base"/icons/hicolor/}
      mkdir -p ~/.local/share/icons/hicolor/"$(dirname "$rel")"
      ln -sf "$f" ~/.local/share/icons/hicolor/"$rel"
  done
  gtk-update-icon-cache -f -t ~/.local/share/icons/hicolor 2>/dev/null || true
  kbuildsycoca6 --noincremental
  kbuildsycoca6 --menutest | grep -E 'blender|krita|obs'   # 确认已进菜单
  ```
  本次三个入口：`org.blender.Blender.desktop`（图像处理）、`org.kde.krita.desktop`（图像处理）、`com.obsproject.Studio.desktop`（影音），共链了 17 个图标。菜单开着的话关掉重开一次。
- 根治：注销重新登录，`60-flatpak` 会把外置 `exports/share` 写进新的 `XDG_DATA_DIRS`，届时没有这些用户级链接也能显示。核对：`systemd-run --user --pipe --wait /bin/sh -c 'echo $XDG_DATA_DIRS'` 或新终端里看变量，或用 `flatpak --print-updated-env`。
- 注意：这些链接依赖外置盘已挂载，盘没挂时菜单里会出现失效条目，属预期；若常换盘，改成登录后自动重建的脚本更省心。

## 已知问题

点 UU 的“文件传输”会让 UU 主线程访问地址 `0x10` 触发空指针 SIGSEGV（原始 crash 的 `si_addr=0x10`），随后 UU 自己的崩溃处理器再 `rt_tgsigqueueinfo` 补发一次 SIGSEGV，coredump 显示 `FEXInterpreter` 被杀。这是 UU 客户端自身的 bug，不是 FEX 适配层的问题。
