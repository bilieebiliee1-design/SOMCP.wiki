# 常见问题排查

按现象查。权威诊断永远是这三个调用，先跑再猜：

```
system_control(action=status)   # 设备上实际跑的包：版本、ABI、native 库指纹、emulation 可用性
meta_info(action=health)        # rizin / lief 后端是否加载成功
meta_info(action=errors)        # 错误码语义
```

## 连接类

### 客户端连不上 / 401

1. URL 必须带 `/mcp` 路径：`http://<手机IP>:8000/mcp`。
2. 出厂默认开启 token：用主界面「MCP 链接」复制的地址（自带 token），或加请求头 `Authorization: Bearer <token>`。token 被重新生成过的话，旧地址全部失效，去设置页复制新的。
3. 绑定地址是 `127.0.0.1` 时局域网访问不通——设置改 `0.0.0.0` 并**重启服务**。
4. 不在同一局域网/网络不稳时，用 USB 端口转发最稳：`adb forward tcp:8000 tcp:8000`，然后连 `http://127.0.0.1:8000/mcp`。
5. 公网访问不是手机自己能证明的，走 Cloudflare Tunnel（见 [Tunnel 与进阶能力](Tunnel-And-Advanced)）。

### 工具列表很短，说好的 84 个呢？

默认 **lean 模式**只广告核心、底层网关与 meta 工具，降低 LLM 初始化上下文成本。`tools/list` 返回的 `_meta.fullToolCount` 是内置总数；未广告的工具仍可直接调用，完整目录用 `meta_info(action=describe)` 发现。要关 lean 去设置页「工具暴露」。

### `SERVER_BUSY`

重型工具（`so_open`、`search_bytes`、`analyze_*`、`read_disasm` 等）受全局并发闸门保护。自动化客户端**串行调用**，收到 `SERVER_BUSY` 按响应里的 `retryAfterMillis` 等待后重试同一请求，不要并发猛打、不要换请求重试。

### 大结果被截断了

不是截断，是分页。把响应里的 `pagination.nextCursor`（形如 `page:...`）传给 `meta_info(action=continue, cursor="page:...")` 继续取，直到没有 nextCursor。

## 后端与环境类

### `dlopen failed: cannot locate symbol ...`

设备上跑的是**旧包**。核对 `system_control(action=status)` 里的 `runtime.librzNative.sha256_16` 是否等于你最新 APK 里的 `librz_native.so` 指纹——不等就卸载重装（`adb uninstall com.soreverse.mcp` 后装新包，避免 Android 继续加载旧 native 库）。

### `EMULATOR_UNAVAILABLE`（模拟执行不可用）

两种情况，`system_control(action=status)` 的 `emulation.setup` 会说明是哪种：

- **32 位包（armeabi-v7a / x86）**：不含 `libunicorn.so`（unicorn/QEMU 需要 `__uint128_t`，NDK 32 位工具链不提供）。用模拟执行请装 64 位包（arm64-v8a / x86_64）。
- 库在但不是正确的 unicorn2 JNI 桥：换官方 Release 包。

另外注意：官方 Release APK（v1.0.18+）已内置 unidbg 原生库，自己从源码构建的 Debug 包**不内置**，需按 README「从零构建」自行编译放入。

### `fridaAvailable=false`

frida-server / frida-gadget **不随 APK 内置**，需要在已 root 设备上单独安装。这是如实上报的能力边界，不是故障；没装 frida 就用 unidbg 后端做模拟执行。

### Flutter 分析报「不支持」

内置 Runner 只覆盖 **Flutter 3.44.2–3.44.7 / Dart 3.12.2 arm64**，其他版本返回明确的不支持信息、不会硬猜。确认目标 APK 的 Flutter 版本，详见 [Flutter AOT 分析](Flutter-Analysis)。

### 分析报 `SO_NOT_FOUND` 或路径打不开

不要手写路径。`so_open(action=list)` 返回的路径是规范形态（独立 SO 是文件名，APK 内 SO 形如 `apk:App.apk!lib/arm64-v8a/libx.so`），直接复制使用。目标必须在工作目录授权范围内。

### `SELF_ANALYSIS_FORBIDDEN`

你试图用 SOMCP 分析 SOMCP 自己的发布包（或让桥接工具这么干）。这是内置的自身产物保护，正常使用不会遇到——换别的目标。

## 服务与设备类

### 弹窗「应用完整性校验失败」

启动/运行中的完整性门禁命中威胁会弹这个窗，倒计时后退出。先看弹窗给出的具体原因（1.0.22 起按证据分支显示，不再笼统断言签名不一致）：

- **签名不一致**：装的是重打包/非官方包，换官方 Release 包。
- **签名一致但报运行环境风险**：环境探针命中——Xposed 系注入帧、ROM 级脱壳转储运行时（ArkOS/FART 系脱壳机）、/proc/self/maps 特征等。卸载对应模块或换干净环境。
- **用了应用隐藏类工具**：应用列表探测被裁剪/拒答时按 fail-closed 报威胁（`package visibility probe failed`），关掉隐藏功能再启动。

1.0.22 已修复两处正常设备误报（androidx 合并进 manifest 的 appComponentFactory、新版 ART 布局下的 CREATOR loader）。仍复现的，带 `system_control(action=status)` 输出与弹窗截图提 [issue](https://github.com/bilieebiliee1-design/SOMCP/issues)。

### 应用内更新装错了架构

1.0.22 起选包逻辑改为 ABI 定界 token 精确匹配（`x86` 不再落进 `x86_64`、`armeabi` 不再落进 `armeabi-v7a`），单包兜底只认名字里无 ABI 标记的通用包。仍装错说明版本太旧，先升到最新再重试更新。

### 服务跑一会儿就断

国产系统后台限制是主因。逐项检查：允许**自启动**、**后台活动**、**通知**、**悬浮窗**；把电池策略改成**不限制**并授予电池优化豁免；重要任务建议挂着 `adb forward` 的 USB 线跑。

### 停止服务卡死 / 启动报端口占用

先升级到最新版（停止隧道卡死的问题已在 1.0.16 修复）。端口被占时启动失败会有明确提示，换端口或找出占用方。

### 更新下载后安装中止

若 release 发布了校验资产（`SHA256SUMS` 或 `<apk>.sha256`），安装前会**强制**验证 SHA-256，校验文件只从 GitHub 官方域获取——获取失败或校验不匹配都会直接中止，这是防镜像投毒的设计，不是下载坏了。重试下载即可。

## 流程类

### 搜索结果为空，但我确定里面应该有

先区分「空结果」和「错误」：`search_strings(regex=true)` 用 Kotlin 正则，非法正则会返回**结构化错误**，不会被当作空结果吞掉。字节搜索写法先对照[速查表](Tool-Cheatsheet)的四种 pattern 格式，兼容写法（空格 + `??`）会自动规范化。

### 批量改了一半失败了

散装连发改出来的半成品自己回滚（`session_history(action=rollback, snapshotIndex=-1)`）。以后用事务模式：`meta_info(action=batch, transactional=true, steps=[...])`，执行前自动建快照，任何一步失败自动回滚。

### 想确认改动到底生效没有

`diff_so` 看当前会话的补丁记录与 byte diff；构建产物的 `*.patch-report.json` 里有逐条 offset、原始字节、新字节和 checksum；`session_audit` 看审计日志。三层证据对得上才算数。

---

还是解决不了？带上面三个诊断调用的输出去提 [issue](https://github.com/bilieebiliee1-design/SOMCP/issues)，别只贴一句「用不了」。
