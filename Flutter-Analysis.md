# Flutter AOT 分析（Blutter）

SOMCP 内置**完全离线**的 Flutter Android AOT 快照分析：不需要 Python、Git、CMake、Termux、独立 Runner 或任何远端服务，`libapp.so`、`libflutter.so`、符号和分析结果都不出设备。

入口是 `flutter_blutter` 一个工具，用 `action` 区分操作：

```
flutter_blutter(action=inspect)    # 指纹识别：目标是不是 Flutter、什么版本
flutter_blutter(action=analyze)    # 提交分析作业
flutter_blutter(action=status)     # 查作业状态
flutter_blutter(action=result)     # 取结果（分页）
flutter_blutter(action=cancel)     # 取消排队/运行中的作业
flutter_blutter(action=packages)   # 查看内置 Runner 清单
flutter_blutter(action=prune)      # 清理已结束的作业数据
```

## 版本边界（先看这个，免得白忙）

- 只支持 **Android arm64-v8a** 的 Flutter AOT。
- 正式发行版内置 **Flutter 3.44.2–3.44.7 / Dart 3.12.2** 的 Runner。Runner 匹配按 快照哈希 > engine revision > Dart 版本 打分：Flutter 3.44.1（Dart 3.12.1）与 3.44.2–3.44.7 共享同一快照哈希，可经快照哈希命中。
- 其他版本返回**明确的不支持信息**，不会硬猜近似结果——这是刻意设计，「大概像」的分析比没有更害人。错误体带 `supportedVersions` 与 `coverageHints`（指出应当用哪个 Flutter 版本重建 runner），不只是干巴巴一句「不支持」。
- 「历史版本已索引」不等于「已支持」，只有发布清单里实测通过的项目才算数。

具体兼容性规则（engine revision、snapshot hash、compressed pointers、分析模式等）见源码仓库 `docs/blutter-backend.md`。

## 标准流程

### 1. 确认目标是 Flutter AOT

```
apk_analyze(...)                        # 确认 APK 里有 lib/arm64-v8a/libapp.so 与 libflutter.so
flutter_blutter(action=inspect, ...)    # 指纹识别出 Flutter/Dart 版本
```

输入必须是**同一 ABI（arm64-v8a）**的 `libapp.so` 与 `libflutter.so` 两者，缺一不可。APK 内的 SO 直接给 APK 内路径即可，流式扫描按需提取，不会全量解包。

### 2. 提交并等待

```
flutter_blutter(action=analyze, ...)
flutter_blutter(action=status)
```

分析在**独立隔离进程**里执行（AIDL + 文件描述符传递），每个进程只跑一个作业，完成、取消、超时或崩溃后进程退出——不同 Dart VM 的全局状态不会互相污染，主进程只做提取、指纹识别、Runner 选择和结果校验。

排队太久的作业可以 `action=cancel`。

### 3. 取结果

```
flutter_blutter(action=result)
```

结果带分页，大包按 cursor 继续取。会产出对象、类、函数等符号信息，可以衔接后面的静态分析流程（`so_open` 打开 `libapp.so` 做反汇编/搜索时，Blutter 结果提供 Flutter 侧语义）。

### 4. 收尾

分析页可一键释放工作区、索引缓存和已结束的 Blutter 数据；`action=prune` 单独清理已结束作业的结果。设备空间紧张时清一下。

## 能力边界速记

| 问题 | 答案 |
| --- | --- |
| 支持 32 位 Flutter 应用吗 | 不支持，只做 arm64-v8a |
| 支持我手上的 Flutter 3.7 / 3.19 老包吗 | 不支持，只内置 3.44.2–3.44.7 / Dart 3.12.2 |
| 需要联网吗 | 不需要，全离线，不查任何在线数据库 |
| 需要 root 吗 | 不需要 |
| 大文件会 OOM 吗 | 解析走映射优先（mmap）+ 流式落盘，主进程堆峰值与库体积解耦；runner 结果文件上限 512 MiB，内存不足报 `INSUFFICIENT_MEMORY`，不会静默吞成无结果 |
| 会被上传什么 | 什么都不会，`libapp.so`/`libflutter.so`/符号/结果都不出设备 |
| 改过 engine 的自编版本 | 返回明确的不支持原因，不硬跑 |

设置页「Blutter」分区可查看内置 Runner 清单与精确兼容性规则。
