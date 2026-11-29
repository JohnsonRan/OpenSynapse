# Changelog

Each release has a section here; the app shows it when it offers the update.
MyGo's update window shows a section as it is, in one language for everyone,
so from 0.3.1 each section is written in Simplified Chinese, English and Japanese.

## Unreleased

### 简体中文

- Goliathus Chroma 鼠标垫: 不再因无法读取当前亮度而显示为可能已休眠

### English

- Goliathus Chroma mouse mats: the app no longer reports that a mat may be asleep just because its brightness can't be read

### 日本語

- Goliathus Chroma マウス パッド: 明るさを読み取れないだけで、スリープ中の可能性があるとは表示されなくなりました

## 0.10.0

### 简体中文

- 情景: 可按前台窗口的标题匹配情景，适合浏览器中的云游戏等场景；标题只用于比对，不会被记录或保存
- 智能回报率: 例外规则可按窗口标题固定回报率
- 托盘: 新增“锁定情景”，可让某个情景保持启用，不随前台程序切换
- 宏: 新增键入文本和打开程序或链接的步骤；导入的宏中打开程序或链接的步骤需在“宏”页面选择“允许”后才会播放
- DeathAdder V4 Pro: 新增传感器旋转 (-44° 到 44°) 和灵敏度离合器按键功能
- 修复: 改进了键盘改键、备份导入、音乐律动和设备重新扫描时的可靠性；页面的键盘操作和读屏支持更完善
- 注意: 0.9.1 及更早版本保存设置时会丢失窗口标题规则和新的宏步骤。如需退回旧版本，请先导出备份

### English

- Scenes: a scene can match the title of the window in front, for example cloud gaming in a browser; titles are only compared, never logged or saved
- Smart polling rate: an exception can fix the polling rate by window title
- Tray: Lock scene keeps one scene on whatever program is in front
- Macros: new steps that type text or open a program or link; in an imported macro, a step that opens a program or link plays only after you select Allow on the Macros page
- DeathAdder V4 Pro: sensor rotation (-44° to 44°) and a sensitivity clutch button function
- Fixes: key remapping, backup import, music lighting and device rescans are more reliable, and the page works better with the keyboard and screen readers
- Note: 0.9.1 and earlier drop window title rules and the new macro steps when they save the settings. Export a backup before going back to an older version

### 日本語

- シーン: 前面のウィンドウのタイトルでシーンを切り替えられるようになりました (ブラウザーでのクラウド ゲームなど)。タイトルは照合にのみ使用され、記録も保存もされません
- スマート ポーリングレート: 例外ルールでウィンドウ タイトルごとにポーリングレートを固定できます
- トレイ: [シーンをロック] で、前面のプログラムにかかわらず 1 つのシーンを使い続けられます
- マクロ: テキストを入力するステップと、プログラムまたはリンクを開くステップを追加しました。インポートしたマクロのプログラムまたはリンクを開くステップは、[マクロ] ページで [許可] を選択するまで再生されません
- DeathAdder V4 Pro: センサーの回転 (-44° から 44°) と感度クラッチのボタン機能を追加しました
- 修正: キーの割り当て、バックアップのインポート、音楽ライティング、デバイスの再スキャンの信頼性が向上し、キーボード操作とスクリーン リーダーへの対応が改善されました
- 注意: 0.9.1 以前のバージョンは、設定の保存時にウィンドウ タイトルのルールと新しいマクロ ステップを削除します。古いバージョンに戻す場合は、先にバックアップをエクスポートしてください

## 0.9.1

### 简体中文

- 游戏识别: 全屏看电影或视频时不再被当成游戏；程序需要连续 5 秒像游戏一样占用 GPU 才会被识别
- 场景: 插拔耳机、切换语言或保存 EQ 预设时，不再把你手动调整的 DPI 改回场景的设置
- 设备页: 场景、智能回报率或 DPI 键改变设置后，设备卡片和设备页会立即更新；刷新时不再闪烁
- 键盘: LEOBOG Hi75 的改键会可靠写入键盘，退出时绑定了宏的按键会恢复原有功能
- 稳定性: 修复后台同时读取 Razer 鼠标时程序可能意外退出的问题；调整抬升距离后立即切换设备，设置不会再写到另一只鼠标

