# Tunnel 与进阶能力

基础工作流见 [典型逆向工作流](SO-Reverse-Workflow)；本页覆盖公网访问、APK 内 SO、动态分析与特殊后端。

## Cloudflare Tunnel：把手机服务暴露到公网

手机自己无法证明"公网一定能访问进来"——需要 Tunnel 或其他外部探测配合。SOMCP 内置 Cloudflare Tunnel 支持：

- **quick tunnel**：免账号，临时地址，适合快速验证。
- **named tunnel**：需 Cloudflare 账号与配置，可固定展示你自己的 HTTPS 公网地址。
- 支持 keepalive、状态统计、重连退避；认证失败会**停止重连并提示更新 token**，不会无脑重试。

设置项（应用内「Cloudflare Tunnel」分区）：quick/named 模式、目标端口、协议、IP 版本、日志等级、keepalive、重连退避。

## APK 内的 SO

除了独立 `.so`，SOMCP 支持直接处理 APK 内 `lib/<abi>/*.so`：

- APK 内 SO 使用**流式扫描与按需提取**，不会全量解包。
- 分析页可一键释放工作区、索引缓存和已结束的 Blutter 数据。
- `apk_analyze` 独立解析本地 APK：ZIP 条目、Manifest 格式、DEX 头、ABI/SO、资源与 v1 签名文件，不依赖外部桥接。

## 动态分析（加载到内存 → 执行 → AI 分析）

与静态分析彼此独立的一条链路，共用同一编排层：

```text
dynamic_api(action=capabilities)   # 先查 unidbg / frida 真实可用性
dynamic_api(action=dispatch, backend=unidbg, op=unidbg_session_open, targetFunction="JNI_OnLoad")
dynamic_api(action=dispatch, backend=unidbg, op=unidbg_session_call, targetFunction="JNI_OnLoad")
dynamic_analyze_ai(function="JNI_OnLoad")   # 把寄存器/内存 dump/hook 记录喂给 AI 出报告
```

两个后端的能力边界要分清楚：

- **unidbg（模拟执行）**：无需真机。`emulate_call` / `emulate_dump` 及 `unidbg_session` / `unidbg_batch` / `unidbg_debug` / `unidbg_memory` 系列工具。**只有 64 位 ABI 完整可用**（32 位缺 `libunicorn.so`）；库缺失时 `system_control(action=status)` 的 `emulation.setup` 标注 `requires-extra-install`，`emulate_*` 返回 `EMULATOR_UNAVAILABLE` 并说明原因。
- **frida（真机 hook）**：`dynamic_api` 的 frida 族操作覆盖 `frida_status` / `frida_sessions` / `frida_open` / `frida_close` / `frida_hook` / `frida_call` / `frida_read` / `frida_write` / `frida_replace`（Interceptor.replace，替换体为 JS 片段）/ `frida_modules` / `frida_script`（agent 内 eval 任意 JS）/ `frida_backtrace`。**frida-server / frida-gadget 不随 APK 内置**，需 root 设备单独安装；未就绪时 `dynamic_api(action=capabilities)` 的 `status.fridaAvailable` 如实返回 `false`。frida-server 端口在设置「限制」页「Frida 端口」配置（默认 27042，1–65535），单次调用显式传 `port` 仍可覆盖。

## Flutter AOT 分析（Blutter）

`flutter_blutter(action=inspect|analyze|status|result|cancel|packages|prune)` 提供**完全离线**的 Flutter AOT 快照分析：

- 内置 Flutter **3.44.2–3.44.7 / Dart 3.12.2** arm64 Blutter Runner，其他版本返回明确的不支持信息，不会硬猜。
- 详细兼容性规则见源码仓库 `docs/blutter-backend.md`。

## APK MCP 桥接（MT 管理器）

可选能力：桥接 MT 管理器侧边栏的 APK MCP 功能，把其工具合并进 SOMCP 的工具列表（设置项：APK MCP URL、自动探测、工具合并、转发超时）。依赖 MT 管理器侧功能在线并保持后台运行。

注意：处理 `.so` 文件请始终从 `so_open` 走原生工具链，**不要**用 `mt_apk_*` 桥接工具分析 SO。

## 底层聚合网关

大量底层 API 通过聚合网关 + capability registry 暴露，避免工具数量爆炸。核心 4 个：

```text
rizin_api(action=capabilities|command|analyze|functions|cfg|xrefs|search_bytes|crypto|esil|diff|asm|disasm)
lief_api(action=capabilities|parse|list|patch_address|add_export|remove_symbol|build|fix_sections|report)
unidbg_api(action=capabilities|status|call|dump)
xanso_api(action=capabilities|status|fix_sections)
```

专项只读网关 6 个（`action=capabilities` 同样适用，`notCovered` 如实标注未实现项）：

```text
packer_api      # 加固/壳静态指纹（44 条厂商特征 + 段熵 + 入口异常）
obfusc_api      # 控制流混淆检测 + deflatten 候选边重建
antidebug_api   # 反调试/反 hook 三级证据
import_api      # 导入符号→源库溯源（.gnu.version_r）
jni_api         # JNI RegisterNatives 动态注册还原
strdecrypt_api  # 加密字符串定位/试解（scan/decrypt/hints）
```

---

回到：[教程首页](Home)
