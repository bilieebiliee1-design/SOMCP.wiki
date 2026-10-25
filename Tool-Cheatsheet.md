# 工具速查表

全部 84 个内置 MCP 工具按用途分组列出。准确数量以 `tools/list` 返回的 `_meta.fullToolCount` 为准；具体参数以 `meta_info(action=describe, tools=["<工具名>"])` 返回为准——**本表只帮你定位工具，不要照抄参数**。

默认 lean 模式只广告核心、底层网关与 meta 工具，未广告的工具仍可直接调用；设置页「工具暴露」可调整。

## 工作区与入口

| 工具 | 用途 |
| --- | --- |
| `so_open` | 一切 SO/ELF 任务的入口：`action=list` 列出工作目录里的目标；`path=...` 打开并创建 workspace；`action=open_url, url=...` 下载 http(s) 上的 SO 再打开。后续工具都要用它给的 `workspaceId` |
| `so_close` | 关闭工作区，释放资源 |
| `apk_analyze` | 独立解析本地 APK：ZIP 条目、Manifest、DEX 头、ABI/SO、资源与 v1 签名文件 |
| `flutter_blutter` | Flutter AOT 分析入口（见 [Flutter AOT 分析](Flutter-Analysis)） |
| `workspace_overview` | 工作区总览：架构/节区/符号/安全要点概要视图 |
| `workspace_export` | 导出工作区 SO 字节（base64 + sha256 + 架构），默认 32 MiB 上限，`maxBytes` 可调 |
| `cache_clear` | 清空引擎扫描/分页缓存 |

## 分析（Rizin 后端）

| 工具 | 用途 |
| --- | --- |
| `analyze_elf` | ELF 概览：`view=stats` 统计 / `view=full` 全量 / `view=list` 列表 |
| `analyze_functions` | Rizin 函数枚举 |
| `analyze_cfg` | 控制流图 |
| `analyze_xrefs` | 引用关系（谁调用了我 / 我调用了谁） |
| `analyze_crypto` | 加密算法特征扫描（AES/RC4/常量表等） |
| `analyze_esil` | ESIL 表达式分析 |
| `analyze_outline` | 函数结构速览：分支/调用/数据引用，不输出完整反汇编 |
| `analyze_string_xrefs` | 字符串交叉引用（哪些代码引用了这个字符串） |

## 审计与画像（30 项只读批，全部不写文件）

T1 批次加入的纯只读审计工具，定位「文件本身声明了什么」，为判断加固、混淆、链接质量提供证据；不执行目标、不写字节（写入仍走 `edit_hex` / `edit_asm`）。重型项（字节账本、编码普查、crypto 指纹、ABI 覆盖、apply 复核）标 `heavy` 受并发闸约束。

### ELF 结构与链接（10）

| 工具 | 用途 |
| --- | --- |
| `elf_abi_profile` | e_ident/OSABI/e_flags 与架构标志位解码，输出原始值与语义 |
| `elf_byte_ledger` | 字节账本：每个区间由哪个节/段消费，列空洞、重叠、越界（PT_LOAD 覆盖其映射节区不计重叠） |
| `elf_section_anomaly` | 节区异常：空名/零长/W+X/重名/越界/非 2 幂对齐 |
| `elf_phdr_invariants` | 程序头不变量：filesz≤memsz、offset/vaddr 对齐同余、PT_LOAD 重叠与 vaddr 顺序、PT_TLS 对齐 |
| `elf_dynamic_tags` | 全量 DT_* 逐条解码（含 ANDROID_*/RELR/VERDEF/VERNEED），字符串标签经 DT_STRTAB 反解 |
| `elf_dt_flags` | DF_*/DF_1_* 置位证据与 eagerBinding 汇总 |
| `elf_hash_tables` | SysV/GNU hash 桶链长度统计与空桶计数 |
| `elf_reloc_census` | 按类型/节聚合重定位普查，暴露未知类型 |
| `dt_needed_resolve` | DT_NEEDED 闭包，对已打开工作区按 SONAME/文件名对账（missing 仅指无已打开工作区提供，不证明设备上不存在） |
| `symbol_visibility_audit` | 按 visibility/binding 汇总导出面，单列隐藏导出与 weak 未定义引用 |

