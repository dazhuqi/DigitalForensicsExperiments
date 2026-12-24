# lab8实验笔记

本实验为 Android 移动取证完整流程：在 Android Studio 中创建 Android 11（API 30）模拟器、使用 `rootAVD` + Magisk 获取 Root 权限、制造模拟短信与通话证据并打包提取 `/data` 分区，最后导入 Autopsy 使用 **Android Analyzer (aLEAPP)** 模块分析。

## 1. 安装与创建 Android Studio 模拟器

1. 安装 **Android Studio**，点击 **New Project → Basic Views** 模板新建空项目（例如 `CYS301-lab-demo`）进入主界面。
2. 在右侧竖栏点击 **Device Manager**，点击 **Create Device** 新建虚拟设备。
![Device Manager](../../images/lab8/01-device-manager.png)
3. 硬件型号选择 **Pixel 3a**，点击 **Next**。
4. 在 **System Image** 页面下载 **Android 11.0 (API 30)** 系统镜像（`x86_64` 或 `x86`，`Google Play` 或 `Google APIs` 均可；Mac M1 选 API 31）。
![System Image API 30](../../images/lab8/02-system-image.png)
5. 点击 **Show Advanced Settings**，将 **Internal Storage（内部存储）** 调大为 `4096 MB`，点击 **Finish** 完成创建。
6. 在 Device Manager 中点击启动模拟器。
   - *排错提示*：如果模拟器长期卡在 `Connecting to the emulator`，可在 **File → Settings → Tools → Emulator**（Mac 为 **Android Studio → Preferences**）中取消勾选 **Launch in a tool window** 并重启 Android Studio。
   - *（可选，Google Play 镜像）* 在 Google Play 中安装 **Qute: Terminal Emulator**，授予文件访问权限后执行 `uname -a` 查看内核版本。

## 2. 使用 `rootAVD` + Magisk 为模拟器获取 Root

### 准备 `rootAVD` 与 `adb`

