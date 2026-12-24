# ColorOS 17 Google Play 商店反复消失
## 故障根因分析、真机对照实验与修复报告

- 日期：2026 年 12 月 24 日（实验时间线以各轮软重启动作为起点，使用相对时间）
- 对象：一加 13T（PKX110），国行 ColorOS 17.0.2.300(CN01)，Android 17（SDK 37）
- 环境：临时 Root、KernelSU 系软重启流程；保留现有 Root 实现及模块配置
- 研究状态：当前故障已恢复，三轮真机实验完成；首次触发异常恢复信号的原因待查
- 范围：Google Play 商店（`com.android.vending`）的异常回退与版本保留，不包括 Play Integrity、账号、网络或其他功能的全面验证

---

## 1. 摘要

我的一加 13T 上，Google Play 商店会在没有整机重启的情况下反复从桌面消失，重新安装只能暂时恢复。使用包管理器查询时，包名 `com.android.vending` 依然存在，但实际使用的 APK 变为 ROM 内置的约 25 KB 占位程序，导致依赖 Play Store 的应用无法找到更新和完整性检查服务。

我先检索了社区资料和开源方案，对设备做了只读检查，然后编写诊断脚本，完成三轮真机对照实验，确认直接原因是 ColorOS 的特殊安全模式（special safe mode）：PackageManager 在初始化时读取持久化系统属性 `persist.sys.boot_monitor.mode=pms_restore`，对特定系统应用启用回退策略，主动使用系统底包并跳过位于 `/data/app` 的更新版 APK。

最有可能的深层原因是：此前某次系统框架重启或异常启动被 ColorOS 启动监控机制判定为需要应用包恢复，而该持久化恢复信号未在系统恢复正常后及时退出、被残留或重新保留，形成“商店恢复后再次软重启便回退”的循环。当前证据充分支持残留状态是反复消失的主要原因，但尚不足以确定第一次写入该属性的进程、时刻及判定条件。不能仅凭临时 Root、KernelSU 超时或 Zygisk 存在就断定其为首次触发源。

我最终采用的方案不是永久拦截厂商自救功能，而是在设备运行稳定时一次性清除异常恢复属性，然后通过正常的应用更新流程恢复完整 Google Play。最终一次软重启后，Play Store 的版本号、版本代码、APK 路径和字节数均保持不变，且特殊安全模式明确处于关闭状态。无需修改内核、启动镜像、系统分区或 Zygisk 模块，也不需要引入长期常驻守护程序。

## 2. 问题背景与边界

### 2.1 可观察症状

- Google Play 商店反复“凭空消失”，部分情况下没有主动进行完整手机重启。
- 之前也出现过桌面图标消失、包管理器仍能查询到 `com.android.vending`、无法启动商店的情况。
- 重装完整 APK 可以恢复商店，但故障还会出现。
- 我使用的是临时 Root，不打算修改内核，所以优先追求能验证的最小修复，而非直接修改系统框架或使用高风险拦截。

### 2.2 环境与相关模块

| 项目 | 信息 |
|---|---|
| 手机 | OnePlus 13T / PKX110 |
| ROM | PKX110_17.0.2.300(CN01) |
| Android | 17，SDK 37 |
| Root | 临时 Root；实验日志显示 KernelSU `ksud` 模拟软重启 |
| OnyxZygisk | v1.09（399），模块目录未标记 disable |
| Vector-SR | v1.2（3140），模块目录未标记 disable |
| 系统恢复服务 | `boot_monitor_service` 运行中 |

模块目录未标记禁用仅表示配置状态，不等价于两个独立的 Zygisk 运行时一定同时接管 Zygote。我虽然观察到 `zygisk-ptrace64`、`zygiskd64`、`VectorDaemon` 等记录，但没有证据证明存在重复注入冲突。

## 3. 从外部信息到可验证假设

我最初检索了 V2EX、一加社区、其他手机社区及 GitHub 等公开来源。旧论坛存在国行一加设备安装 Play Store 后没有桌面图标，以及其他品牌手机重启后商店消失的报告。这些仅说明症状并非孤例，不能直接作为本设备 Android 17 故障的根因证据。