### JNI / NDK 画像（4）

| 工具 | 用途 |
| --- | --- |
| `jni_mangle_codec` | Java_* 符号与类/方法/签名双向编解码（含 _1/_2/_3 转义；长名只编参数描述符，不含返回类型） |
| `android_ident_note` | 解码 .note.android.ident 的 SDK/NDK/build number |
| `ndk_toolchain_fingerprint` | clang/GCC 版本串 + sanitizer/LTO/rust 痕迹，逐条附证据，无依据如实报 unknown |
| `libcxx_variant` | libc++_shared/静态 STL/legacy 判定与异常/RTTI 提示（以 DT_NEEDED 与 dynsym 为证） |

### 字符串与加密（7）

| 工具 | 用途 |
| --- | --- |
| `str_encoding_census` | ASCII/UTF-8 多字节分布 + 非执行段 UTF-16LE 原始扫描 + 重复字面量排行 |
| `str_literal_classes` | 字面量分类：URL/IP:port/绝对路径/base64 形态/十六进制/格式化串/Java 描述符/包名/UUID/SQL/版本号 |
| `crypto_const_fingerprint` | AES/SM4 S-box、ChaCha/Salsa σ、Blowfish P 数组、DES IP 表逐字节匹配（TEA δ 明示为弱指标） |
| `crypto_hash_constants` | MD5 T 表、SHA-1/256 初值与 K 表、CRC-32 多项式、FNV/xxHash64/MurmurHash3 常数 |
| `net_endpoint_extract` | URL/host/port 提取与协议分类 |
| `file_path_roots` | 绝对路径按根目录归类，单列 /proc/self/maps 等反分析面 |
| `env_property_keys` | 形似系统属性/环境变量的键名（字符串形态判定，不证明调用点） |

### 补丁只读校验（4）

| 工具 | 用途 |
| --- | --- |
| `patch_cave_finder` | 可执行空洞候选 + 三重安全约束（在可执行 PT_LOAD 内/无重定位目标落入/不含入口点），只读 |
| `patch_length_guard` | 补丁长度对目标指令槽 fits/fits_with_fill/too_long 判定，附架构 nop 填充建议 |
| `patch_apply_verify` | 应用后复核：字节差异、入口/节表/程序头数量/重定位目标集合/W+X 增量，驱动 pass/warn/fail |
| `code_padding_caves` | 枚举可复用填充空洞（零/nop/int3）与大小 |

### APK 审计（4）

| 工具 | 用途 |
| --- | --- |
| `apk_sig_verify` | 解析并校验 APK v2/v3 签名块：按规范重算分块内容摘要并用签名块内嵌证书公钥验证签名，摘要与签名分维度报 verdict |
| `apk_cert_info` | 签名块证书 + META-INF PKCS#7 证书的主体/颁发者/算法/有效期/指纹 |
| `apk_zip_anomaly` | ZIP 异常：重复项/路径穿越/本地头落入 CD 区/加密位/未知压缩方法/stored .so 未 4096 对齐/cdSize 不一致 |
| `apk_abi_coverage` | 按 ABI 分组 SO 并逐个解析位宽/架构/SONAME，报缺失 ABI、32/64 对称性与 SONAME 冲突 |

输入闸门与 `apk_analyze` 同口径：路径白名单、512 MiB 上限、内存闸与自产工件拒绝。

### 证据（1）