### English

- Game detection: fullscreen movies and videos are no longer taken for games; a program must load the GPU like a game for 5 seconds in a row to be detected
- Scenes: plugging in a headset, changing the language or saving an EQ preset no longer puts a DPI you set by hand back to the scene's
- Devices page: the device cards and the device page update as soon as a scene, smart polling rate or the DPI button changes a setting, and no longer flicker when they refresh
- Keyboards: remapped keys on the LEOBOG Hi75 are always written to the keyboard, and keys bound to macros get their own function back when you quit
- Reliability: OpenSynapse no longer quits unexpectedly when several background tasks read a Razer mouse at once, and a lift-off change made just before switching devices no longer goes to the other mouse

### 日本語

- ゲームの検出: フルスクリーンの映画や動画がゲームとして扱われなくなりました。プログラムが 5 秒続けてゲームのように GPU を使っている場合にゲームと判断します
- シーン: ヘッドセットの抜き差し、言語の切り替え、EQ プリセットの保存で、手動で変更した DPI がシーンの値に戻らなくなりました
- デバイス ページ: シーン、スマート ポーリング レート、DPI ボタンで設定が変わると、デバイス カードとデバイス ページにすぐ反映され、更新時にちらつかなくなりました
- キーボード: LEOBOG Hi75 のキー割り当てが確実にキーボードに書き込まれ、終了時にはマクロを割り当てたキーが本来の機能に戻ります
- 安定性: バックグラウンドの複数の処理が同時に Razer マウスを読み取ると OpenSynapse が予期せず終了する問題を修正しました。リフトオフ距離を変更した直後にデバイスを切り替えても、設定が別のマウスに書き込まれなくなりました

## 0.9.0

### 简体中文

- 关于页面: 检查到新版本后，“软件更新”下会显示可用的版本号，关闭更新窗口后也能看到
- 其他: 基于 MyGo 0.9.0，托盘菜单采用 Windows 11 样式；检查更新时会重试短暂失败的连接，更新后会删除新版本不再包含的文件

### English

- About page: once a check finds a new version, Software update shows its number, even after the update window is closed
- Also: built on MyGo 0.9.0, the tray menu takes the Windows 11 look, update checks retry a connection that fails briefly, and an update removes the files the new version no longer ships

### 日本語

- バージョン情報ページ: 新しいバージョンが見つかると、更新ウィンドウを閉じた後も「ソフトウェア更新」にそのバージョン番号が表示されます
- そのほか: MyGo 0.9.0 を採用し、トレイ メニューが Windows 11 のデザインになりました。更新の確認で一時的に失敗した接続を再試行し、更新時には新しいバージョンに含まれないファイルを削除します

## 0.8.0

### 简体中文

- 更多键盘: 与 Hi75 同方案的约 110 款键盘 (LEOBOG、AULA、Redragon、YUNZII、机械师等) 可调灯效、逐键颜色和音乐律动
- QMK / VIA 键盘: 支持 VIA 键盘列表中的 2,029 款 (包括 Keychron) 以及 WOBKEY Rainy 75，可在普通层和 Fn 层改键、绑定宏，并调整灯效、亮度、速度和颜色；多款键盘共用同一 USB ID 时，可在设备名称旁选择型号
- EVision 键盘: Redragon、AJAZZ、VGN、MageGee 等使用 EVision 方案的键盘可调灯效、亮度、速度和颜色
- 抢先体验: 以上新增键盘均尚未经过真机测试，欢迎反馈使用情况
- 其他: 基于 MyGo 0.7.3，检查更新时遵循系统代理，切换 DPI 提示和自动检查更新时会弹出提示；含 VIA 键盘数据的发布版本以 GPL-3.0 分发

### English

