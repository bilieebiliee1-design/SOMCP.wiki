# 快速上手

从安装 APK 到 MCP 服务跑起来，大约 5 分钟。

## 1. 下载并安装 APK

从 [GitHub Releases](https://github.com/bilieebiliee1-design/SOMCP/releases) 下载对应 ABI 的包：

| 包名 | 适用设备 |
| --- | --- |
| `SOMCP-<版本>-arm64-v8a.apk` | 常见 64 位手机（**绝大多数人选这个**） |
| `SOMCP-<版本>-armeabi-v7a.apk` | 老 32 位 ARM 设备 |
| `SOMCP-<版本>-x86.apk` / `x86_64.apk` | x86 模拟器或设备 |
| `SOMCP-<版本>-universal.apk` | 不确定 ABI 时用，体积最大 |

注意：`emulate_*` 模拟执行依赖的 unidbg 原生库**只在 64 位 ABI（arm64-v8a / x86_64）完整内置**，32 位包不含 `libunicorn.so`。要用模拟执行请装 64 位包。

如果之前装过旧版本，建议先卸载再装，避免 Android 继续加载旧的 native 库：

```powershell
adb uninstall com.soreverse.mcp
adb install app-arm64-v8a-release.apk
```

## 2. 首次启动

1. 打开 SOMCP，阅读并确认免责声明进入主界面。
2. 点 **选择目录**，授权一个包含 `.so` 或 `.apk` 的工作目录（通过系统文件选择器）。
3. 点 **启动**，MCP 服务开始运行（默认端口 `8000`）。
4. 在 **MCP 链接** 区域复制地址——默认复制出来的地址已带 token。

## 3. 权限说明

应用会用到这些权限，缺了会影响对应功能：

- **网络**：启动本地 MCP HTTP 服务。
- **通知**：前台服务必须有通知。
- **悬浮窗**：显示运行状态，点一下回到主界面。
- **WakeLock**：让服务在后台尽量保持运行。
- **电池优化豁免**：部分国产系统后台限制较强，长时间跑服务建议手动放开。

如果发现服务过一会儿就断，通常需要在系统设置里允许**自启动、后台活动、通知、悬浮窗**，并把电池策略改成不限制。

## 4. 验证服务正常

连上客户端后（见 [[MCP-Client-Setup|连接 MCP 客户端]]）执行：

```text
meta_info(action=health)
```

预期返回中 `nativeBackends` 的 rizin / lief 均为 `available: true, loadStatus: "loaded"`。

如果报 `dlopen failed: cannot locate symbol ...`，核对 `runtime.librzNative.sha256_16` 指纹是否等于你最新 APK 里的 `librz_native.so`——不等说明设备上跑的还是旧包。

## 5. 应用内置更新提醒

应用只通过 GitHub 正式 Releases 检测更新；普通提交、分支、draft 与 prerelease 不会触发提醒。存在校验资产（`SHA256SUMS` 或 `<apk>.sha256`）时，安装前会强制验证 SHA-256，校验文件仅从 GitHub 官方域获取。

---

下一步：[[MCP-Client-Setup|连接 MCP 客户端]]
