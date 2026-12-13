<div align="center">
  
<img src="./logo.png" width="200" />
<h1>Voltray</h1>

**Volt + Tray ———— Voltray For Windows**

**在系统托盘中轻松查看 Windows 蓝牙设备电量**

[![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![WinUI 3](https://img.shields.io/badge/WinUI-3-0067C0?logo=windows&logoColor=white)](https://learn.microsoft.com/windows/apps/winui/winui3/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2B-0078D4?logo=windows&logoColor=white)](#61-环境要求)
[![Release](https://img.shields.io/github/v/release/VisualTechStudio/Voltray)](https://github.com/VisualTechStudio/Voltray/releases)
[![Downloads](https://img.shields.io/github/downloads/VisualTechStudio/Voltray/total?color=white&style=plastic)](https://github.com/VisualTechStudio/Voltray/releases)
[![Stars](https://img.shields.io/github/stars/VisualTechStudio/Voltray)](https://github.com/VisualTechStudio/Voltray)

</div>

---

# Voltray 技术文档

## 一、项目概述

Voltray 是一款面向 Windows 的蓝牙设备电量查看工具，使用 **.NET 10 + WinUI 3** 构建。应用常驻系统托盘，以紧凑卡片展示鼠标、键盘、手柄、耳机、手机等设备的当前电量与历史用电情况。

它并不只是读取一个系统百分比。对于普通蓝牙设备，Voltray 使用 Windows Battery Service；对于手机，它会尝试读取“连接到 Windows”与 Phone Link 提供的状态；对于 OPPO、一加和真我耳机，还会通过 HeyTap SPP 读取左耳、右耳和充电仓的独立电量。

### 1.1 核心价值

| 特性 | 描述 |
|------|------|
| **托盘常驻** | 关闭主窗口后继续在后台刷新，点击托盘图标即可打开 |
| **多来源电量读取** | 支持标准 Battery Service、Windows 已连接设备、Phone Link 和 HeyTap SPP |
| **耳机分体电量** | 分别显示左耳、右耳和充电仓电量，并单独计算耗电 |
| **历史统计** | 展示最近 5 小时与 7 天的消耗、充电记录和充电总计 |
| **品牌识别** | 根据设备名称自动匹配品牌 Logo 与品牌字体 |
| **设备记录保留** | 设备断开后仍保留上次连接时间与最后电量，并置灰显示 |
| **原地刷新** | 定时刷新时合并设备数据，避免整个窗口反复重建和闪烁 |
| **自适应窗口** | 窗口高度跟随卡片数量，设备达到 4 个时切换为左右两列布局 |

### 1.2 已验证场景

| 设备或场景 | 数据来源 | 验证内容 |
|------------|----------|----------|
| ROG Keris II Origin | Bluetooth LE Battery Service | 当前电量、5h/7d 消耗 |
| Xbox Wireless Controller | Windows 蓝牙电池信息 | 当前电量、历史记录 |
| OPPO Enco Free3 | HeyTap SPP | 左耳、右耳、充电仓及历史统计 |
| OnePlus Ace 3 Pro | Windows 已连接设备 + Phone Link | 手机电量与充电状态 |

### 1.3 已实现但未验证的场景
| 品牌 | 类型 | 系列 |
|------|------|------|
| Apple | iPhone / iPad | 数字标准版 / Mini / Air / Pro(Max) / Duo |
| Apple | AirPods | 数字标准版 / Pro / Max |
| Apple | 妙控 | 鼠标 / 板 / 键盘 |
| OPPO / OnePlus | 手机 / 平板 | 旗舰数字 / Reno / K / A / Find N / Find X / Ace(V) / Turbo |
| vivo / iQOO | 手机 / 平板 | 旗舰数字 / S / X Fold(Flip) / T / Nex / Neo / U / X / Y / Z |
| vivo / iQOO | 耳机 | TWS数字标准版 / Air / i / e / Pro / Clip / Air Pro |
| OPPO | 耳机 | Air / X / R / Clip / Buds 系列 |
| OnePlus | 耳机 | Buds Pro / Nord Buds / Bullets Wireless 系列 |
| realme | 耳机 | Buds Air / Buds T / Buds Wireless / DIZO 系列 |
| - | - | - | 

> 上表仅代表当前已验证或已接入的场景，不代表所有同品牌设备都使用相同的蓝牙协议。

---

## 二、功能说明

### 2.1 设备与电量

- 枚举 Windows 中已配对的经典蓝牙和低功耗蓝牙设备。
- 读取标准 Bluetooth GATT Battery Service。
- 隐藏没有连接状态且无法提供电量的普通设备。
- 保留曾经记录过的设备，断开后显示“上次连接”时间和最后电量。
- 已连接设备的电量文字保持高亮；充电中时当前电量显示为绿色。
- 无法读取电量的已连接音频设备会显示明确的状态说明，而不是伪造百分比。

### 2.2 OPPO、一加和真我耳机

应用通过 HeyTap SPP 读取以下组件：

- 左耳电量
- 右耳电量
- 充电仓电量

当某只耳机或充电仓未上报时，界面使用“在仓内”或“已合盖”等状态表达，而不是将缺失值当作 0%。

耳机耗电统计遵循以下规则：

1. 左耳与右耳分别采样，不直接对波动的平均值做差。
2. 只有当前仍在持续上报的耳塞参与本次统计。
3. 同一只耳塞缺失超过 15 分钟后重新出现时，会重建基线，避免把离舱前后的变化误算成耗电。
4. 两只耳机都在使用时取左右耳消耗的平均值；只使用单耳时按当前单耳计算。
5. 组件上报组合发生变化时，不会直接把平均值上涨误判为充电。

### 2.3 手机电量

Voltray 会尝试读取两类 Windows 手机状态：

- **Windows 已连接设备**：读取系统“设置 > 蓝牙和设备 > 移动设备”中提供的电量。
- **Phone Link**：补充读取 `BatteryPercent`、`BatteryCharging` 和更新时间。

此功能依赖 Windows 版本、手机厂商支持情况和 Phone Link 状态。如果系统本身不提供电量或充电状态，Voltray 不会生成推测值。

### 2.4 历史统计

| 数据 | 规则 |
|------|------|
| 5 小时消耗 | 当前时间向前 5 小时内的有效下降量 |
| 7 天消耗 | 当前时间向前 7 天内的有效下降量 |
| 充电记录 | 电量持续上升时记录起点、终点与时间 |
| 充电总计 | 最近 7 天各次充电增量的总和 |
| 常规采样间隔 | 电量稳定时约每 10 分钟保留一个样本 |
| 样本保留 | 8 天 |
| 充电记录保留 | 30 天 |

历史数据仅来自 Voltray 实际运行期间采集到的样本。应用退出或电脑关机期间不会补采数据。

### 2.5 品牌 Logo

已内置官方 SVG Logo 的品牌：

| 品牌 | 匹配关键字 |
|------|------------|
| ROG | `ROG`、`REPUBLIC OF GAMERS` |
| OnePlus / 一加 | `OnePlus`、`一加` |
| OPPO | `OPPO` |
| realme / 真我 | `realme`、`真我` |
| Xbox | `Xbox`、`X-Box` |
| Apple / Magic | `Apple`、`AirPods`、`Magic` |

对于 Logitech、Razer、SteelSeries、Corsair、HyperX、PlayStation、Sony、Nintendo、Samsung、Surface 等品牌，当前使用品牌色字标作为回退。

设备名称命中 `ROG`、`ASUS`、`TX` 或 `TUF` 时，设备名称会使用内置 ROG Fonts；其余界面统一使用 MiSans Medium。

---

## 三、项目架构

### 3.1 目录结构

```text
Voltray/
├── src/
│   └── Voltray/
│       ├── Assets/
│       │   ├── Brands/           # 品牌 SVG Logo
│       │   └── Fonts/            # MiSans 与 ROG Fonts
│       ├── Controls/             # 卡片布局与分段进度条
│       ├── Converters/           # XAML 值转换器
│       ├── Models/               # 设备、品牌与电池展示模型
│       ├── Services/             # 蓝牙、耳机、手机、历史与托盘服务
│       ├── ViewModels/           # 页面状态和定时刷新
│       ├── App.xaml              # 全局资源与字体
│       ├── MainWindow.xaml       # 主界面
│       ├── MainWindow.xaml.cs    # 窗口尺寸与托盘交互
│       └── Voltray.csproj
├── global.json                    # .NET SDK 版本
├── Voltray.slnx                   # 解决方案
└── README.md
```

### 3.2 核心文件职责

| 文件路径 | 职责 |
|----------|------|
| `Services/BluetoothDeviceService.cs` | 枚举蓝牙设备、读取 Windows 电量并汇总各数据源 |
| `Services/OppoBatteryService.cs` | 通过 HeyTap SPP 解析 OPPO、一加和真我耳机组件电量 |
| `Services/ConnectedPhoneBatteryService.cs` | 读取 Windows 已连接设备中的手机状态 |
| `Services/PhoneLinkBatteryStatusService.cs` | 从 Phone Link 本地设置读取手机电量与充电状态 |
| `Services/BatteryHistoryService.cs` | 采样、历史迁移、5h/7d 消耗、充电记录与本地持久化 |
| `ViewModels/MainWindowViewModel.cs` | 每 2 秒刷新一次设备数据，并原地合并且不重建列表 |
| `MainWindow.xaml.cs` | 动态窗口尺寸、两列布局切换、关闭到托盘 |
| `Services/TrayIconService.cs` | Win32 托盘图标、菜单、刷新和退出事件 |
| `Models/BrandLogoResolver.cs` | 品牌识别、Logo 映射与 ROG 字体规则 |
| `Controls/DeviceCardPanel.cs` | 控制单列/双列卡片排列与等高布局 |
| `Controls/SegmentedProgressBar.cs` | 绘制分格耗电和充电进度条 |

---

## 四、UI 与交互

### 4.1 窗口

- 使用无 MSIX 打包的 WinUI 3 桌面窗口。
- 隐藏最小化和最大化按钮，同时锁定窗口尺寸，避免手动拉伸破坏布局。
- 窗口高度根据当前卡片实际高度动态计算。
- 设备少于 4 个时使用单列；达到 4 个时切换为左右两列、每列两张的开始布局。
- 当内容高度超过当前屏幕工作区时启用纵向滚动。
- 窗口定位在工作区右下角。

### 4.2 托盘

- 左键单击托盘图标：显示 Voltray。
- 右键菜单：打开 Voltray、立即刷新、退出。
- 关闭按钮：隐藏窗口，不退出后台刷新。
- 托盘提示文字显示当前连接的设备数量。

---

## 五、数据模型

历史文件位于：

```text
%LOCALAPPDATA%\Voltray\battery-history.json
```

当前数据结构版本为 `Version = 2`。

| 字段 | 说明 |
|------|------|
| `Devices` | 以蓝牙地址和设备名称组成的设备历史字典 |
| `Samples` | 电量采样时间线 |
| `Level` | 设备当前整体电量 |
| `UsageLevel` | 用于统计的组件平均电量 |
| `ChargeLevel` | 用于充电判断的组件平均电量 |
| `LeftLevel` | 左耳电量 |
| `RightLevel` | 右耳电量 |
| `CaseLevel` | 充电仓电量 |
| `ChargeRecords` | 充电起止时间、起始电量和结束电量 |

版本 2 会清理旧版耳机组件平均值产生的不可修复错误采样，同时保留设备名称、地址和最后连接信息。手机、鼠标、手柄等非组件设备的历史不受该迁移影响。

---

## 六、构建与运行

### 6.1 环境要求

| 依赖 | 要求 |
|------|------|
| 操作系统 | Windows 10 2004（Build 19041）或更高版本 |
| 架构 | x64 或 ARM64 |
| SDK | .NET 10 SDK |
| IDE | Visual Studio 2026，或兼容 WinUI 3 的 .NET CLI 环境 |
| Windows App SDK | 由 NuGet 自动还原 |

项目使用 self-contained Windows App SDK，目标电脑无需单独安装对应运行时。

### 6.2 还原与构建

```cmd
dotnet restore Voltray.slnx
dotnet build Voltray.slnx -c Debug
```

构建 Release：

```cmd
dotnet build src\Voltray\Voltray.csproj -c Release -p:Platform=x64
```

### 6.3 运行

正常启动时窗口默认隐藏，点击通知区域中的 Voltray 图标打开：

```cmd
dotnet run --project src\Voltray\Voltray.csproj
```

开发调试时，可以让窗口在启动后立即显示：

```cmd
dotnet run --project src\Voltray\Voltray.csproj -- --show
```

---

## 七、设计说明

### 7.1 为什么使用轮询

当前实现使用轻量轮询保持基础版本简单可靠，并每 2 秒尝试刷新一次设备。历史样本会对稳定值去重，因此频繁刷新不会无限写入记录。

后续如需要进一步降低资源占用，可以使用 `DeviceWatcher` 与 `BluetoothDevice.ConnectionStatusChanged` 事件驱动刷新，同时保留当前的历史计算层。

### 7.2 为什么不显示所有蓝牙设备

Windows 中有大量设备不提供 Battery Service，也没有厂商电量协议。Voltray 只展示：

- 能读取到电量的设备；
- 已连接且属于音频类的设备；
- 已经被 Voltray 记录过历史状态的设备；
- Windows 或 Phone Link 能提供电量的手机。

这样比给未知设备显示 `0%` 或无意义的占位卡片更可靠。

### 7.3 为什么耳机需要独立逻辑

TWS 耳机经常只上报当前正在使用的一只耳塞；开盖、关盖和放入充电仓也会改变返回的组件组合。如果直接对每次返回值的平均值做差，单耳与双耳状态切换会被误解为剧烈掉电。

因此耳机采用组件级采样：每个耳塞保留自己的上一条有效值，组件缺失时不参与当前平均，并通过连续采样和时间窗口过滤状态切换。

---

## 八、已知限制

- 厂商私有蓝牙协议可能随固件、系统版本或应用版本变化。
- Phone Link 与 Windows 已连接设备的内部数据结构不是稳定的公开 API。
- Voltray 未运行期间无法采集历史样本。
- 只使用系统标准接口时，无法读取所有厂商耳机的左右耳与充电仓电量。
- 部分设备会同时暴露多个蓝牙实例，名称和连接状态可能受 Windows 蓝牙驱动影响。

---

## 九、隐私

Voltray 不上传蓝牙设备名称、地址、电量或使用历史。所有设备状态与统计数据均保存在本机：

```text
%LOCALAPPDATA%\Voltray\battery-history.json
```

删除该文件可以清除 Voltray 的本地历史记录。

---

## 十、贡献

提交问题时，建议附上以下信息：

- Windows 版本；
- 设备品牌与完整名称；
- 设备类型，例如鼠标、手柄、耳机或手机；
- 问题是否可以稳定复现；
- 必要时提供脱敏后的 `battery-history.json` 片段。

新增品牌 Logo 时，请将 SVG 放入 `src/Voltray/Assets/Brands/`，并在 `BrandLogoResolver.cs` 中添加匹配规则。

---

<div align="center">

**Voltray - Keep every connection powered.**

</div>
