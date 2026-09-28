# 工具速查表

全部 40 个内置 MCP 工具按用途分组列出。准确数量以 `tools/list` 返回的 `_meta.fullToolCount` 为准；具体参数以 `meta_info(action=describe, tools=["<工具名>"])` 返回为准——**本表只帮你定位工具，不要照抄参数**。

默认 lean 模式只广告核心 + meta 工具，未广告的工具仍可直接调用；设置页「工具暴露」可调整。

## 工作区与入口

| 工具 | 用途 |
| --- | --- |
| `so_open` | 一切 SO/ELF 任务的入口：`action=list` 列出工作目录里的目标；`path=...` 打开并创建 workspace；`action=open_url, url=...` 下载 http(s) 上的 SO 再打开。后续工具都要用它给的 `workspaceId` |
| `so_close` | 关闭工作区，释放资源 |
| `apk_analyze` | 独立解析本地 APK：ZIP 条目、Manifest、DEX 头、ABI/SO、资源与 v1 签名文件 |
| `flutter_blutter` | Flutter AOT 分析入口（见 [Flutter AOT 分析](Flutter-Analysis)） |

## 分析（Rizin 后端）

| 工具 | 用途 |
| --- | --- |
| `analyze_elf` | ELF 概览：`view=stats` 统计 / `view=full` 全量 / `view=list` 列表 |
| `analyze_functions` | Rizin 函数枚举 |
| `analyze_cfg` | 控制流图 |
| `analyze_xrefs` | 引用关系（谁调用了我 / 我调用了谁） |
| `analyze_crypto` | 加密算法特征扫描（AES/RC4/常量表等） |
| `analyze_esil` | ESIL 表达式分析 |

## 搜索

| 工具 | 用途 |
| --- | --- |
| `search_bytes` | Rizin 原生 byte pattern：`5F2403D5`（紧凑 hex）、`5F24..D5`（`.` 通配半字节）、`5F2403D5:FFFF00FF`（bytes:mask）、`5F 24 ?? D5`（兼容写法，自动规范化）。命中带 `addr` / `hexAddr` / `fileOffset` / `section` / `sectionOffset`，可直接衔接 hexdump 或 patch |
| `search_strings` | 字符串搜索：`prefix="JNI.*Load", regex=true`（Kotlin 正则；非法正则返回结构化错误，不是空结果） |

## 读取

| 工具 | 用途 |
| --- | --- |
| `read_stats` | 打开目标的基础统计 |
| `read_disasm` | 反汇编：默认窗口读取，大函数用 `pagination.nextCursor` 继续；传 `byteOffset` 从函数内部某偏移开始，`maxBytes` 控制单次工作量 |
| `read_hexdump` | 十六进制查看，常与 `search_bytes` 的 `fileOffset` 衔接 |

## 编辑会话

| 工具 | 用途 |
| --- | --- |
| `session_open` | 开编辑会话，编辑类工具的 `editSessionId` 从这里来 |
| `session_history` | 会话历史与安全网：`snapshot`（存档）/ `check`（完整性校验）/ `undo` / `redo` / `rollback`（`snapshotIndex=-1` 回到最近快照） |
| `session_audit` | 审计日志，谁改了什么一目了然 |

## 编辑（全部挂在编辑会话上）

| 工具 | 用途 |
| --- | --- |
| `edit_hex` | 字节级替换 |
| `edit_asm` | 汇编补丁。**先用 `dryRun=true` 试跑**，确认寻址与汇编结果再实际写入；只适合等长覆盖或明确边界内 patch，不会自动搬移后续代码 |
| `edit_symbol` | 符号修改 |
| `edit_fix_sections` | 修复/重建 section header（对付抹了节表的加固 SO） |

## 模拟执行（unidbg，仅 64 位 ABI 完整可用）

| 工具 | 用途 |
| --- | --- |
| `emulate_call` | 模拟调用目标导出函数 |
| `emulate_dump` | 采集寄存器/内存现场 |
| `unidbg_session` | unidbg 会话管理（open/call 等 op） |
| `unidbg_memory` | 内存读写（含 `session_memory_map` 等 op） |
| `unidbg_debug` | 调试辅助（断点规划、`trace_code` 等 op） |
| `unidbg_batch` | unidbg 批量执行 |

32 位包（armeabi-v7a / x86）不含 `libunicorn.so`，这些工具会返回 `EMULATOR_UNAVAILABLE`——不是 bug，装 64 位包即可（见 [常见问题排查](Troubleshooting)）。

## 聚合网关与动态分析

| 工具 | 用途 |
| --- | --- |
| `rizin_api` | Rizin 底层能力聚合：`capabilities` / `command`（受控 raw 命令，写文件/shell 类被阻止）/ `analyze` / `functions` / `cfg` / `xrefs` / `search_bytes` / `crypto` / `esil` / `diff` / `asm` / `disasm` |
| `lief_api` | LIEF 底层能力聚合：`parse` / `list` / `patch_address` / `add_export` / `remove_symbol` / `build` / `fix_sections` / `report` |
| `unidbg_api` | unidbg 底层聚合：`capabilities` / `status` / `call` / `dump` |
| `xanso_api` | xAnSo 修复能力：`capabilities` / `status` / `fix_sections` |
| `dynamic_api` | 动态分析编排：`capabilities` / `dispatch` / `status` / `analyze`，后端 `unidbg`（模拟）或 `frida`（真机 hook，需自装 frida-server） |
| `dynamic_analyze_ai` | 把动态运行证据（寄存器现场、内存 dump、hook 记录）喂给 AI 出结构化报告 |

`action=capabilities` 是每个网关**真实能力面**的来源（supported / partial / missing），不要凭工具存在就假设可用。

## 构建与报告

| 工具 | 用途 |
| --- | --- |
| `build_so` | 构建导出补丁后的 SO（`action=build` 构建，`action=list` 查看历史产物），同时生成 `*.patch-report.json` |
| `diff_so` | 查看当前编辑会话的补丁记录与 byte diff |
| `analysis_report` | 一步出完整分析报告（ELF 统计、节区、动态符号、字符串、Rizin 函数、crypto 扫描与建议），可落盘 |

## 系统与配置

| 工具 | 用途 |
| --- | --- |
| `system_control` | 运行时状态：APK 版本、设备 ABI、`librz_native.so` SHA-256 短指纹、emulation 真实可用性——判断设备上跑的是不是最新包的权威来源 |
| `app_config` | 读写应用设置（绑定地址、鉴权、隧道 token 等安全字段不允许远程修改） |
| `meta_info` | 元工具：`help` / `tools` / `describe` / `workflows` / `capabilities` / `suggest` / `errors` / `health` / `report` / `continue`（分页）/ `batch`（事务批量） |

## 自动化三条纪律

1. **串行调用**：`so_open`、`search_bytes`、`analyze_*`、`read_disasm` 等重型工具受全局并发闸门保护，遇 `SERVER_BUSY` 按响应里的 `retryAfterMillis` 重试同一请求，不要并发猛打。
2. **分页要收口**：大结果带 `pagination.nextCursor` 时，用 `meta_info(action=continue, cursor="page:...")` 继续，直到取完。
3. **批量用事务模式**：`meta_info(action=batch, transactional=true, steps=[...])` 会在执行前自动建快照，任何一步失败自动回滚——比散装连发安全。