| 工具 | 用途 |
| --- | --- |
| `evidence_manifest` | 可复现证据清单：工作区输入 sha256、分析 scope、claims 原样登记 + 自校验 SHA-256 |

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
| `dynamic_api` | 动态分析编排：`action` 为 `capabilities` / `dispatch` / `status` / `roots` / `methods` / `analyze`；`op` 覆盖 unidbg_session 族（open/call/dump/registers/trace/close）与 frida 族（status/sessions/open/close/hook/call/read/write/replace/modules/script/backtrace）。frida_call 数字按 int、`0x…` 转 ptr、字符串走 pointer 传参 |
| `dynamic_analyze_ai` | 把动态运行证据（寄存器现场、内存 dump、hook 记录）喂给 AI 出结构化报告 |
| `packer_api` | 加固/壳静态指纹：44 条厂商标记（壳文件名直判为最强信号）、逐段熵、入口点异常、非标准段名；overall clean/suspected/protected，guidance 要求运行时 dump 复核 |
| `obfusc_api` | 控制流混淆：CFG 结构化 CFF 检测（dispatcher + 扁平化因子 + bogus edge 比例）与 `deflatten` 候选真实边重建；结论只到候选边（`verdict=candidates_only`），不把猜测写成已还原 |
| `antidebug_api` | 反调试/反 hook 三级证据：import（ptrace/inotify/fork 等）/ string（TracerPid、/proc/self/* 等）/ code_pattern（x86-64 detour 跳板），risk 按证据累进，none 也明说只是静态未发现 |
| `import_api` | 导入符号→源库溯源：`.gnu.version_r` 精确归属；缺版本表降级 heuristic 且 evidence 明写「库名不是来源证明」 |
| `jni_api` | JNI 动态注册还原：`scan` 遍历 RegisterNatives 三指针表（name/signature/fnPtr 三重约束）/ `resolve` 按方法名/描述符/类名/fnPtr 检索 |
| `strdecrypt_api` | 加密字符串辅助解密：`scan` 定位密文候选 / `decrypt` 全量单字节变换扫描 + 多字节 XOR/RC4 试解 / `hints` 手工路线；置信度分级并明示重复密钥 XOR 等已知失效模式 |

`action=capabilities` 是每个网关**真实能力面**的来源（supported / partial / missing），不要凭工具存在就假设可用。

## 构建与报告

| 工具 | 用途 |
| --- | --- |
| `build_so` | 构建导出补丁后的 SO（`action=build` 构建，`action=list` 查看历史产物），同时生成 `*.patch-report.json` |
| `diff_so` | 查看当前编辑会话的补丁记录与 byte diff |
| `analysis_report` | 一步出完整分析报告（ELF 统计、节区、动态符号、字符串、Rizin 函数、crypto 扫描与建议），可落盘 |

## AI 与子代理

| 工具 | 用途 |
| --- | --- |
| `static_analyze_ai` | 静态深度分析 AI：自动取证循环（so_open → analyze_functions → analyze_cfg → analyze_xrefs → analyze_crypto → analysis_report）出结构化 Markdown 报告，`dynamic_analyze_ai` 的静态对等入口 |
| `agent_api` | 子代理网关：`roles` / `run` / `capabilities`；独立上下文的专职取证代理，白名单只读取证工具，永不含 edit_*/build_so/session_*/app_config |

## 系统与配置

| 工具 | 用途 |
| --- | --- |
| `system_control` | 运行时状态：APK 版本、设备 ABI、`librz_native.so` SHA-256 短指纹、emulation 真实可用性——判断设备上跑的是不是最新包的权威来源 |
| `system_logs` | 应用日志：`snapshot` / `clear`，500 行环形缓冲，支持子串过滤与 recent-limit，远程排查服务与工具错误 |
| `app_config` | 读写应用设置（绑定地址、鉴权、隧道 token 等安全字段不允许远程修改） |
| `meta_info` | 元工具：`help` / `tools` / `describe` / `workflows` / `capabilities` / `suggest` / `errors` / `health` / `report` / `continue`（分页）/ `batch`（事务批量） |

## 自动化三条纪律

1. **串行调用**：`so_open`、`search_bytes`、`analyze_*`、`read_disasm` 等重型工具受全局并发闸门保护，遇 `SERVER_BUSY` 按响应里的 `retryAfterMillis` 重试同一请求，不要并发猛打。
2. **分页要收口**：大结果带 `pagination.nextCursor` 时，用 `meta_info(action=continue, cursor="page:...")` 继续，直到取完。
3. **批量用事务模式**：`meta_info(action=batch, transactional=true, steps=[...])` 会在执行前自动建快照，任何一步失败自动回滚——比散装连发安全。
