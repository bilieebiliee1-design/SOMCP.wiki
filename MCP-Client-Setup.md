# 连接 MCP 客户端

SOMCP 通过 **Streamable HTTP** 暴露 MCP 服务。本页讲清楚端点地址、token 认证方式，以及如何接进 AI 客户端。

## 端点地址

服务默认监听端口 `8000`，MCP 路径固定为 `/mcp`：

```text
# 同一局域网，从电脑/其他设备访问手机（绑定 0.0.0.0 时）
http://192.168.x.x:8000/mcp

# 手机本机调试
http://127.0.0.1:8000/mcp
```

绑定地址在设置里改：`0.0.0.0` 允许局域网访问，`127.0.0.1` 仅本机访问。改完需**重启服务**生效。

### 用 adb 端口转发（无需同一局域网）

电脑通过 USB 连着手机时，最稳妥的方式是端口转发，然后始终用本机地址访问：

```powershell
adb forward tcp:8000 tcp:8000
# 之后客户端连这个地址即可
http://127.0.0.1:8000/mcp
```

## Token 认证

**出厂默认开启 token 访问控制**。两种方式任选：

1. **URL 里带 token**：主界面「MCP 链接」复制出来的地址默认已含 token，直接填进客户端。
2. **请求头带 token**（推荐，避免 token 出现在 URL 日志里）：

   ```text
   Authorization: Bearer <设置页里的 token>
   ```

设置页里可以重新生成 token，也可以复制一份 header token 客户端配置，减少把 token 放 URL 的情况。

## 接入客户端（通用步骤）

大多数 MCP 客户端（支持 Streamable HTTP / remote 类型的）配置逻辑相同：

1. 新建一个 MCP server，类型选 **HTTP / Streamable HTTP / remote**。
2. URL 填 `http://<手机IP>:8000/mcp`（或 adb forward 后的 `http://127.0.0.1:8000/mcp`）。
3. 如需鉴权，加请求头 `Authorization: Bearer <token>`。
4. 连接成功后 `tools/list` 会返回工具列表。

> 具体某个客户端的图形界面配置项名称可能不同（Claude Desktop、各类 IDE 插件、Web AI 客户端等），但本质都是「填 URL + 可选 header」。

## lean 工具模式与工具发现

为降低 LLM 初始化上下文成本，SOMCP 默认 **lean 模式**：只暴露核心、底层网关与 meta 工具，完整能力靠 `meta_info` 按需发现。

```text
meta_info(action=help)          # 使用指引
meta_info(action=tools)         # 当前暴露的工具
meta_info(action=describe, tools=["edit_asm", "build_so"])  # 指定工具详情
meta_info(action=workflows)     # 推荐调用顺序
meta_info(action=capabilities)  # 真实能力面：supported / partial / missing
meta_info(action=suggest, workspaceId="...")
meta_info(action=errors)        # 错误码语义
meta_info(action=health)
```

`tools/list` 返回的 `_meta.fullToolCount` 是当前内置工具总数（84 个，分组见 [工具速查表](Tool-Cheatsheet)）。

在设置页「工具暴露」里可以调整：lean tools 开关、自适应 lean、禁用工具列表、工具结果字符上限、工具调用频率限制。

## 并发与重试

`so_open`、`search_bytes`、`analyze_*`、`read_disasm` 等重型工具受**全局并发闸门**保护。自动化客户端应**串行调用**；遇到 `SERVER_BUSY` 时按返回里的 `retryAfterMillis` 重试同一请求，不要并发猛打。

## 分页

大体量结果（反汇编、字符串、函数列表）会分页返回，把响应里的 `pagination.nextCursor`（形如 `page:...`）传给：

```text
meta_info(action=continue, cursor="page:...")
```

## 能力面真相：health / status

```text
system_control(action=status)
```

返回运行时信息：APK 版本、设备 ABI、`nativeLibraryDir`、`librz_native.so` 大小/mtime/SHA-256 短指纹，以及各后端（含 `emulation.setup`）的真实可用性——**这是判断设备上到底跑的是不是最新包、某个后端能不能用的权威来源**，不要凭工具是否存在就假设可用。