- More keyboards: about 110 keyboards on the Hi75's firmware, from LEOBOG, AULA, Redragon, YUNZII, Machenike and others, get lighting effects, per-key colors and music lighting
- QMK and VIA keyboards: the 2,029 models in VIA's list, Keychron's among them, and the WOBKEY Rainy 75 can have keys remapped and macros bound on the normal and Fn layers, plus their effect, brightness, speed and color set; when several models share USB IDs, pick yours next to the keyboard's name
- EVision keyboards: Redragon, AJAZZ, VGN, MageGee and other keyboards on EVision firmware get their effect, brightness, speed and color
- Early access: none of these new keyboards has been tested on real hardware yet, so reports are very welcome
- Also: built on MyGo 0.7.3, update checks follow the system proxy, the DPI display and update-check switches confirm with a notice, and releases that include VIA's keyboard data are distributed under GPL-3.0

### 日本語

- 対応キーボードの追加: Hi75 と同じファームウェアを使う約 110 機種 (LEOBOG、AULA、Redragon、YUNZII、Machenike など) で、ライティング エフェクト、キーごとの色、音楽ライティングを設定できます
- QMK / VIA キーボード: VIA のキーボード一覧にある 2,029 機種 (Keychron を含む) と WOBKEY Rainy 75 で、通常レイヤーと Fn レイヤーのキーの割り当て変更やマクロの割り当て、エフェクト、明るさ、速度、色の設定ができます。複数のモデルが同じ USB ID を使う場合は、キーボード名の横でモデルを選択できます
- EVision キーボード: Redragon、AJAZZ、VGN、MageGee など EVision ファームウェアのキーボードで、エフェクト、明るさ、速度、色を設定できます
- 先行公開: 追加したキーボードはいずれも実機でのテストがまだです。ぜひ使用感をお知らせください
- そのほか: MyGo 0.7.3 を採用し、更新の確認でシステムのプロキシ設定を使うようになりました。DPI の表示と更新の自動確認を切り替えると通知が表示されます。VIA のキーボード データを含むリリースは GPL-3.0 で配布します

## 0.7.0

### 简体中文

- 键盘: 支持 LEOBOG Hi75 (有线连接)，可调灯效、颜色、亮度和速度，逐键设置颜色，并把主层和 Fn 层的任意按键改为其他按键、媒体键或宏；信息页显示型号和固件版本
- 音乐灯效: 键盘随电脑播放的音乐律动，可选节拍脉冲、频谱和低音闪光
- 情景模式: 为键盘单独设置灯效，也可高亮指定按键 (默认为 WASD 等游戏键)，离开后自动恢复原样
- 键盘提示: 鼠标电量低、切换情景或开关宏时，键盘闪烁提醒
- 恢复出厂设置: 一键将按键、灯光和逐键颜色恢复为出厂状态，即使键盘配置损坏、按键全部失灵也能修复
- 其他: 插拔设备时情景页同步刷新；录入按键时等所有按键松开后再记录，鼠标按键页也是如此

### English

- Keyboards: set up the LEOBOG Hi75 on its cable, with its effects, color, brightness and speed, a color for every key, and any key on the normal and Fn layers turned into another key, a media key or a macro; the Info tab shows its model and firmware version
- Music lighting: the keyboard moves with the music your PC plays, as a pulse on the beat, a spectrum or a flash on every bass hit
- Scenes: give the keyboard its own lighting per scene, or light up chosen keys such as WASD and the other game keys; everything goes back when you leave
- Keyboard notices: the keyboard flashes when your mouse runs low, the scene changes or a macro turns on or off
- Factory reset: put the keys, lighting and per-key colors back to how the keyboard shipped in one click, even when a damaged setting has left every key dead
- Also: the Scenes page keeps up when you plug a device in or out, and capturing a key waits until every key is released, on the mouse's Buttons tab too

### 日本語

