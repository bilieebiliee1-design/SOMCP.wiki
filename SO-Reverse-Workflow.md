# 典型逆向工作流

本页是 SOMCP 的核心教程：从打开一个 `.so` 到导出补丁文件的完整流水线，以及每一步的关键参数。

## 推荐主线（分析 → 补丁 → 导出）

```text
so_open(action=list)                    # 列出工作目录里可用的 SO
so_open(path=...)                       # 打开目标，创建 workspace
analyze_elf(view=stats)                 # ELF 概览：节区/符号/统计
analyze_functions                       # Rizin 函数分析
read_disasm(locator=...)                # 反汇编目标函数
session_open                            # 开编辑会话
edit_asm(dryRun=true)                   # 先试跑汇编补丁
session_history(action=check)           # 校验会话完整性
build_so                                # 构建导出补丁后的 SO
```

所有 `.so`/ELF 任务都**必须从 `so_open` 开始**，后续工具大多需要 `workspaceId`（编辑类还需要 `editSessionId`），从这里获取。`so_open(action=open_url, url=...)` 还支持直接把 http(s) 上的 SO 下载到工作目录并打开。

## 搜索定位

```text
search_bytes(pattern="5F2403D5")          # Rizin 原生 byte pattern，紧凑 hex
search_bytes(pattern="5F24..D5")          # nibble 通配符，. 表示任意半字节
search_bytes(pattern="5F2403D5:FFFF00FF") # bytes:mask 写法
search_bytes(pattern="5F 24 ?? D5")       # 兼容写法，自动规范化为 5F24..D5
search_strings(prefix="JNI.*Load", regex=true)
```

- `search_bytes` 命中的每个 hit 带 `addr`、`hexAddr`、`fileOffset`、`section`、`sectionOffset`，可直接衔接 `read_hexdump` 或 patch 工具。
- `search_strings(regex=true)` 使用 Kotlin 正则；非法正则返回结构化错误，不会伪装成空结果。

## 读取与分页

```text
read_stats / read_hexdump / read_disasm
analyze_elf(view=full | stats | list)
```

反汇编默认窗口读取：大函数从返回的 `pagination.nextCursor` 继续（`meta_info(action=continue, cursor=...)`）；要从函数内部某偏移开始传 `byteOffset`；控制单次工作量调 `maxBytes` / `limit`。

## 分析族（Rizin）

```text
analyze_functions        # 函数枚举
analyze_xrefs            # 引用关系
analyze_cfg              # 控制流图
analyze_crypto           # 加密算法特征扫描
analyze_esil             # ESIL 表达式分析
rizin_api(action=command, ...)  # 受控 raw 命令通道（写入/文件/shell 类危险命令被阻止）
```

## 编辑会话：改动可回退是底线

补丁前先 `session_open`。所有编辑工具都挂在会话上：

```text
edit_asm / edit_hex / edit_symbol / edit_fix_sections
```

历史与安全网（`session_history`）：

```text
session_history(action=snapshot, label="改前存档")   # 主动存档
session_history(action=check)                        # 完整性校验
session_history(action=undo | redo, count=1)
session_history(action=rollback, snapshotIndex=-1)   # -1 = 回退到最近快照
session_audit                                        # 审计日志
```

两条纪律：

1. **汇编补丁适合等长覆盖或明确边界内 patch**——不会自动搬移后续代码，改跳转/调用长度前想清楚。
2. `edit_asm` 先用 `dryRun=true` 试跑，确认寻址和汇编结果再实际写入。

## 构建导出与核对

```text
build_so(action=build)    # 构建（action=list 查看历史产物）
diff_so                   # 查看当前会话的补丁记录与 byte diff
```

导出文件放在应用外部文件目录，界面日志显示路径；每次构建同时生成 `*.patch-report.json`，包含 edit session、offset、原始字节、新字节、asm 文本和输出文件 checksum。设置里可配置冲突策略（自动改名/覆盖）、是否写 patch report、是否镜像到工作目录。

## 一步出报告

```text
meta_info(action=report, workspaceId="...", writeToFile=true)
```

生成完整分析报告：ELF 统计、节区、动态符号、字符串、Rizin 函数、crypto 扫描和建议，可落盘到应用私有 reports 目录。

## 一键深度分析与审计（可选支线）

想跳过手动取证循环，或先判断目标加固/混淆状态时：

```text
static_analyze_ai      # AI 自动取证循环出结构化报告（dynamic_analyze_ai 的静态对等）
agent_api(action=roles) # 子代理角色与工具白名单，独立上下文专职取证
system_logs(action=snapshot)  # 远程读应用日志，排查工具报错
```

怀疑加固/混淆/反调试时，先跑只读网关拿证据再下判断：

```text
packer_api      # 壳与厂商标记、段熵、入口点异常
obfusc_api      # CFF 扁平化检测；deflatten 重建候选真实边（只到候选，不当定论）
antidebug_api   # 导入/字符串/detour 三级证据
import_api      # 导入符号→源库溯源
jni_api         # RegisterNatives 动态注册表还原
strdecrypt_api  # 加密字符串定位与试解
```

30 项只读审计工具（ELF 结构/链接、JNI-NDK 画像、字符串与加密常量、补丁校验、APK 审计、证据清单）见 [工具速查表](Tool-Cheatsheet)。

## 批量流水线（事务模式）

```text
meta_info(action=batch, transactional=true, steps=[...])
```

事务模式执行前会为涉及的 `workspaceId + editSessionId` 自动创建 snapshot，任何一步失败自动 rollback 到事务前快照——自动化脚本推荐用这个模式，而不是散装连发。

---

进阶：[Tunnel 与进阶能力](Tunnel-And-Advanced)
