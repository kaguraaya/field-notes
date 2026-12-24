# ColorOS 17：Google Play 商店在软重启后回退的故障分析

> 单设备真机案例 | OnePlus 13T（PKX110）| ColorOS 17.0.2.300(CN01) | 2026-12-24
>
> 当前故障已恢复；首次触发异常恢复状态的原因尚未确定。本报告不是适用于所有 ColorOS 设备的通用修复指南。

## 摘要

我的国行 ColorOS 17 设备上，Google Play 商店多次从桌面消失，重新安装仅能短暂恢复。我检查后发现，`com.android.vending` 仍然存在，但实际使用的代码路径已由 `/data/app` 中的完整更新版 APK 切换至 ROM 内置的 `GooglePlayServicesUpdater.apk`（约 25 KB）。

通过三轮同设备、同类软重启的对照实验，我确认本次回退由 ColorOS PackageManager 的 **special safe mode** 执行。该模式在 `persist.sys.boot_monitor.mode=pms_restore` 时启用，使用内置系统包并跳过更新 APK。

我在受控条件下一次性清空残留的恢复属性后，特殊安全模式未再次启用。第二轮发现旧版本 APK 的重复扫描问题，通过正常更新解决；第三轮软重启后，Play Store 的版本号、实际 APK 路径及大小均保持不变，无需修改内核或持续拦截厂商恢复机制。

**核心结论：** 可以确认本案的直接回退机制及使故障反复发生的异常状态，但尚不能证明是哪一次系统事件、哪个程序或哪种 Root 模块首次触发了该属性。

## English abstract

The Google Play Store on my China-region OnePlus 13T disappeared repeatedly, although the package `com.android.vending` remained registered. Three controlled soft-reboot trials showed that ColorOS PackageManager's special safe mode, while `persist.sys.boot_monitor.mode=pms_restore` was set, selected a 25,247-byte built-in stub instead of the fully installed APK.

A one-time clearing of the existing recovery flag on a stable device prevented the observed rollback. An interim downgrade arose from duplicate package scanning; a subsequent normal update resolved it. The final soft reboot preserved version 54.3.08 (versionCode 85430800), its installation path, and its 112,888,907-byte APK.

The first writer of the recovery flag and its original trigger remain unknown. A KernelSU service-stop timeout occurred in all three trials, including the successful ones, so it cannot alone explain the rollback. This is a single-device case study, not a universal patch or an endorsement of permanently suppressing OEM recovery mechanisms.

## 1. 现象与测试环境

### 1.1 故障表现

- Play Store 桌面入口消失，但 `pm` 仍能查询到包名。
- 多次重新安装后症状再次出现。
- 其他应用尝试调用 Play Core 的更新或完整性检查服务时，出现服务不可用的日志。
- 故障出现前不一定有整机重启，但 Android Framework 可能已经在原内核会话内重新启动。

### 1.2 环境

| 项目 | 配置 |
| --- | --- |
| 设备 | OnePlus 13T（PKX110） |
| ROM | 国行 PKX110_17.0.2.300(CN01) |
| Android | 17 / SDK 37 |
| Root | 临时 Root；日志显示使用 KernelSU 的模拟软重启流程 |
| 相关运行时 | Zygisk 环境，Vector-SR v1.2（3140）与 OnyxZygisk v1.09（399）模块目录存在、未标记禁用 |
| OEM 监控 | `boot_monitor_service` 正常运行 |

整个实验中，我保持现有模块配置不变。模块目录的启用标志和相关进程的存在，并不证明两个独立的 Zygisk 实现同时注入，更不足以直接认定冲突。

## 2. 初步定位与既有工作

