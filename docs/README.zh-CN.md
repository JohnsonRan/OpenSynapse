# OpenSynapse

[English](../README.md) · **简体中文** · [日本語](README.ja.md)

[![已收录于 Awesome MyGo](https://awesomemygo.dev/badge.svg)](https://awesomemygo.dev/apps/opensynapse)

一款适用于 Windows 的轻量开源 Razer 鼠标及其他 Razer 设备设置工具。无需运行 Razer Synapse，即可设置 DPI、灯光、回报率和电源选项，为鼠标按键绑定宏，还能让设备根据当前使用的游戏或程序自动调整。

OpenSynapse 与 Razer Inc. 无关联。

## 为什么选择 OpenSynapse

- **占用低。** 在后台运行时只有一个小进程，内存占用约 20–30 MB。设置窗口仅在打开时加载，关闭后会释放全部内存。
- **无需帐户，不上云。** 所有数据都保存在你的电脑上。OpenSynapse 唯一的联网行为是向 GitHub Releases 检查更新 (宏打开的链接或网络驱动器上的程序由 Windows 联网访问)；关闭**关于**页面中的**自动检查更新**即可停止后台检查。
- **随用随变。** 进入游戏时提高回报率，为特定程序切换 DPI 和灯光，离开后恢复平时的设置。

> [!IMPORTANT]
> 使用 OpenSynapse 前，请先退出 Razer Synapse。两者会写入相同的设备设置，同时运行会互相覆盖。

<details>
<summary><b>截图</b></summary>

| 设备 | 设备设置 |
| :---: | :---: |
| ![设备](screenshots/zh-CN/devices.png) | ![设备设置](screenshots/zh-CN/device.png) |
| **按键** | **情景模式** |
| ![按键](screenshots/zh-CN/buttons.png) | ![情景模式](screenshots/zh-CN/profiles.png) |
| **宏** | **设置** |
| ![宏](screenshots/zh-CN/macros.png) | ![设置](screenshots/zh-CN/settings.png) |
| **关于与更新** | **托盘菜单** |
| ![关于与更新](screenshots/zh-CN/about.png) | ![托盘菜单](screenshots/zh-CN/tray.png) |

</details>

## 快速上手

1. 确认系统为 64 位 Windows 10 或 Windows 11，并已安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (Windows 11 和保持更新的 Windows 10 已自带)。
2. 从 [Releases](https://github.com/JohnsonRan/OpenSynapse/releases/latest) 下载 OpenSynapse，任选其一:
   - **安装版** `opensynapse-setup-<版本号>-amd64.exe`：只为当前用户安装，不需要管理员权限。也可以在 PowerShell 中运行以下命令，一步完成下载和安装:

     ```powershell
     irm https://github.com/JohnsonRan/OpenSynapse/releases/latest/download/install.ps1 | iex
     ```

   - **便携版** `opensynapse-<版本号>-windows-amd64-portable.zip`：将其中的 `OpenSynapse` 文件夹解压到可写入的位置 (如“文档”)，然后运行 `OpenSynapse.exe`。设置会保存在该文件夹中。

   也可以[自行构建](#从源代码构建)。
3. 打开 OpenSynapse。所有已连接的设备都会以卡片形式显示在**设备**页面上，选择卡片即可更改其设置。

如果找不到设备，请打开设备电源、插好接收器并退出 Razer Synapse，然后选择**重新扫描**。

关闭窗口后，OpenSynapse 会继续在通知区域 (系统托盘) 中运行。如需退出，请右键单击托盘图标，然后选择**退出**。

## 功能

### 设备设置

- **灵敏度:** 最多 5 个 DPI 档位，X/Y 可分别设置；也可只使用单个 DPI 值。按鼠标上的 DPI 按钮会依次切换各档位。
- **灯光:** 关闭、静态、呼吸、光谱循环或波浪 (视设备而定)，并可调整颜色和亮度。
- **回报率:** 125–8000 Hz。对于无线鼠标，会同时设置鼠标和接收器。
- **电源:** 电量、充电状态、休眠时间和低电量阈值。
- **接收器指示灯:** 在 HyperPolling 接收器上，可设置三颗指示灯各自显示的内容: 电量、连接状态、回报率或 DPI。
- **抬起距离:** 低、中、高，或分别设置抬起和落下的距离 (非对称)。
- **传感器旋转:** 将传感器的坐标轴旋转 -44° 到 44°，适合斜握鼠标时使用。可在 DeathAdder V4 Pro 上使用。
- **按键:** 可将左键以外的任意按键改为其他鼠标按键、DPI 切换 (增加、降低、循环) 或键盘按键和组合键。设为 **Hypershift** 的按键按住时，其他按键改为执行 **Hypershift 层**中设置的第二套功能。这些设置存在鼠标中，不运行 OpenSynapse 也有效。在 DeathAdder V4 Pro 上，按键还可以设为**灵敏度离合器**: 按住时，鼠标使用你指定的 DPI。按键也可以播放[宏](#宏)。
- **信息:** 固件版本和序列号，并提供 Razer 固件更新程序的链接；带接收器的鼠标还可以查找配对工具。配对本身需要 Razer 的配对工具或 Razer Synapse。

每台设备只显示其支持的设置。插入、拔出设备，或将无线鼠标在有线和接收器之间切换时，几秒内即可识别。

### 宏

在**宏**页面创建宏，然后将其绑定到鼠标按键。

- **录制:** 选择 **● 录制**，然后按下键盘按键和鼠标按钮，按键之间的延迟也会一并录制；勾选**录制鼠标移动**还会录制鼠标移动。完成后选择 **■ 停止**。
- **编辑:** 可通过 **＋ 键盘按键**或 **＋ 鼠标按钮**手动添加按键 (后者也可添加滚轮和鼠标移动)，更改每个步骤的延迟 (毫秒)，也可以删除不需要的步骤。
- **播放方式:** **播放一次**、**重复指定次数**、**循环，再按一次停止**或**按住时循环**。
- **键入文本:** **＋ 文本**可添加一个键入文本的步骤，最多 1000 个字符。换行会按下 Enter 键，因此在聊天框中会发送消息。文本以纯文本形式保存在设置和备份中，请勿用于密码。读取原始输入的游戏和以管理员身份运行的窗口可能收不到键入的文本；游戏按键请使用按键步骤。
- **打开程序或链接:** **＋ 程序或链接**可添加一个打开程序、文件或链接的步骤，效果与双击相同。请填写完整路径 (如 `C:\Tools\app.exe`) 或链接 (如 `https://example.com` 或 `steam://run/440`)；不接受网络路径和 `file:` 链接。包含此类步骤的宏始终只播放一次。打开链接的步骤会将链接交给 Windows，与单击链接相同，由打开的浏览器或程序进行连接。如果目标位于映射的网络驱动器上，或是指向网络位置的快捷方式，Windows 会像双击时一样通过网络读取它。如果以管理员身份运行 OpenSynapse，它打开的程序也会以管理员身份运行。
- **绑定到按键:** 在设备页面打开**按键**选项卡，为左键以外的任意按键选择宏。选择**默认功能**可恢复按键的原功能。

只有支持按键重映射的鼠标才会显示**按键**选项卡。目前仅在 DeathAdder V4 Pro 上测试过。

> [!NOTE]
> 宏由 OpenSynapse 在电脑上播放，不会存储到鼠标中，因此只在 OpenSynapse 运行时生效。退出 OpenSynapse 后，已绑定的按键会恢复原功能，下次启动时再恢复绑定。部分游戏的反作弊软件可能会阻止宏。

### 自动切换

在**情景**页面或右键单击托盘图标即可开启以下功能。

- **智能回报率:** 游戏时鼠标使用较高的回报率，其他时候使用较低的回报率，以节省电量和 CPU。也可以为指定程序或窗口标题固定回报率。**最高**表示各鼠标支持的最高回报率。
- **情景模式:** 根据前台程序切换鼠标 DPI、设备灯光、小尾巴声卡的均衡器预设、默认的播放和录音设备以及播放音量。设为**保持不变**的项不会更改；均衡器、声音设备和音量在离开情景后会恢复为进入前的状态，情景的均衡器也不会保存到声卡中。OpenSynapse 按以下顺序选择情景:
  1. **自定义情景**，按程序文件名 (例如 `obs64.exe`) 或窗口标题匹配。
  2. **游戏**，识别到游戏时使用。无法识别的游戏 (例如窗口化运行的游戏) 可在**程序**中添加。
  3. **桌面**，以上都不匹配时使用。离开其他情景时也用它恢复设置，因此在这里设置灯光可让所有设备保持一致。

**窗口标题:** 情景还可以按前台窗口标题中包含的文字匹配 (不区分大小写)，例如用 `GeForce NOW` 匹配浏览器标签页中的云游戏，或用 `Budget.xlsx` 匹配某个文档。按标题匹配 (先自定义情景，后**游戏**) 优先于按程序匹配。只有情景或回报率例外中填写了这类文字时，OpenSynapse 才会读取前台窗口的标题；标题只在内存中比对，不会被记录或保存。

程序需要在前台停留约 2 秒，OpenSynapse 才会切换。手动更改的设置会在下次切换时被覆盖。

**游戏识别方式:** 全屏或无边框全屏窗口，其程序连续 5 秒占用 GPU 3D 引擎至少 15%，且没有在解码视频。浏览器和视频播放器不会被自动识别为游戏；在**游戏**情景的**窗口标题**中填写文字后，浏览器标签页仍可使用该情景。

### 通知和托盘

- **低电量通知:** 无线设备电量降到提醒阈值 (设备没有阈值时按 20%) 时，会弹出 Windows 通知。每次放电只通知一次。
- 将鼠标悬停在托盘图标上，可查看当前情景和各设备的电量。
- 托盘菜单中的**锁定情景**可让某个情景保持启用，不随前台程序切换，直到你在该菜单中选择**自动切换**、在**情景**页面选择**解除锁定**或退出 OpenSynapse。重命名已锁定的情景、添加或删除任何情景、关闭情景模式或导入设置也会解除锁定。智能回报率仍随前台程序切换。
- **开机启动**会在你登录 Windows 时在托盘中启动 OpenSynapse。
- 界面提供简体中文、英文和日文，默认跟随 Windows 显示语言。可在**设置** > **语言**中更改。
- **玻璃效果** (在**设置**中，需要 Windows 11 22H2 或更高版本) 会让窗口半透明，透出并模糊后面的桌面和窗口。
- **DPI 切换提示** (在**设置**中) 会在你按鼠标的 DPI 键时，在屏幕下方显示新的 DPI。
- **声音设备** (在**设置**中) 可切换默认的播放和录音设备，并设置每个播放设备的默认格式，即位深度和采样率，与 Windows 声音设置中设备属性的“高级”选项卡相同。
- **备份设置** (在**设置**中) 可将情景、宏、按键绑定和其他设置导出到文件，或从文件导入，例如在另一台电脑上使用。请仅导入你信任的文件：按下绑定的按键时，导入的宏就会播放。导入的宏如果会打开程序或链接，需先在**宏**页面选择**允许**才会播放。

### USB 声卡

对于支持的 USB 小尾巴声卡 (见[支持的设备](#支持的设备))，设备页面有两个选项卡:

- **均衡器:** 10 段参量均衡器 (峰值、低架和高架)，附预增益和实时响应曲线。可选用内置预设 (平直、低音增强、高音增强、人声、FPS 游戏)，也可以保存自己的预设，备份设置时会一并导出。均衡器保存在声卡中，接到其他电脑或手机上也有效。
- **音频:** Windows 输出到声卡的**默认格式** (位深度和采样率，与 Windows 声音设置中的相同)、DAC 数字滤波器、高增益、功放模式 (AB 类或 H 类) 以及麦克风增益。

### 更新

安装版和便携版都会自动更新。开启**关于**页面中的**自动检查更新**后，OpenSynapse 会在后台检查新版本，发现后弹出窗口显示更新说明，可选择安装、跳过或稍后提醒。在该窗口中也可以设为自动下载并安装，更新会在 OpenSynapse 下次启动时生效。选择**检查更新**可立即检查。

更新经过签名，OpenSynapse 只会安装本项目签名的更新。

## 支持的设备

OpenSynapse 可识别约 210 款 Razer 鼠标、键盘、鼠标垫和配件 (不支持笔记本电脑)。设备列表来自 [openrazer](https://github.com/openrazer/openrazer) 项目。

此外还支持采用 WalkPlay 芯片、与 EPZ TP35 Pro 属于同一固件系列 (10 段均衡器) 的 USB 小尾巴声卡，涉及 EPZ、水月雨、天使吉米、CrinEar 等品牌；其中只有 TP35 Pro 实测过。其他 WalkPlay 固件系列暂未启用。

**LEOBOG Hi75** 键盘在有线连接时可用：支持灯效、逐键颜色、音乐律动，以及在普通层和 Fn 层把按键改为其他按键、媒体键或宏；情景模式也可切换它的灯光。

另有约 110 款同样使用 Sinowealth BY-520 固件的键盘可按其上报的型号编号识别，品牌包括 LEOBOG、AULA、Redragon、YUNZII、Machenike、AJAZZ、FURYCUBE 和 E-YOOSO 等。这些键盘支持灯效、逐键颜色和音乐律动；由于不知道它们的出厂键位，改键和恢复出厂设置暂不开放。

也支持运行 QMK 并开启 VIA 的键盘，即 VIA 键盘列表中的 2,029 款 (包括 Keychron)，以及按 WOBKEY 官方定义文件支持的 WOBKEY Rainy 75。多款键盘共用同一 USB ID 时，按键盘上报的名称选取对应型号，也可以在设备页名称旁改选其他型号。可以在普通层和 Fn 层把按键改为其他按键、媒体键或宏，并设置灯效、亮度、速度和颜色；不支持逐键颜色、音乐律动和情景模式。这些键盘均尚未实测。

使用 EVision 固件的键盘 (Sonix 芯片换标，Redragon、AJAZZ、VGN、MageGee 等品牌在用) 可以设置灯效、亮度、速度和颜色。较新的 V2 固件按其对请求的应答识别；第一代固件仅识别 OpenRGB 列出的 13 款键盘。这些键盘不支持改键，均尚未实测。

目前只有 **DeathAdder V4 Pro**、**EPZ TP35 Pro** 和 **LEOBOG Hi75** 在真机上测试过。其他设备理论上可用，但尚未验证。如果你试用了其他设备，欢迎反馈使用情况。

## 常见问题

**为什么显示的灯效和设备当前的灯效不一样？**
Razer 设备无法报告当前灯效，因此 OpenSynapse 显示的是你最后一次在 OpenSynapse 中设置的灯效。Goliathus Chroma 鼠标垫可以调节亮度，但不会报告当前亮度，因此界面不显示亮度数值。

**可以更改接收器指示灯的颜色吗？**
不可以。颜色由固件决定，公开协议不支持修改。

**设置自己变了。**
如果开启了智能回报率或情景模式，OpenSynapse 会在你切换程序时更改设置。可在**情景**页面或托盘菜单中关闭。另外，请确认 Razer Synapse 没有在运行。

**宏是如何工作的？**
绑定后，鼠标上的该按键会改为发送一个未使用的键 (F13–F24)。OpenSynapse 拦截这个键，再通过模拟键盘和鼠标输入来播放宏。文本以 Unicode 字符的形式键入，程序和链接由 Windows 打开。

**为什么宏在游戏中不起作用？**
部分游戏的反作弊软件会阻止模拟输入。另外，请确认 OpenSynapse 正在运行，否则宏无法使用。

**鼠标上有个按键没反应了。**
如果 OpenSynapse 崩溃或被任务管理器结束，绑定了宏的按键会继续发送 F13–F24 中的某个键，而这个键本身没有任何作用。重新启动 OpenSynapse 即可恢复。如果想让按键长期恢复原功能，请在**按键**选项卡中将其设为**默认功能**。

**设置保存在哪里？**
保存在 `%APPDATA%\OpenSynapse\config.json` 中；便携版保存在其文件夹内的 `config.json` 中。

## 从源代码构建

要求: Go 1.27.4 或更高版本，以及 [Bun](https://bun.sh)。

```sh
bun install
bun run dev        # 运行并实时重载
bun run build      # 生成 build/windows-amd64/OpenSynapse.exe 和安装程序
go test ./...
go run ./cmd/probe # 打印设备状态 (只读)

# 从 openrazer 源码重新生成设备列表
uv run --no-project python scripts/gendevices.py ../openrazer
```

发布新版本时，在 `CHANGELOG.md` 中添加该版本的小节 (简体中文、英文和日文)，将 `package.json` 中的 `version` 改为新版本号，然后推送标签 `v<版本号>`。发布工作流会构建安装版和便携版 zip，用 `MYGO_UPDATER_PRIVATE_KEY` 密钥为更新签名，并发布 Release。

本程序使用 Go 编写，窗口基于 [MyGo](https://github.com/egoist/mygo) 和 WebView2。`internal/razer/data/devices.json` 中的设备列表由 `scripts/gendevices.py` 从 openrazer 生成。

## 致谢

- 协议资料和设备列表来自 [openrazer](https://github.com/openrazer/openrazer) (GPL-2.0)。协议在本项目中重新实现，未复制 openrazer 的任何代码。
- USB 声卡协议参考了 [devicePEQ](https://github.com/jeromeof/devicePEQ) (ISC) 整理的 WalkPlay 应用资料，未复制 devicePEQ 的任何代码。
- LEOBOG 键盘协议记录自官方驱动 LEOBOG ONE 发给键盘的请求。
- EVision 键盘协议依照 [OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB) 的 EVision 控制器 (GPL-2.0-or-later) 实现，未复制 OpenRGB 的代码。
- VIA 协议依照 QMK (GPL-2.0) 实现。VIA 键盘列表和键位图来自 [the-via/keyboards](https://github.com/the-via/keyboards)，在构建时用 [@the-via/reader](https://github.com/the-via/reader) 解析 (二者均为 GPL-3.0)；因此发布的程序以 GPL-3.0 (见 [LICENSES/](../LICENSES/)) 分发，OpenSynapse 的 GPL-2.0-or-later 许可证允许这样做。
- 其他 BY-520 键盘的列表 (型号编号、按键矩阵、灯效和键位图) 来自 [Let Me Drive](https://letmedrive.cn) 整理自各厂商驱动的数据表。这里只使用其数据，未复制任何代码。
- 按键重映射命令是通过研究 Razer Synapse 4 自带的设备脚本确定的。
- 界面仅借鉴了 Razer Synapse 的整体风格 (深色主题、绿色强调色)。所有图标和图片均为原创。

## 许可证

GPL-2.0-or-later，详见 [LICENSE](../LICENSE)。