- キーボード: 有線接続の LEOBOG Hi75 に対応しました。ライティング エフェクト、色、明るさ、速度を設定でき、キーごとに色を付けたり、通常レイヤーと Fn レイヤーの任意のキーをほかのキー、メディア キー、マクロに割り当てたりできます。[情報] タブにはモデルとファームウェア バージョンが表示されます
- 音楽ライティング: PC で再生中の音楽に合わせてキーボードが光ります。ビートに合わせたパルス、スペクトラム、低音のフラッシュから選べます
- シーン: シーンごとにキーボードのライティングを設定したり、WASD などのゲーム キーを強調表示したりできます。シーンを離れると元に戻ります
- キーボード通知: マウスのバッテリー残量が少なくなったとき、シーンが切り替わったとき、マクロをオンまたはオフにしたときに、キーボードが点滅して知らせます
- 出荷時の設定に戻す: キー、ライティング、キーごとの色を 1 回のクリックで出荷時の状態に戻せます。設定が壊れてすべてのキーが反応しなくなった場合も復旧できます
- そのほか: デバイスを接続または取り外すと [シーン] ページも更新されます。キーの入力は、すべてのキーを離してから記録されるようになりました (マウスの [ボタン] タブも同様)

## 0.6.0

### 简体中文

- 情景模式: 可按程序切换均衡器预设、默认播放和录音设备以及音量，离开后自动恢复原样，意外退出后下次启动也会恢复
- 声音设备: 在设置中直接切换默认的播放和录音设备
- 设备页: 按鼠标、键盘、音频分组，卡片一眼显示 DPI、回报率、电量和音频格式；切到其他页面再回来，仍停留在刚才的设备
- 界面: 窗口大小适配屏幕和缩放，页面充分利用宽度，滚动条仅在滚动时显示，均衡器频段默认收起

### English

- Scenes: switch the EQ preset, the default playback and recording devices and the volume by the program in front; everything goes back when you leave, even after OpenSynapse closes unexpectedly
- Sound devices: switch the default playback and recording devices right from Settings
- Devices: grouped into mice, keyboards and audio, with cards that show DPI, polling rate, battery and audio format at a glance; come back from another page to the device you left open
- Interface: the window fits your screen and scaling, pages make use of its width, the scrollbar shows only while you scroll, and the EQ bands stay folded until you need them

### 日本語

- シーン: 前面のプログラムに合わせて EQ プリセット、既定の再生デバイスと録音デバイス、音量を切り替えられるようになりました。シーンを離れると元に戻り、OpenSynapse が予期せず終了した場合も次回の起動時に元に戻ります
- サウンド デバイス: 既定の再生デバイスと録音デバイスを [設定] から直接切り替えられるようになりました
- デバイス: マウス、キーボード、オーディオに分けて表示し、カードで DPI、ポーリングレート、バッテリー、オーディオ形式をひと目で確認できます。ほかのページから戻ると、開いていたデバイスが表示されます
- 画面: ウィンドウが画面サイズと拡大率に合わせて開き、ページが横幅を活用するようになりました。スクロール バーはスクロール中だけ表示され、EQ の各バンドは必要になるまで折りたたまれます

## 0.5.0

### 简体中文

- 音频: 支持 WalkPlay 方案的 USB 小尾巴声卡 (如 EPZ TP35 Pro)，可调 10 段参量均衡器、数字滤波器、高增益、功放模式和麦克风增益
- 均衡器预设: 内置低音增强、人声、FPS 游戏等预设，也能保存自己的预设，备份时一并导出
- 声音输出: 在设置中直接调整每个播放设备的位深度和采样率

### English

- Audio: tune USB audio dongles built on WalkPlay chips, such as the EPZ TP35 Pro, with a 10-band parametric EQ, the digital filter, high gain, the amplifier mode and the microphone gain
- EQ presets: start from built-in presets such as bass boost, vocal and FPS games, or save your own; they come along when you back up your settings
- Sound output: set the bit depth and sample rate of every playback device right from Settings

### 日本語

- オーディオ: EPZ TP35 Pro など WalkPlay チップを搭載した USB オーディオ ドングルで、10 バンドのパラメトリック EQ、デジタル フィルター、ハイ ゲイン、アンプ モード、マイク ゲインを調整できるようになりました
- EQ プリセット: 低音強調、ボーカル、FPS ゲームなどの組み込みプリセットを選べるほか、自分のプリセットも保存できます。設定のバックアップにも含まれます
- サウンド出力: 各再生デバイスのビット深度とサンプル レートを [設定] から直接変更できるようになりました

## 0.4.1

### 简体中文