相似症状曾出现在国行一加相关社区。更直接的参考是 [ColorOS-Google-Play-Store-Guard](https://github.com/BHLuotianyi/ColorOS-Google-Play-Store-Guard)。该项目报告了一加 13、国行 ColorOS 17 上因 `pms_restore` 触发的 Play Store 回退，并提供属性监控、本地备份及自动恢复等保护策略。

该项目提供了本次研究的起点。我没有直接安装其模块，而是用以下只读检查验证是否属于同一类故障：

```sh
su
pm path com.android.vending
getprop persist.sys.boot_monitor.mode
getprop init.svc.boot_monitor_service
ls -lh "$(pm path com.android.vending | head -n 1 | cut -d: -f2)"
```

故障现场：

| 检查项 | 实测结果 |
| --- | --- |
| 活跃 APK | `/product/priv-app/GooglePlayServicesUpdater/GooglePlayServicesUpdater.apk` |
| APK 大小 | 约 25 KB |
| 恢复属性 | `pms_restore` |
| 启动监控服务 | `running` |

进一步检查 `/proc/uptime`、`sys.system_server.start_count` 与 DropBox，发现内核已运行超过四天，System Server 启动计数为 3，并存在此前的运行时重启记录。由此区分了“内核重启”与“Android Framework 重启”。

这些证据说明本案不是简单的网络连接或桌面图标问题：活跃 APK 本身发生了切换。

## 3. 诊断方法

为避免一直在故障发生后重装，我采用短时后台采集与控制变量的方式复现。

### 3.1 诊断工具

调查过程中，我编写了独立的 Shell 采集器 v0.1，核心能力如下：

- 约每 0.5 秒采集恢复属性、启动完成状态、System Server/Zygote PID 及启动计数；
- 约每 2 秒采集 Play Store 实际代码路径和 APK 尺寸；
- 持续读取 main、system、events、crash Logcat，使用文件轮转限制日志大小；
- 记录软重启前后的系统、包管理器状态与相关 DropBox 记录；
- 输出关键日志摘要以及原始诊断归档，最长采集 15 分钟；
- 不主动修改系统属性、不发起重启、不安装应用、不清除系统日志。

诊断工具通过 Shell 语法检查和模拟采集/导出测试，并用于本报告三轮真机实验。我还制作过本地 APK 自动恢复脚本作为备用方案，但只完成模拟验证，未作为最终解决方案使用。

本公开报告不包含完整日志或脚本文件。可复现所需的核心检查命令、实验变量与关键日志均已列出。

### 3.2 实验变量

三轮均使用现有 KernelSU 模拟软重启方式，保持 ROM、设备及模块配置不变。

| 轮次 | 实验条件 | 目的 |
| --- | --- | --- |
| A | 保留已存在的 `pms_restore` | 捕获原有故障 |
| B | 一次性清空恢复属性 | 验证回退与属性之间的关系 |
| C | 属性依旧为空，正常更新 Play Store | 验证版本冲突处理后可正常保留新版 |

通过 boot ID 保持一致、内核运行时间连续增长，以及 System Server 启动计数增加判断三轮均为运行时重启，而非整机重启。

## 4. 实验结果

以下时间线以各轮软重启动作为起点，使用相对时间及脱敏日志。日志中省略了不影响判断的进程编号、完整 APK 随机目录和其他标识，保留原始消息的核心内容。

### Trial A：保留异常恢复状态

软重启前使用完整的 Google Play 54.3.08，versionCode 85430800，APK 112,888,907 字节，恢复属性已存在。

| 相对时间 | 观察结果 |
| --- | --- |
| T+0 s | KernelSU 开始模拟软重启 |
| T+6.8 s | 等待系统服务停止超时 |
| T+8.4 s | BootMonitorClient 报告 System Server died |
| T+9.4 s | PMS 初始化特殊安全模式：pms_restore，enabled=true |
| T+9.6 s | 切换至 ROM 内置 Play Store 系统包 |
| T+10.4 s | 过滤 /data/app 中的正常更新包 |
| T+12 s 左右 | 查到系统占位 APK，25,247 字节 |

关键日志摘录：

```text
PackageManager: Special safe mode boot snapshot: mode=pms_restore, enabled=true, packages=[...]
PackageManager: Enabled system package for special safe mode: package=com.android.vending, dataVersion=84181430, systemVersion=82275402
PackageManager: Update system package com.android.vending code path from [...] to /product/priv-app/GooglePlayServicesUpdater; Retain data and using new
PackageManager: Filtered data package for special safe mode: package=com.android.vending, path=[...]
PackageManager: Preserving invalid data package for special safe mode: package=com.android.vending, path=[...]
```

注：软重启前正在使用的版本为 85430800，但 PMS 日志中的恢复候选数据版本为 84181430；这是相互不同的观察值，提示此前已有遗留包状态，不能人为合并成同一版本。

本轮确认 OEM 的特殊安全模式主动使用系统底包并跳过正常更新包。这不等于卸载了整个包，且日志说明部分原数据包目录被保留。

首次进入恢复模式的时间不在采集窗口中——测试前属性已经存在。

### Trial B：清除残留状态

设备运行稳定、重新安装完整 Play Store 后，我启动采集并确认：

```text
sys.boot_completed=1
persist.sys.boot_monitor.mode=pms_restore
```

本轮执行一次受控的系统属性变更：

```sh
setprop persist.sys.boot_monitor.mode ""
```

> **注意：** 这不是只读操作，也不是官方推荐的通用修复。该恢复状态覆盖多个系统应用，可能承担真正的故障恢复功能。只有确认现有异常状态残留、设备稳定、重要资料已备份时，才考虑此类单次操作；不要在启动循环或未知恢复模式下照搬，不要为执行命令而禁用 SELinux。

属性清空后等待约 56 秒再进行软重启。整个观察窗口中未检测到异常属性重新出现。

| 相对时间 | 观察结果 |
| --- | --- |
| T+0 s | KernelSU 开始模拟软重启 |
| T+6.5 s | 再次出现相同服务停止超时 |
| T+8.2 s | 再次收到 System Server died 报告 |
| T+9.3 s | PMS 特殊安全模式关闭 |
| T+10.5 s | 新版 Play Store 的数据目录被判定为重复包并删除 |
| T+13 s 左右 | 完整旧版 41.8.14（84181430）生效，63,596,250 字节 |

关键日志：

```text
PackageManager: Special safe mode boot snapshot: mode=, enabled=false, packages=[]
PackageManager_MultiTaskDealer: Failed to scan [...]: Application package com.android.vending already installed. Skipping duplicate.
PackageManager: Deleting invalid package at [...]
```

被删除的目录正是该轮重启前 54.3.08 的安装目录，而旧版完整 APK 被重新识别。这暴露了上轮特殊恢复遗留的版本协调问题：系统不再回退至 25 KB 占位包，但会接受保留的旧 APK。

重复扫描的确发生；至于为何先接受旧版本，可能涉及包设置、扫描顺序或 OEM 恢复时的目录保留策略。我没有检查私有 PMS 实现或包数据库，因此不把其中任何一种推测当作确定的内部原因。

### Trial C：正常更新后再次验证

在属性持续为空的基础上，我把商店正常更新到 54.3.08，保持全部模块配置，再进行同类软重启。没有再次执行清空属性的命令，没有手动删除 `/data/app` 目录。

| 相对时间 | 观察结果 |
| --- | --- |
| T+0 s | KernelSU 开始模拟软重启 |
| T+6.1 s | 第三次出现等待服务停止超时 |
| T+8.0 s | 再次收到 System Server died 报告 |
| T+8.9 s | PMS 特殊安全模式关闭 |
| T+9.0 s | PMS 判定完整更新版优于内置系统底包 |
| T+12.5 s 左右 | 包管理服务恢复，APK 路径与大小不变 |
| T+16 s 左右 | 检测到系统启动完成 |

关键日志：

```text
PackageManager: Special safe mode boot snapshot: mode=, enabled=false, packages=[]
PackageManager: Failed to scan /product/priv-app/GooglePlayServicesUpdater: Package com.android.vending at /product/priv-app/GooglePlayServicesUpdater ignored: updated version 85430800 better than this 82275402
```

第二条尽管是警告级别，实际说明系统选择了更高版本的更新包而忽略底包。

重启前后核对：

| 指标 | Before | After |
| --- | --- | --- |
| versionName | 54.3.08-24 | 54.3.08-24 |
| versionCode | 85430800 | 85430800 |
| APK 字节数 | 112,888,907 | 112,888,907 |
| 当前代码路径 | 同一 /data/app 安装目录 | 不变 |
| 最后更新时间 | 更新时刻 | 不变 |
| 包状态 | installed=true, hidden=false, suspended=false | 不变 |
| 恢复属性 | 空 | 空 |
| System Server 启动计数 | 5 | 6 |

## 5. 对照实验汇总

| 指标 | Trial A | Trial B | Trial C |
| --- | --- | --- | --- |
| KernelSU stop wait 超时 | 有 | 有 | 有 |
| System Server died 报告 | 有 | 有 | 有 |
| 重启前恢复属性 | pms_restore | 由 pms_restore 清空 | 空 |
| 重启后恢复属性 | pms_restore | 空 | 空 |
| PMS 特殊安全模式 | 开启 | 关闭 | 关闭 |
| 重启前 Play Store | 54.3.08 | 54.3.08 | 54.3.08 |
| 重启后 Play Store | 22.7.54 占位包 | 41.8.14 完整旧版 | 54.3.08 完整新版 |
| 重启后 APK 字节数 | 25,247 | 63,596,250 | 112,888,907 |
| 结果 | 故障复现 | 主要故障解除，版本仍回退 | 验证通过 |

在同一设备上，清除恢复属性前后表现出现明确差异。后两轮虽然复现了 KernelSU 超时及 System Server died 报告，但属性没有重新出现。

因此，**软重启及其超时不是本实验中足以单独触发 `pms_restore` 的条件**。反复回退更符合已有恢复信号在 PMS 初始化时持续生效的解释。

## 6. 根因分析

### 6.1 已确认的直接机制

PMS 的特殊安全模式根据 `pms_restore` 启用恢复名单，将 Play Store 切换到内置系统包，并过滤完整更新版。国行 ROM 的内置底包为 25 KB 占位程序，因此表现为桌面图标消失及 Play Core 服务不可用。

第一轮日志实际列出的候选包不止 Play Store：

```text
com.android.vending
com.heytap.cloud
com.oplus.appdetail
com.heytap.browser
com.heytap.accessory
com.coloros.systemclone
com.heytap.market
```

其中至少 Play Store、云服务、应用详情组件、浏览器与系统软件商店存在恢复候选启用或过滤更新包的具体记录。仅在名单中出现不代表该包一定发生降级，更不能据此断定数据丢失。

### 6.2 最符合证据的深层解释

最合理的假设是：先前一次 Framework 重启或异常启动触发了 ColorOS 的应用包恢复状态，但该持久化状态在设备恢复稳定后仍然存在，可能是退出条件未满足、状态清理未发生，或 OEM 恢复策略有意保持该状态。因此，只重新安装 Play Store 并不能防止下一次 PMS 初始化时再次回退。

AOSP 的系统属性文档支持 `persist` 属性用于跨重启保留的通用语义；它不提供 ColorOS 私有属性的首次设定条件或退出机制。

### 6.3 尚不能确认的原始触发源

| 假设 | 评价 |
| --- | --- |
| 此前的异常或人为 Framework 重启触发 OEM 恢复机制 | 有历史重启记录，符合已知现象；首次状态写入未被捕获 |
| 临时 Root 软重启与 OEM 恢复生命周期存在兼容性问题 | 值得调查，但同样流程的后两轮未触发恢复属性 |
| KernelSU 服务停止超时直接造成回退 | 三轮全有超时，而仅首轮回退到占位包，不支持其为充分条件 |
| OnyxZygisk、Vector-SR 或其他模块导致首次故障 | 未隔离模块，无因果证据 |
| Play Store 自身升级失败、网络或桌面隐藏 | 实测 PMS 切换代码路径的证据不支持这些为本案主要原因 |

历史 DropBox 中的 SYSTEM_RESTART/SYSTEM_SERVER 只能说明运行时重启发生过。受控软重启同样可能产生 died 报告和厂商 crash 文本；缺少有效崩溃栈时，不能认定发生非人为 Java/Native 崩溃。Java crash 属性为空也不能直接解释为崩溃计数等于零。

## 7. 最小修复方案与复查方式

我没有采用长期拦截 OEM 恢复机制的做法，实际步骤是：

1. 保留现场，确认属性与占位包路径。
2. 在设备稳定时恢复完整可信的 Play Store，并通过短时诊断采集记录状态。
3. 单次清除已确认的残留异常属性，不关闭启动监控服务。
4. 使用同类软重启验证特殊安全模式关闭。
5. 发现完整旧版后，通过正常包更新解决版本协调问题。
6. 再进行一次软重启，验证当前 APK、版本、路径及属性一致。

修复后不需要常驻轮询，不需要永久 Root、修改内核、刷 boot/init_boot、改写系统分区、绑定挂载 Play Store 底包，或手动编辑包数据库。

只读复查：

```sh
su
printf 'mode=[%s]\n' "$(getprop persist.sys.boot_monitor.mode)"
pm path com.android.vending
dumpsys package com.android.vending | grep -E 'codePath=|versionName=|versionCode='
ls -lh "$(pm path com.android.vending | head -n 1 | cut -d: -f2)"
```

如果模式为空，当前 APK 位于正常更新目录且版本完整，就不需要继续清空属性或安装防回退模块。dumpsys 同时显示内置包和更新包是可能的，应结合 `pm path` 确认实际活跃版本。

如果复发，建议首先采集从空值到 `pms_restore` 的变化和写入前后的系统日志。这比重复证明既知的 PMS 回退机制更有价值。确有系统启动故障时，不应强行跳过 OEM 恢复机制。

## 8. 局限与后续工作

- 仅对一台设备、一个 ROM 版本进行三轮顺序实验；不代表其他设备或系统版本的普遍表现。
- 未获取 ColorOS 私有 `boot_monitor_service` 或 PMS 扩展实现，首次属性写入及状态退出条件无法精确归因。
- 采集进程在各轮软重启后提前结束，关键 PMS 初始化窗口仍被捕获，并有结束快照；并非全程无间断日志。
- 未验证整机重启、OTA、长期复发情况，也未全面测试 Play Integrity、Google 账号、Play Store 登录和下载等功能。
- 备用自动恢复脚本只完成模拟测试，不作为已在真机证实的方案。

此次验证证明的是 **当前异常回退已解除、完整更新版经过一次最终软重启能够保留**，不是永久根治所有 ColorOS 软重启异常。

## 9. 参考资料与说明

- [BHLuotianyi/ColorOS-Google-Play-Store-Guard](https://github.com/BHLuotianyi/ColorOS-Google-Play-Store-Guard)：提供同类故障的早期公开线索及持续防回退策略。
- [AOSP — Add system properties](https://source.android.com/docs/core/architecture/configuration/add-system-properties)：持久化属性一般语义。
- [AOSP — Read bug reports](https://source.android.com/docs/core/tests/debug/read-bug-reports)：运行时重启及错误日志的一般背景。
- [AOSP — SystemServer.java](https://android.googlesource.com/platform/frameworks/base/+/adb9ce4ffe87c91cd0cc35ac1d30bc17ce316661/services/java/com/android/server/SystemServer.java)：System Server 启动计数相关定义。
- [AOSP — logcat（Android 15 分支参考）](https://android.googlesource.com/platform/system/logging/+/refs/heads/android15-s1-release/logcat/logcat.cpp)：日志采集与轮转参数。

本报告以我自己设备上的原始日志为主要证据，外部项目提供可验证的假设，并非厂商官方故障认定。出于隐私考虑，本文仅提供与结论相关的脱敏日志与实验数据，未公开完整 Logcat、DropBox 归档或随机包目录。

欢迎基于其他 ColorOS 版本复现时提供脱敏的属性变化、PMS 启动快照、实际 APK 路径及新旧版本信息，尤其是首次写入恢复属性的证据。请区分已观测事实与推测。
