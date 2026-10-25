# SOMCP 使用教程

SOMCP 是一个运行在 Android 手机上的**本地 SO 逆向 MCP 服务器**：通过 Streamable HTTP 暴露 MCP 工具，让 AI 客户端（或任何 MCP 兼容工具）直接在手机上完成 ELF 结构分析、Rizin 反汇编、LIEF 修复/重写、补丁会话、构建导出等工作，全程离线、不依赖 Python 运行环境。

- 最低系统：Android 8.0（API 26）
- 当前版本线：`1.0.23`（工具与参数以设备上 `meta_info(action=tools)` 返回为准）
- 许可证：AGPL-3.0
- 源码与发布：[GitHub Releases](https://github.com/bilieebiliee1-design/SOMCP/releases)

> 本工具只适合分析自己有权处理的文件。第三方二进制文件的逆向、修改和再分发可能受法律、协议或平台规则限制。

## 教程目录

| 页面 | 内容 | 适合谁 |
| --- | --- | --- |
| [快速上手](Quick-Start) | 安装 APK、授权目录、启动 MCP 服务、权限与保活 | 首次使用者 |
| [连接 MCP 客户端](MCP-Client-Setup) | 端点地址、token 认证、adb 转发、lean 工具模式与工具发现 | 要把 SOMCP 接入 AI 客户端的人 |
| [典型逆向工作流](SO-Reverse-Workflow) | 打开 → 分析 → 搜索 → 编辑会话 → 补丁 → 校验 → 导出的完整流水线 | 做 SO 分析/补丁的人 |
| [实战：一次完整的补丁流程](Patch-Walkthrough) | 跟做版：改字符串/改指令两条主线，从打开到导出一步步走 | 第一次动手打补丁的人 |
| [工具速查表](Tool-Cheatsheet) | 84 个内置工具分组速查、关键参数与自动化纪律 | 所有人，尤其自动化/LLM 调用者 |
| [Flutter AOT 分析](Flutter-Analysis) | Blutter 流程、版本边界、离线架构与能力速记 | 分析 Flutter 应用的人 |
| [常见问题排查](Troubleshooting) | 连接、后端、服务、流程四类问题按现象排查 | 出问题的人（都会用上） |
| [Tunnel 与进阶能力](Tunnel-And-Advanced) | Cloudflare Tunnel、APK 内 SO、动态分析（unidbg/frida）、Blutter、APK MCP 桥接 | 需要公网访问或进阶后端的人 |

## 30 秒了解能力面

- **Rizin 原生后端**：函数分析、CFG、xref、crypto 扫描、ESIL、字节搜索、反汇编/汇编。
- **LIEF 原生后端**：ELF 解析、section 读写、section header 重建、符号修改、地址 patch。
- **编辑会话**：snapshot、rollback、undo、redo、check、audit、persist，改坏了随时回退。
- **构建导出**：自动改名/覆盖、patch report、多输出变体、镜像到工作目录。
- **完全离线 Flutter AOT 分析**：内置 Flutter 3.44.2–3.44.7 / Dart 3.12.2 arm64 Blutter Runner（3.44.1 经快照哈希兼容命中）。
- **加固 / 混淆 / 反调试静态网关**：`packer_api` 壳与厂商标记指纹、`obfusc_api` 控制流混淆检测与去扁平化、`antidebug_api` 反调试/反 hook 证据、`import_api` 导入符号溯源、`jni_api` JNI 动态注册映射、`strdecrypt_api` 加密字符串辅助解密。
- **只读审计批（30 项）**：ELF 结构与链接不变量、JNI/NDK 画像、字符串与加密常量指纹、补丁只读校验、APK 签名/ZIP/ABI 审计与证据清单，全部不写文件。
- **84 个内置 MCP 工具**，默认 lean 模式只暴露核心 + 底层网关 + meta 工具，完整能力通过 `meta_info(action=describe)` 发现。

## 出问题了先看

```text
system_control(action=status)   # 运行时状态：APK 版本、ABI、native 库指纹、emulation 可用性
meta_info(action=health)        # 后端健康：rizin/lief available/loadStatus
meta_info(action=errors)        # 结构化错误码语义
```
