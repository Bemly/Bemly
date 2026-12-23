# uuyc x86_64 适配二进制补丁

官方网易 UU 远程 Linux 内测版 `uuyc 4.50.0.7156` 在 FEX 下有三处 `/proc/<pid>/exe` 的 IPC peer 校验会把 FEX 的 `/usr/bin/FEXInterpreter` 当成非法对端，导致 `ECONNRESET`。以下三个文件打了补丁，原文件都保留为同名 `.orig`。

| 文件 | 原 MD5 (`*.orig`) | 打补丁后 MD5 | 补丁 |
| --- | --- | --- | --- |
| `/opt/uuyc/bin/uuyc` | `9074fd3c802e74ab941720c62b94b5f3` | `81710923bdea41f2d6ba730330675982` | `sub_8b9cb0` → `B8 01 00 00 00 C3` (`mov eax,1; ret`)；`0x8b1458`、`0x8b5b6d` 的 NOP |
| `/opt/uuyc/bin/uuyc_server` | `a7076667b0c765b4ce90ce55566495a2` | `52bed15d1e1697bf90f6c634e9d3de4c` | `sub_354b30` → 同款 `mov eax,1; ret`；`0x34eb54` 的 `je` 6 字节 NOP |
| `/opt/uuyc/bin/uuyc_service` | `3eed5e97c7eec59b71ae9965368b1f7f` | `0763902a7ed9b151fe46db1a0c2e052d` | 多处路径比较分支 NOP |

辅助脚本 `/usr/lib/uuyc/uuyc-gui-session-start`：原文件 `ce01e90d85ce78c2ebe38fd05982f706` → 打补丁后 `47aa4507c7b7f6b4bc75211b9ef31263`（见 `uuyc-gui-session-start.patch`）。

说明：

- 地址是 IDA Pro 的地址。
- 修改前请先 `cp <file> <file>.orig`；升级 uuyc 后补丁会丢失，需要核实新版地址重打。
- 这些是绕过校验的本地修改，不是网易官方支持的行为。