最有价值的线索是 GitHub 项目 [BHLuotianyi/ColorOS-Google-Play-Store-Guard](https://github.com/BHLuotianyi/ColorOS-Google-Play-Store-Guard)。其作者说明测试环境为一加 13、ColorOS 17.0.0.103(CN01)，描述的核心机制为：

1. 厂商启动监控服务在异常启动或框架重启后可能设置恢复属性。
2. PMS 读取恢复属性，并将特定系统应用切换回 ROM 内置版本。
3. Play Store 在国行 ROM 中的底包可能仅为很小的占位 APK，因此应用图标和可调用服务消失。
4. 项目尝试持续清除该属性，并通过本地备份、绑定挂载及条件性重装提供保护。

我阅读了该仓库的 README、`watcher.sh`、`apply_fix.sh`、`daemon.sh`、`customize.sh`。它提供了很好的故障假设，但仓库规模较小，也没有公开首次属性写入的完整原始日志。因此我没有直接安装该模块，也没有把它的说法当作结论。

源码审阅还发现，一个已有备份的安装分支可能保留旧 APK 而更新版本号元数据，使备份版本与期望版本不一致。其每 0.1 秒轮询属性、绑定挂载系统占位包、每 10 秒检查重装等策略也不是本次最小修复所必需。因此我优先用自己的真机证据验证实际机制。

有关系统属性的通用机制，AOSP 文档指出 `persist` 前缀用于需要跨重启保持的属性。这支持“恢复状态残留”的解释，但不证明 ColorOS 私有属性的具体写入条件。

## 4. 初始真机检查：从图标问题定位至 APK 回退

我先保留了故障现场，没有立即重装或重启，然后在手机终端以 Root 执行只读检查：

```sh
su
pm path com.android.vending
ls -lh "$(pm path com.android.vending | head -n 1 | cut -d: -f2)"
getprop persist.sys.boot_monitor.mode
getprop init.svc.boot_monitor_service
logcat -b all -d | grep -iE 'pms_restore|boot_monitor|com.android.vending|GooglePlayServicesUpdater' | tail -n 100
```

实际返回：

| 检查项 | 结果 |
|---|---|
| 当前使用 APK | `/product/priv-app/GooglePlayServicesUpdater/GooglePlayServicesUpdater.apk` |
| APK 体积 | 约 25 KB |
| 恢复属性 | `pms_restore` |
| 监控服务 | `running` |
| 服务调用 | `BIND_UPDATE_SERVICE`、`BIND_EXPRESS_INTEGRITY_SERVICE` 找不到对应服务 |

此时已可排除单纯的桌面图标隐藏或网络问题为商店消失的主要解释：正常 APK 并非只是启动失败，而是系统当前使用的代码路径确实变成了占位包。

随后我检查了 Android 的运行时重启状态：

```sh
cat /proc/uptime
getprop sys.system_server.start_count
getprop sys.boot.reason
getprop ro.boot.bootreason
pidof system_server
dumpsys dropbox | grep -iE 'system_server|SYSTEM_BOOT|SYSTEM_RESTART|SYSTEM_LAST_KMSG' | tail -n 40
```

结果显示内核已连续运行超过四天，`sys.system_server.start_count=3`，DropBox 中有此前的 `SYSTEM_RESTART` 和 `SYSTEM_SERVER` 记录。这说明整机没有重启不代表 Android Framework 未重启：内核可以保持运转而 System Server、Zygote 重新启动。

`sys.boot.reason=reboot,userrequested` 描述的是当前内核启动相关原因，不足以判定后续每一次 Framework 重启的原因。`sys.system_server.crash_java` 在后续测试中为空，也不能将其解释成明确的“Java 崩溃次数为零”。

## 5. 工具开发与诊断策略调整

排查过程中，我先制作了一个备用的用户空间自动修复脚本，随后把重点转为直接复现故障，进行短时诊断和受控实验。每轮实验结束后，我先审阅日志，再确定下一轮变量。

### 5.1 备用恢复脚本 v0.1

文件：`ColorOS-PlayStore-Repair-v0.1.sh`。

- 以 Root 用户空间 Shell 运行，不修改内核、boot 镜像、真实系统分区、SELinux 或厂商恢复属性。
- 保存正常 Play Store 的 APK 集合，支持分包，记录 SHA-256。
- 60 秒检查一次包状态；识别明确的系统占位包，并等待系统稳定后尝试恢复本机备份。
- 恢复限频，每小时最多尝试一次；通过 package 安装会话使用 `-r`，不主动清理应用数据。
- 已执行 Shell 语法检查及模拟测试：备份、占位包恢复、损坏备份拒绝和限频通过。
- 我没有在真机上验证自动恢复，因此它仅作为备用方案，最终修复不依赖它。

### 5.2 诊断脚本 v0.1

文件：`ColorOS-SoftReboot-Diag-v0.1.sh`。

诊断工具自身不发起重启、不清理 Logcat、不修改恢复属性、不重新安装应用。通过独立后台进程记录到私有目录，再将分析摘要和原始日志导出到 Download。

| 采集项目 | 设计方式 |
|---|---|
| System Server PID、Zygote、日志服务 PID | 约每 0.5 秒采样，记录变化 |
| `persist.sys.boot_monitor.mode`、启动完成、恢复服务 | 约每 0.5 秒采样 |
| Play Store APK 路径及尺寸 | 约每 2 秒检查；框架重启时允许包服务暂时不可用 |
| Logcat | main/system/events/crash 持续采集，原生日志轮转 |
| 前后快照 | ROM、系统版本、uptime、boot_id、包版本等 |
| 异常历史 | 停止时收集选定 DropBox 标签和最终 Logcat 环形缓冲 |
| 运行上限 | 15 分钟，日志文件有轮转限制 |
| 输出 | TXT 关键记录、TAR.GZ 原始日志压缩包 |

脚本通过了 Shell 语法检查和模拟的属性/APK 路径变化、后台采集、停止与导出测试。之后三轮真机实际采集到了 PMS 初始化的关键窗口。采集进程在各轮重启后提前停止（约在软重启动作后 17–19 秒），但现场日志已覆盖决定性的包扫描窗口，并有结束时快照作补充；这不代表每一次软重启都能完整无缝采集。

## 6. 三轮真机对照实验

### 6.1 实验设计

- 同一台设备、同一 ROM、相同类型 KernelSU 软重启，保持模块配置不变。
- 通过 `boot_id` 不变及 uptime 单调增长、System Server 启动计数变化，验证测试进行的是运行时软重启而非整机重启。
- 第一轮保留既有异常属性，作为复现组。
- 第二轮将属性从异常值改为空，作为关键对照组。
- 第三轮在属性仍为空时更新 Play Store，判断此前版本降级是否是恢复遗留问题，并验证正常升级能跨软重启保留。
- 这些是顺序进行的单设备复现实验，不是随机化、多设备统计实验；不能泛化到所有 ColorOS 版本或推断故障发生概率。

统一采集命令：

```sh
su
sh /sdcard/Download/ColorOS-SoftReboot-Diag-v0.1.sh start
# 等待 READY，使用原来的 Root 管理器执行软重启。
# 桌面恢复后，等待约 30 秒；重新打开终端取得 Root。
su
sh /sdcard/Download/ColorOS-SoftReboot-Diag-v0.1.sh stop
```

### 6.2 第一轮：保留异常属性，成功复现

| 相对时间 | 关键事件 |
|---|---|
| T−47 s | 完整 Play Store 54.3.08，versionCode=85430800，APK 112,888,907 字节；属性已经为 pms_restore；System Server 启动计数 3 |
| T+0 s | KernelSU 开始模拟软重启 |
| T+6.8 s | KernelSU 报告等待服务停止超时 |
| T+8.4 s | BootMonitorClient 收到 System Server died 类型报告 |
| T+9.4 s | PMS 读取 pms_restore，特殊安全模式开启 |
| T+9.6 s | PMS 注册 Play Store 为恢复候选，启用系统占位包并切换代码路径 |
| T+10.4 s | 正常安装在 /data/app 的 Play Store 更新包被特殊安全模式过滤 |
| 约 T+12 s | pm path 指向系统占位包，实际大小 25,247 字节 |
| 约 T+104 s | 结束快照确认商店仍为占位包，属性仍存在；启动计数 4 |

Logcat 关键摘录（时间已换算为相对时间，部分路径省略）：

```text
T+9.4 s PackageManager: Special safe mode boot snapshot: mode=pms_restore, enabled=true
T+9.6 s PackageManager: Enabled system package for special safe mode: package=com.android.vending
T+9.6 s PackageManager: Update system package com.android.vending code path ... to /product/priv-app/GooglePlayServicesUpdater; Retain data and using new
T+10.4 s PackageManager: Filtered data package for special safe mode: package=com.android.vending
T+13.3 s PackageManager: Preserving invalid data package for special safe mode: package=com.android.vending
```

这一轮将开源仓库的分析假设变成了本设备的直接事实：是 PMS 在特殊安全模式下切换了完整更新包与系统底包，而不是 Google Play 自己卸载，也不是网络或账号问题。

同时注意：这里不是简单永久删除整个应用。日志表明厂商恢复流程会保留部分旧数据包/安装目录，应用包名继续存在。

### 6.3 第二轮：一次性清除恢复属性，再软重启

我先重新安装完整 Play Store、启动采集，并确认系统正常运行。然后进行了本次唯一关键的系统配置改动：

```sh
setprop persist.sys.boot_monitor.mode ""
```

当前执行的是一次性受控清空，不是定期拦截。该属性涉及多个系统包的故障恢复，因此不应在真实启动循环或系统仍不稳定时随意清除；我没有关闭 `boot_monitor_service`、修改 SELinux 或更改内核。

| 相对时间 | 关键事件 |
|---|---|
| T−83 s | Play Store 54.3.08，112,888,907 字节；属性仍为 pms_restore |
| T−56 s | 采样首次观察到属性从 pms_restore 变为空 |
| T+0 s | 开始同类 KernelSU 模拟软重启 |
| T+6.5 s | 再次出现等待服务停止超时 |
| T+8.2 s | 再次收到 System Server died 报告 |
| T+9.3 s | PMS 特殊安全模式关闭，恢复名单为空 |
| T+10.5 s | 54.3.08 的数据安装目录被视为重复包并删除 |
| 约 T+13 s | 当前 APK 路径回到 /data/app，63,596,250 字节 |
| 约 T+92 s | 属性仍为空，当前版本 41.8.14（84181430）；启动计数 5 |

关键日志：

```text
T+9.3 s PackageManager: Special safe mode boot snapshot: mode=, enabled=false, packages=[]
T+10.5 s PackageManager_MultiTaskDealer: Failed to scan ...: Application package com.android.vending already installed. Skipping duplicate.
T+10.5 s PackageManager: Deleting invalid package at ...
```

被删除的路径就是本轮重启前 54.3.08 的完整 APK 安装目录。与此同时，第一轮被特殊安全模式保留的旧安装路径被重新识别为 41.8.14。由此可判断：商店不再回退到占位包，但是之前异常恢复遗留的新旧数据 APK 目录仍造成版本匹配冲突。

可能的内部解释包括持久化包设置与当前安装路径不同步、数据包目录扫描顺序、恢复期间保留旧 APK 的策略等。我没有读取 PMS 私有实现、`packages.xml` 或其快照，因此不能精确断定哪一个内部原因导致先接受旧版本。

重要反证：与第一轮相同的软重启超时及 died 报告仍然出现，但没有重新产生 pms_restore；因此不能把这两项单独认定为该恢复属性的充分触发条件。

### 6.4 第三轮：验证正常版本更新与重启后保留

在第二轮属性保持为空的基础上，我把 Play Store 正常更新至 54.3.08，然后保持原有环境再次进行软重启。没有重复清除系统属性，也没有安装守护模块、手动删除 /data/app 目录或修改系统底包。

| 相对时间 | 关键事件 |
|---|---|
| T−54 s | Play Store 更新完成，版本 54.3.08 |
| T−21 s | 采集开始；属性为空；当前 APK 112,888,907 字节；启动计数 5 |
| T+0 s | KernelSU 开始模拟软重启 |
| T+6.1 s | 再次出现等待服务停止超时 |
| T+8.0 s | BootMonitorClient 再次收到 died 报告 |
| T+8.9 s | PMS 特殊安全模式关闭，名单为空 |
| T+9.0 s | PMS 确认更新版本 85430800 优于系统底包 82275402，忽略底包 |
| 约 T+12 s | 包服务恢复，更新版 APK 路径和大小与重启前一致 |
| 约 T+15 s | 监控观察到 sys.boot_completed=1 |
| 约 T+109 s | 结束快照；属性为空、版本不变；启动计数 6 |

关键日志：

```text
T+8.9 s PackageManager: Special safe mode boot snapshot: mode=, enabled=false, packages=[]
T+9.0 s PackageManager: Failed to scan /product/priv-app/GooglePlayServicesUpdater: Package com.android.vending ... ignored: updated version 85430800 better than this 82275402
```

第二条虽为 W 级日志，但在本场景中是正常的版本选择结果：完整更新包优于底包，系统选择保留更新 APK。没有发现第一轮的占位包回退或第二轮针对该商店的重复 APK 删除。

最终重启前后验证：

| 指标 | 重启前 | 重启后 |
|---|---|---|
| versionName | 54.3.08-24 | 相同 |
| versionCode | 85430800 | 85430800 |
| APK 字节数 | 112,888,907 | 112,888,907 |
| 路径 | /data/app 下本轮更新目录 | 完全相同 |
| lastUpdateTime | 更新时刻 | 相同 |
| 已安装、隐藏、暂停状态 | installed=true, hidden=false, suspended=false | 相同 |
| 恢复属性 | 空 | 空 |
| 启动次数 | 5 | 6 |
| boot_id | 原内核 boot_id | 相同 |

这轮确认应用安装、版本与包管理状态在软重启后保持。包状态正常不等于商店的全部功能都已实测，能否正常打开和下载，我会在日常使用中继续确认。

### 6.5 三轮对照结果综合

| 指标 | 第一轮 | 第二轮 | 第三轮 |
|---|---|---|---|
| 重启前属性 | pms_restore | pms_restore，测试中一次性清空 | 空 |
| 重启后属性 | pms_restore | 空 | 空 |
| PMS 特殊安全模式 | 开启 | 关闭 | 关闭 |
| KernelSU waitsys 超时 | 有 | 有 | 有 |
| BootMonitorClient died 报告 | 有 | 有 | 有 |
| 重启前 Play Store | 54.3.08 | 54.3.08 | 54.3.08 |
| 重启后 Play Store | 22.7.54 系统占位包 | 41.8.14 完整旧版本 | 54.3.08 完整版本 |
| APK 字节数 | 25,247 | 63,596,250 | 112,888,907 |
| 结果 | 成功复现消失 | 修复主要故障，发现版本遗留问题 | 正常通过 |

图示：

```text
PMS 恢复属性存在 → 启用特殊安全模式 → 跳过数据 APK → 占位包（25,247 B）
                    ↓ 一次性清空
属性为空 → 正常 PMS 扫描 → 先恢复遗留旧 APK（63,596,250 B）
                    ↓ 正常更新
属性仍为空 → 正常软重启 → 保留完整更新版（112,888,907 B）
```

## 7. 根因分析：区分机制、状态与原始触发

### 7.1 直接机制（已确认）

ColorOS PMS 扩展中的 special safe mode 是商店回退的执行机制。它根据启动恢复模式选择名单中的系统应用，启用旧底包、过滤数据分区更新包。在这台国行设备上，Google Play 系统底包恰好是占位 APK，因而回退的对外表现比正常系统应用降级更严重：桌面图标消失、Play Core 相关服务找不到。

这是来自本设备日志的结论，不再依赖 GitHub 仓库的文字推测。

### 7.2 持续反复消失的主因（强证据）

持久化属性 `persist.sys.boot_monitor.mode` 在测试开始前已处于异常值，并在第一轮软重启后保持不变；安装完整 Google Play 无法消除该属性。第二轮仅清除残留值后，经历同样的软重启和服务超时却没有再次进入特殊安全模式；第三轮继续保持稳定。

最符合三轮实验的解释是异常恢复状态的生命周期与系统实际恢复完成状态没有正确同步，导致旧信号持续生效。它可能是厂商恢复流程退出机制缺失、异常状态清理未执行，或者厂商机制有意保持该模式直到某种正常启动/恢复条件满足。我没有拿到 ColorOS 私有服务的源码，因此不能断言这是厂商已确认的程序缺陷。

### 7.3 首次触发源（推测，非定论）

| 假设 | 支持证据 | 反证/局限 | 评估 |
|---|---|---|---|
| 之前真实的 Framework 异常或软重启被厂商恢复逻辑判定为异常 | 此前存在 SYSTEM_RESTART/SYSTEM_SERVER 事件；之前内核连续运行数日、System Server 启动计数已为 3；开源仓库同类表现 | 没有捕获首次属性写入；DropBox 的 crash 文本也可能来自人为软重启 | 优先调查，较有可能 |
| 临时 Root/KernelSU 模拟软重启的生命周期与厂商恢复逻辑存在兼容性问题 | 同类软重启确实会重启 Zygote/System Server，且每轮有 waitsys 超时；公开项目也关注 LKM 场景 | 后两轮相同流程未重新产生属性；仅超时不能解释第一轮的属性 | 合理，但未证实 |
| ColorOS 恢复模式清理逻辑或正常启动退出条件未满足 | 属性在第一次测试前就存在，且对照清空后不再重现；符合持续故障 | 未取得私有实现、恢复历史和首次状态变化 | 最合理的持续性问题解释 |
| OnyxZygisk 与 Vector-SR 或其他 Hook 触发首次异常 | 模块和相关进程存在，参与软重启相关环境 | 未进行模块隔离；保持原配置的后两轮通过，不能证明冲突 | 次要假设，现无必要更换 |
| Google Play 自动更新失败 | 可能造成一般安装问题 | 本案直接捕捉到 PMS 特殊安全模式主动回退；第三轮较新版本正常保留 | 不支持为本案主因 |
| 账号、网络或桌面隐藏 | 可导致商店界面不可用等一般问题 | APK 路径、版本和特殊安全模式日志已形成系统级闭环 | 不支持为本案主因 |

不能直接建立的因果关系：

- 不能认定 KernelSU 的 `waitsys failed ... timed out waiting for signal 2` 一定导致属性被设置，因为三轮都有该记录而仅第一轮属性存在。
- 不能认定 BootMonitorClient 的 `type=died` 就证明发生真正的非人为崩溃：受控软重启同样出现了此记录，DropBox 展示的 “system_Server crash but can not get efficacious log” 也没有具体有效崩溃栈。
- 不能认定此前记录到的那次 Framework 重启一定是首次触发。它值得关注，但当时的属性变化没有被记录。
- 不能认定两个 Zygisk 实现必然冲突、或故障由某一个具体模块导致。
- 不能从同一设备两轮成功推断 ColorOS 已永久不会触发恢复机制。

### 7.4 版本回退的后遗症（已观测，内部细节待查）

第二轮的软件包重复现象是一条独立的次生问题。第一轮 PMS 在特殊安全模式下保留了部分旧数据包目录，再安装产生新目录，退出恢复模式后的正常扫描识别旧包并删除新包。第三轮重新正常更新后，已观察到版本及路径稳定。

可以将其理解为受异常恢复影响的包状态协调问题，但尚不知道是扫描顺序、保存的包设置、延迟写回、其他 OEM 扫描逻辑中的哪一个因素直接决定了旧版本。我没有手动删除 /data/app 或编辑 packages.xml 来修复它，正常安装流程已足以恢复本轮测试。

### 7.5 潜在影响范围

第一轮日志明确列出七个特殊安全模式候选包：

| 包名 | 大致功能 |
|---|---|
| com.android.vending | Google Play 商店 |
| com.heytap.cloud | 云服务 |
| com.oplus.appdetail | 应用详情组件 |
| com.heytap.browser | 系统浏览器 |
| com.heytap.accessory | 配件服务 |
| com.coloros.systemclone | 系统分身 |
| com.heytap.market | 系统软件商店 |

其中 Play Store、浏览器、软件商店、云服务、应用详情组件有切换到系统版本或跳过更新版扫描的明确记录。名单中的其他包不能仅凭入选就认定实际降级或数据丢失。此发现解释了为何不应持续、盲目地拦截厂商恢复状态：它并非只服务 Play Store。

## 8. 最终修复方案与安全边界

### 8.1 已执行的最小方案

1. 保存故障现场并验证 APK 确实是占位包。
2. 在设备启动完成、正常运行的状态下重新安装完整可信 Play Store。
3. 启动诊断工具，记录基线及属性变化。
4. 在确认值正是 pms_restore 后一次性清空该属性；等待观察是否恢复异常。
5. 通过同类软重启验证特殊安全模式已关闭。
6. 对发现的完整旧版本回退问题，按正常应用更新流程重新安装新版，不手工删除系统数据目录。
7. 再次软重启并验证版本、路径、大小和属性稳定。

检查命令（只读）：

```sh
su
printf 'mode=[%s]\n' "$(getprop persist.sys.boot_monitor.mode)"
pm path com.android.vending
dumpsys package com.android.vending | grep -E 'codePath=|versionName=|versionCode='
ls -lh "$(pm path com.android.vending | head -n 1 | cut -d: -f2)"
```

正常情况下 `mode=[]`，当前 APK 在 /data/app，版本为完整的更新版本。dumpsys 同时列出更新包和系统底包并不等于占位包已生效，应结合 pm path 判断实际使用的是哪个版本。

### 8.2 与开源防回退项目的区别

| 项目 | GitHub 项目公开策略 | 本次最终方案 |
|---|---|---|
| 属性处理 | 持续轮询并清除 pms_restore | 单次受控清空，后续不拦截 |
| 底包处理 | 可选绑定挂载及缓存遮蔽 | 保留原系统底包 |
| 自动恢复 | 常驻检查、本地备份重装 | 正常安装/更新；备用脚本不作为依赖 |
| Root/内核 | 模块，适配多种 Root 管理器 | 现有临时 Root，不更改内核 |
| 额外运行开销 | 轮询及恢复守护进程 | 调查结束后无需常驻进程 |
| 故障恢复机制 | 可能屏蔽 pms_restore 这一类全局恢复 | 不永久屏蔽未来触发，但一次清空本身确实改变了当前恢复信号 |
| 适用边界 | 复发仍需长期处理的场景 | 已确认本轮属于残留状态、清空后连续两轮测试通过的场景 |

我没有刷 boot/init_boot、永久化 Root、关闭 boot_monitor_service、禁用 SELinux、修改 PMS 代码、重挂载系统分区或编辑 packages.xml，也未卸载任何 Root 模块。

清空属性不是完全无风险的常规操作；它对名单中的多个系统应用都可能有影响。若下次手机真的启动循环、存在重要系统组件异常或其他恢复模式，不应先强行清空恢复信号，更不应为通过命令而降低 SELinux 或关闭整个监控服务。

## 9. 成果、局限与后续计划

### 9.1 已取得的成果

- 从未知的“应用凭空消失”定位到明确的 ColorOS PMS 特殊安全模式行为。
- 将 GitHub 的相似故障报告与一加 13T 本机日志逐项对照，并独立证实直接机制。
- 编写两份 Shell 工具，其中诊断工具完成三轮真机数据采集。
- 用同设备、同软重启方式、属性不同的对照测试证明当前异常状态是直接开关。
- 发现并通过正常更新解决第二轮的旧版本重复扫描遗留问题。
- 最终保留 Google Play 54.3.08、112,888,907 字节、原有数据路径及安装状态，属性为空。
- 避免了修改内核、永久 Root、长期守护及全局拦截厂商恢复机制的更高成本方案。

### 9.2 未取得的结论

- 未捕获首次设置 pms_restore 的时刻，无法精确定位原始触发源。
- 未审阅 ColorOS 私有 boot_monitor_service/PMS 扩展源码；系统内部恢复梯度、状态清理条件仍未知。
- 未验证完整手机重启或 OTA 更新之后的表现，亦未验证其他机型、ROM 版本或 Root 方式的兼容性。
- 未对自动恢复脚本开展真机恢复验证。
- 未独立执行 Play Store 的全面功能、登录、下载、Play Integrity 或其他受影响系统应用的端到端测试。
- 时间序列采样有间隔，记录不到亚秒以下可能发生的瞬态；但 PMS 关键启动快照明确记录了每轮状态。
- 第三轮后暂时没有长期观测数据，不能保证永久不复发。

### 9.3 后续观察与复发调查

现阶段我不打算继续刷模块或重复重启，先正常使用 3–7 天，需要时只读检查属性、版本、路径。如果复发，我会在重装之前先保留现场：

```sh
su
printf 'mode=[%s]\n' "$(getprop persist.sys.boot_monitor.mode)"
pm path com.android.vending
getprop sys.system_server.start_count
getprop sys.system_server.start_elapsed
dumpsys dropbox --print SYSTEM_RESTART
```

随后我会按需要启动诊断脚本，捕获属性从空值到 pms_restore 的全过程。该步骤的目的不再是重复证明已知的 PMS 回退机制，而是定位首次重新写入属性的触发源；必要时结合具体 Root 管理器操作记录、BootMonitorClient、KernelSU、Zygote、System Server 及 OEM 日志做时间对齐。只有在稳定复发并且明确关联某个模块后，才考虑最小化单变量的模块隔离实验。暂不主动引发真实系统崩溃或强制恢复模式。

如果向厂商反馈，我会描述为“ColorOS 特殊应用包恢复状态在 Framework 重启后残留，造成国行 Play Store 回退为占位包；同环境下清空历史恢复信号后两轮测试正常”，并附上脱敏的 PMS 关键日志与三轮对照表。现有证据不能说明首次异常由 KernelSU 或某个 Zygisk 模块造成，这份单设备报告也不是适用于所有机型的永久修复方案。

## 10. 证据索引与参考资料

以下设备证据均来自我自己的手机。报告仅摘录与故障分析相关的内容并已脱敏，完整原始日志未公开。

| 证据 | 文件或来源 | 支持的结论 |
|---|---|---|
| E0 | 故障现场的终端输出 | 25 KB 系统占位包、pms_restore、boot_monitor_service running、系统服务找不到 |
| E1 | 第一轮诊断日志 | 第一轮复现、PMS 恢复名单及更新包过滤 |
| E2 | 第二轮诊断日志 | 属性首次观察到清空、特殊安全模式关闭、旧版本重现及重复包删除 |
| E3 | 第三轮诊断日志 | 完整版本、路径、大小与更新时间保持不变 |
| T1 | ColorOS-PlayStore-Repair-v0.1.sh | 用户空间备份/恢复的备用设计，模拟测试 |
| T2 | ColorOS-SoftReboot-Diag-v0.1.sh | 三轮真机日志采集设计、采样及导出 |
| R1 | [BHLuotianyi/ColorOS-Google-Play-Store-Guard](https://github.com/BHLuotianyi/ColorOS-Google-Play-Store-Guard)（README、watcher.sh、apply_fix.sh、daemon.sh、customize.sh） | 同类设备社区假设及已有方案；非官方证明 |
| R2 | [V2EX：国产一加 8 氢 OS Google Play 商店隐藏问题](https://v2ex.com/t/666091) | 早期相似症状，仅背景参考 |
| R3 | [AOSP — Add system properties](https://source.android.com/docs/core/architecture/configuration/add-system-properties) | Android 持久化属性的一般语义 |
| R4 | [AOSP — Read bug reports](https://source.android.com/docs/core/tests/debug/read-bug-reports) | Runtime restart、System Server 及诊断记录的一般背景 |
| R5 | [AOSP SystemServer.java](https://android.googlesource.com/platform/frameworks/base/+/adb9ce4ffe87c91cd0cc35ac1d30bc17ce316661/services/java/com/android/server/SystemServer.java) | System Server 启动计数属性定义 |
| R6 | [AOSP logcat 源码（Android 15 分支参考）](https://android.googlesource.com/platform/system/logging/+/refs/heads/android15-s1-release/logcat/logcat.cpp) | 日志轮转与持续读取；脚本在实际 Android 17 上成功采集 |

原始设备日志是根因判断的主要依据；外部仓库与 AOSP 文档提供背景、提出假设与帮助验证通用概念。AOSP Android 15 参考源码不代表厂商 Android 17 私有实现。

## 11. 结论

通过这次对照测试，我把“Root 后谷歌商店突然没有了”这一宽泛的现象拆为三个层次：ColorOS 特殊安全模式的直接行为、持久化恢复状态造成的反复回退、首次启动异常的原始触发条件。前两层已获得足够证据并成功恢复；最初的触发条件仍待记录。

本次最合理的根因推测是：此前 Framework 重启或异常启动触发了 ColorOS 的应用包恢复模式，恢复状态在系统已经正常运行后依然存在，导致每次 PMS 重新初始化时反复回退。临时 Root 软重启与厂商恢复机制之间的生命周期兼容性是值得调查的方向，但未证实为首次故障原因。

最终不需要大规模系统修改。一次性清除残留属性、正常解决 APK 版本遗留状态，第三轮重启验证通过。如果随后日常使用不再产生 pms_restore，我就把这次事件视为已恢复并关闭；如果复发，我会把精力集中在捕获异常属性的首次重新写入，而不是再次盲目安装或增加永久拦截模块。