1. 保持 API 30 模拟器处于开机状态。
2. 下载或克隆 [rootAVD](https://github.com/newbit1/rootAVD) 仓库并进入 `rootAVD-master` 目录。
3. 确认 `adb` 可以识别到正在运行的模拟器：

```powershell
# 如果提示找不到 adb，先将 platform-tools 加入当前会话 PATH
# 例如：$env:PATH = "$env:ANDROID_HOME\platform-tools;$env:PATH"
adb devices
```

### 补丁 `ramdisk.img`

列出已安装的系统镜像并对 API 30 的 `ramdisk.img` 执行补丁：

```powershell
# Windows PowerShell 必须加 .\ 前缀执行当前目录脚本
.\rootAVD.bat ListAllAVDs

# 按你实际安装的镜像路径执行（google_apis / google_apis_playstore、x86_64 / x86）
.\rootAVD.bat system-images\android-30\google_apis_playstore\x86_64\ramdisk.img
```

脚本提示选择 Magisk 版本时输入 `1`（本地稳定版，如 `25.2`）。`rootAVD` 会自动备份原 `ramdisk.img`、注入 Magisk Init、安装 `Magisk.apk` 并关闭模拟器。

### 冷启动并授予 Root 权限

1. 在 Android Studio 右侧 **Device Manager** 中，点设备右侧下拉菜单选择 **Cold Boot Now（冷启动）**。
![Cold Boot Now](../../images/lab8/03-cold-boot.jpeg)
2. 开机后从底部上滑打开应用抽屉，点开 **Magisk**。如提示需要安装完整版或允许“来自此来源的未知应用”，按提示允许并完成安装。
![打开 Magisk](../../images/lab8/04-magisk-app.png)
3. 在宿主机终端请求 Root Shell：

```powershell
adb shell su
```

4. 在 10 秒内点击模拟器屏幕弹出的 **GRANT** 授权（如果错过弹窗，可打开 **Magisk → Superuser** 手动开启 `[SharedUID] Shell` 开关）。
![Magisk 授权提示](../../images/lab8/05-magisk-grant.png)
5. 验证 Root 权限：

```bash
id
# 正常输出：uid=0(root) gid=0(root) ...
```

## 3. Android 数据取证采集与 Autopsy 分析

### 在手机上制造取证证据

向正在运行的模拟器发送模拟短信和来电：

- **方法 A：通过模拟器控制台（`nc` / `ncat`）**
  - Mac 端先 `cat ~/.emulator_console_auth_token` 获取令牌，再 `nc localhost 5554` 并执行 `auth <token>`。
  - Windows 端安装 Nmap 后用 `ncat` 连接：

```text
ncat 127.0.0.1 5554
auth <你的 auth_token>
sms send 1112223333 "HELLO, PHONE!"
gsm call 11122233333
```

- **方法 B：直接用 `adb emu` 或模拟器扩展控制（Windows 更省事，免输 token）**

```powershell
adb emu sms send 1112223333 "HELLO, PHONE!"
adb emu gsm call 11122233333
```

  *（也可以直接在模拟器工具栏点 `...`（Extended Controls）→ **Phone** 界面发短信和拨打电话。）*

在模拟器里打开 **Messages** 回复该短信；来电响铃后接听几秒再挂断。

![短信证据](../../images/lab8/06-sms-evidence.png)

![通话证据](../../images/lab8/07-call-evidence.png)

### 通过 Root Shell 打包提取 `/data`

Android 的用户数据、短信数据库和通话记录均存放在 `/data` 目录下。进入 Root Shell 后打包并拉取到宿主机：

```bash
adb shell su
tar --exclude=android_image.tar.gz -cvzf /sdcard/Download/android_image.tar.gz /data
exit
exit
```

退出手机 Shell 后，用 `adb pull` 拉取到电脑本地：

```powershell
adb pull /sdcard/Download/android_image.tar.gz
```

### 使用 7-Zip 解压镜像

1. 对 `android_image.tar.gz` 右键 **7-Zip → Extract Here**，得到 `android_image.tar`。
2. 再对 `android_image.tar` 右键 **7-Zip → Extract Here**，得到 `data` 文件夹。
   - *注意*：解压过程中若提示 `Can not create symbolic link`，直接忽略关闭即可。

### 导入 Autopsy 分析（`aLEAPP`）

1. 打开 **Autopsy** → 点击 **New Case** 新建案例（如 `Android`）。
2. 在 **Add Data Source** 向导中按步骤配置：
   - **Step 1 (Select Host)**：点击 **Next**。
   - **Step 2 (Select Data Source Type)**：选择 **`Logical Files`**。
   - **Step 3 (Select Data Source)**：点击 **Add**，选中刚解压出来的 **`data`** 文件夹。
   - **Step 4 (Configure Ingest)**：先点 **Deselect All** 取消全部勾选，**仅勾选 `Android Analyzer (aLEAPP)`**。
   ![Autopsy 配置 Ingest](../../images/lab8/08-autopsy-ingest.jpeg)
   - **Step 5**：点击 **Finish** 开始解析。
3. 解析完成后，在左侧目录树 **Data Artifacts** 下即可查看提取出的 **Messages（短信）**、**Call Logs（通话记录）**、**Web Searches** 等取证产物。
![Autopsy 取证结果](../../images/lab8/09-autopsy-artifacts.jpeg)

## 4. 实战避坑记录（Windows）

- **PowerShell 执行 `.bat` 报错**：PowerShell 默认不从当前目录加载脚本，必须写成 `.\rootAVD.bat ListAllAVDs`。
- **Device Manager 显示 `Missing system image` 红叹号**：在 Android Studio 已打开状态下通过命令行下载镜像时，IDE 缓存尚未刷新；直接**重启 Android Studio** 即可，**切勿点击重新下载图标**，否则会覆盖已经刷好 Magisk 的 `ramdisk.img`。
- **多台模拟器同时在线**：执行 `adb shell su` 或 `adb pull` 前关闭多余模拟器（如默认的 API 36 折叠屏），否则会提示 `more than one device`。
- **`google_apis` 与 `google_apis_playstore`**：`google_apis` 镜像支持 `adb root` 且同样可配合 `rootAVD` 刷入 Magisk；如需使用 Google Play 商店下载 App 则选 `google_apis_playstore`。

## Reference

- [rootAVD GitHub 仓库](https://github.com/newbit1/rootAVD)
- [Android Forensic Logical Acquisition (Infosec Institute)](https://resources.infosecinstitute.com/topic/android-forensic-logical-acquisition/)
- [Autopsy Android Analyzer (aLEAPP) 官方文档](http://sleuthkit.org/autopsy/docs/user-docs/4.18.0/aleapp_page.html)
