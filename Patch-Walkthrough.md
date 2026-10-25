# 实战：一次完整的补丁流程

[典型逆向工作流](SO-Reverse-Workflow)是命令参考，本页是**跟做版**：以「修改 SO 里的一个字符串」为主线，从打开文件到导出产物一步步走完。工具参数细节随时用 `meta_info(action=describe, tools=["<工具名>"])` 查。

主线一句话：

```
so_open → search_strings → read_hexdump → session_open → edit_hex → diff_so → build_so
```

## 第 0 步：确认环境

```
meta_info(action=health)       # rizin / lief 应为 available: true, loadStatus: "loaded"
so_open(action=list)           # 看看工作目录里有什么
```

如果 health 不对，先解决环境问题再看 [常见问题排查](Troubleshooting)。

## 第 1 步：打开目标 SO

```
so_open(path="libtarget.so")
```

记下返回里的 `workspaceId`——后面所有工具都要带它。APK 内的 SO 用 `so_open(action=list)` 返回的规范路径（形如 `apk:App.apk!lib/arm64-v8a/libtarget.so`），**不要手写**，手写路径格式不对会报 `SO_NOT_FOUND`。

## 第 2 步：找到要改的东西

以改字符串为例：

```
search_strings(prefix="version too low", regex=false)
```

命中结果里带地址与所在 section。想看字节现场（比如改之前确认周围有什么）：

```
read_hexdump(...)
```

记下命中地址。搜索字节串（比如定位一条指令）用 `search_bytes`，四种 pattern 写法见[速查表](Tool-Cheatsheet)。

## 第 3 步：开编辑会话（不要跳过）

```
session_open
```

所有编辑工具都要求 `editSessionId`。会话的意义是**可回退**：snapshot、undo/redo、rollback、audit 全部挂在这里，直接改裸文件是给自己挖坑。

## 第 4 步：做修改

### 案例 A：改字符串

字符串替换必须**等长或更短**——新字符串放不下原空间，不能占用后面不属于它的字节。放短的部分用 `\0` 填充，保持 C 字符串语义不变。用 `edit_hex` 按地址做字节级替换。

### 案例 B：改指令（如 nop 掉一条跳转）

```
edit_asm(dryRun=true, ...)   # 先试跑
```

看 dryRun 返回的汇编结果和寻址，确认无误再去掉 dryRun 真正写入。写前再跑一把 `patch_length_guard`，确认补丁长度对目标指令槽是 fits / fits_with_fill（附架构 nop 填充建议），而不是 too_long。两条纪律：

1. 汇编补丁**不会自动搬移后续代码**——改变指令长度会踩坏后面的函数，所以要么等长覆盖，要么明确知道边界内安全。
2. 改前先 `session_history(action=snapshot, label="改前存档")`，花不了几秒，救得了命。

## 第 5 步：校验再导出

```
session_history(action=check)   # 会话完整性校验
patch_apply_verify              # 应用后复核：入口/节表/重定位目标一致性与 W+X 增量（pass/warn/fail）
diff_so                         # 逐条核对补丁记录与 byte diff，确认没有多余改动
build_so                        # 构建
```

`build_so(action=list)` 查看历史产物。导出文件在应用外部文件目录，界面日志显示路径；每次构建同时生成 `*.patch-report.json`（edit session、offset、原始字节、新字节、asm 文本、输出文件 checksum）——**拿 patch report 和你的 diff_so 记录对一遍**，确认导出的就是你以为的东西。

设置页可配置冲突策略（自动改名/覆盖）、是否写 patch report、是否镜像到工作目录。

## 第 6 步：装回验证

把导出的 SO 替换回原位置（或打回 APK），在目标环境跑一遍核心路径。只做静态 diff 不等于功能验证。

## 出错了怎么办

| 现象 | 处置 |
| --- | --- |
| 改错了 | `session_history(action=rollback, snapshotIndex=-1)` 回到最近快照，或 `undo` |
| 想批量做多处修改 | 用 `meta_info(action=batch, transactional=true, steps=[...])`——任何一步失败自动回滚到事务前快照 |
| 汇编结果和预期不符 | 说明 dryRun 起作用了，检查寻址模式（thumb/arm64、PC 相对偏移）再写 |
| 分析流程乱了想重来 | `so_close` 后重新 `so_open`，工作区是可丢弃的 |

## 一个实用习惯

分析到一半想给别人看结论，别截图，直接：

```
meta_info(action=report, workspaceId="...", writeToFile=true)
```

生成完整分析报告（ELF 统计、节区、符号、字符串、函数、crypto 扫描和建议），落盘后直接分享文件。