- 稳定性: 设置文件异常时不再卡在启动，文件也不会被覆盖，你的设置得以保留
- 宏: 快速切换或新建宏时，每一处修改都会可靠保存；退出或导入设置后，按键都能恢复原有功能
- 备份: 导入不兼容的设置文件时会直接提示，现有设置保持不变
- 细节: 切换语言后托盘菜单立即更新，关于页排版更整齐，调节 DPI 和亮度只作用于当前设备

### English

- Reliability: a damaged settings file no longer stops OpenSynapse from starting, and it's kept instead of overwritten
- Macros: every edit is saved, even when you switch or create macros quickly, and buttons always get their own function back when you quit or import settings
- Backup: importing an incompatible settings file now tells you so and leaves your current settings untouched
- Polish: the tray menu follows a language change right away, the About page reads more neatly, and DPI and brightness changes stay on the device you're adjusting

### 日本語

- 安定性: 設定ファイルに問題があっても起動できなくなることはなくなり、そのファイルも上書きされずに残ります
- マクロ: マクロをすばやく切り替えたり作成したりしても、すべての変更が保存されます。終了時や設定のインポート後は、ボタンが本来の機能に確実に戻ります
- バックアップ: 互換性のない設定ファイルをインポートすると、現在の設定を変えずにその旨を表示します
- 細部: 言語を切り替えるとトレイ メニューにすぐ反映され、[情報] ページが見やすくなり、DPI と明るさの変更は調整中のデバイスにだけ適用されます

## 0.4.0

### 简体中文

- Hypershift: 按住设为 Hypershift 的按键，其他按键即可切换到第二套功能，一键多用
- 宏: 支持录制和编辑鼠标移动与滚轮操作，包括水平滚轮
- 界面: 各页面布局更加整齐统一，情景模式用语更清晰

### English

- Hypershift: hold a Hypershift button to give your other buttons a second set of functions
- Macros: record and edit mouse movement and scrolling, including the horizontal wheel
- Interface: a cleaner, more consistent layout on every page

### 日本語

- Hypershift: Hypershift に設定したボタンを押している間、ほかのボタンで 2 つ目の機能を使えるようになりました
- マクロ: マウスの移動とスクロール (水平スクロールを含む) を記録、編集できるようになりました
- 画面: すべてのページのレイアウトを整え、より見やすくなりました

## 0.3.1

### 简体中文

- DPI 切换提示的圆角和边框不再被裁切
- 设备信息页的“查找配对工具”会在 Razer 支持站搜索该型号的配对工具
- 从此版本起，更新日志提供简体中文、英文和日文

### English

- The DPI display's corners and border are no longer cut off
- Find a pairing utility on the Info tab searches Razer support for the model's pairing utility
- From this version on, release notes come in Simplified Chinese, English and Japanese

### 日本語

- DPI の表示の角と枠線が欠けなくなりました
- [情報] タブの [ペアリング ユーティリティを探す] で、Razer サポートからモデルのペアリング ユーティリティを検索します
- このバージョンから、変更履歴を簡体字中国語、英語、日本語で提供します

## 0.3.0

- Buttons: turn any button but the left one into another mouse button, a DPI action or a key or key combination, stored in the mouse
- Lift-off distance: low, medium or high, or separate lift-off and landing distances
- Info tab: firmware version and serial number, with links to Razer's firmware updater and pairing utilities
- DPI display: the new DPI shows on the screen when you press the mouse's DPI button
- Back up settings: export and import scenes, macros, button bindings and other settings
- Glass effect: a translucent window on Windows 11 22H2 and later

## 0.2.0

- New About page: the version, software update (check now, last check, automatic checks), and links to GitHub, the changelog, issues and the license
- Settings now holds only language, start at login and notifications
- openrazer in the credits opens its project page

## 0.1.1

- The images are built into the executable: the portable version is now just OpenSynapse.exe

## 0.1.0

First release.

- DPI stages, polling rate, lighting, power and receiver indicator settings for about 210 Razer devices
- Smart polling rate and scenes that follow the program in front
- Macros on mouse buttons, recorded or edited in the app
- Low-battery notifications and a tray menu
- English, Simplified Chinese and Japanese
- Automatic updates for the installed and the portable version
