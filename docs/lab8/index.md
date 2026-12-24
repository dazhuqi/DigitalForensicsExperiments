# Lab 8 Notes

This lab covers Android digital forensics: creating an Android 11 (API 30) emulator in Android Studio, rooting it with `rootAVD` and Magisk, generating and acquiring `/data` evidence, and analyzing the extracted data in Autopsy with **Android Analyzer (aLEAPP)**.

## 1. Installing Android Studio Emulator

1. Install **Android Studio** and create a new project using the **Basic Views** activity template (e.g., `CYS301-lab-demo`) to enter the main IDE workspace.
2. Open **Device Manager** from the right sidebar and click **Create Device**.
![Device Manager](../images/lab8/01-device-manager.png)
3. Select **Pixel 3a** as the hardware profile and click **Next**.
4. In **System Image**, download **Android 11.0 (API 30)** (`x86_64` or `x86`; `Google Play` or `Google APIs` — note that Mac M1 uses API 31).
![System Image API 30](../images/lab8/02-system-image.png)
5. Click **Show Advanced Settings**, increase **Internal Storage** to `4096 MB`, and click **Finish**.
6. Launch the AVD from Device Manager.
   - *Tip:* If the emulator stays stuck on "Connecting to the emulator", open **File → Settings → Tools → Emulator** (or **Android Studio → Preferences** on macOS), toggle **Launch in a tool window**, and restart Android Studio.
   - *(Optional, Google Play images)* Install **Qute: Terminal Emulator** from Google Play, grant file permissions, and run `uname -a` to verify the guest kernel.

## 2. Rooting Android Studio's Emulator (`rootAVD` + Magisk)

### Prepare `rootAVD` and `adb`

1. Keep the API 30 emulator running.
2. Download or clone [rootAVD](https://github.com/newbit1/rootAVD) and enter the `rootAVD-master` folder.
3. Verify `adb` sees the running emulator:

```powershell
# Add platform-tools to PATH if adb is not found
# e.g. $env:PATH = "$env:ANDROID_HOME\platform-tools;$env:PATH"
adb devices
```

### Patch `ramdisk.img`

List available system images and run `rootAVD` against the API 30 `ramdisk.img`:

```powershell
# In Windows PowerShell, prefix local scripts with .\
.\rootAVD.bat ListAllAVDs

# Patch the API 30 ramdisk (adjust google_apis / google_apis_playstore and x86_64 / x86 to match your image)
.\rootAVD.bat system-images\android-30\google_apis_playstore\x86_64\ramdisk.img
```

When prompted to choose a Magisk version, select `[1]` (local stable, e.g. `25.2`). `rootAVD` backs up `ramdisk.img`, patches it with Magisk init, installs `Magisk.apk`, and shuts down the emulator.

### Cold Boot and Grant Root

1. In Android Studio's **Device Manager**, click the dropdown menu on the AVD and select **Cold Boot Now**.
![Cold Boot Now](../images/lab8/03-cold-boot.jpeg)
2. After boot, open the app drawer and launch **Magisk**. If prompted, allow installing from unknown sources and complete the Magisk setup/install.
![Open Magisk](../images/lab8/04-magisk-app.png)
3. Open a terminal on the host and request a root shell:

```powershell
adb shell su
```

4. Click **GRANT** on the emulator screen within 10 seconds (if you miss the prompt, open **Magisk → Superuser** and toggle on `[SharedUID] Shell`).
![Magisk Superuser Grant](../images/lab8/05-magisk-grant.png)
5. Verify root privileges:

```bash
id
# Expected: uid=0(root) gid=0(root) ...
```

## 3. Forensic Acquisition from Android

### Putting Evidence on the Phone

Generate simulated SMS and phone call artifacts on the running emulator.

- **Method A — Emulator Console (`nc` / `ncat`):**
  - On macOS, read `~/.emulator_console_auth_token`, connect with `nc localhost 5554`, and run `auth <token>`.
  - On Windows, install Nmap (`ncat`) and run:

```text
ncat 127.0.0.1 5554
auth <your_emulator_console_auth_token>
sms send 1112223333 "HELLO, PHONE!"
gsm call 11122233333
```

- **Method B — Direct `adb emu` or Extended Controls (simpler on Windows):**

```powershell
adb emu sms send 1112223333 "HELLO, PHONE!"
adb emu gsm call 11122233333
```

  *(You can also open **Extended Controls (`...`) → Phone** in the emulator toolbar to send SMS and trigger calls.)*

On the emulator, open **Messages** and reply to the SMS, then answer the incoming call for a few seconds before hanging up.

![SMS Evidence](../images/lab8/06-sms-evidence.png)

![Incoming Call Evidence](../images/lab8/07-call-evidence.png)

### Acquiring `/data` via Root Shell

All user application data, SMS databases, and call logs reside under `/data`. Archive `/data` inside the root shell and pull it to the host:

```bash
adb shell su
tar --exclude=android_image.tar.gz -cvzf /sdcard/Download/android_image.tar.gz /data
exit
exit
```

Pull the archive to your Windows analysis machine:

```powershell
adb pull /sdcard/Download/android_image.tar.gz
```

### Extracting the Archive

1. Use **7-Zip** on `android_image.tar.gz` → **Extract Here** to get `android_image.tar`.
2. Use **7-Zip** on `android_image.tar` → **Extract Here** to obtain the `data` folder.
   - *Note:* Ignore any `Can not create symbolic link` warnings during extraction and click **Close**.

### Analyzing in Autopsy (`aLEAPP`)

1. Open **Autopsy** → **New Case** (e.g., Case Name: `Android`).
2. In **Add Data Source**:
   - **Step 1 (Select Host):** Click **Next**.
   - **Step 2 (Select Data Source Type):** Choose **Logical Files**.
   - **Step 3 (Select Data Source):** Click **Add** and select the extracted `data` folder.
   - **Step 4 (Configure Ingest):** Click **Deselect All**, then check **only `Android Analyzer (aLEAPP)`**.
   ![Autopsy Configure Ingest](../images/lab8/08-autopsy-ingest.jpeg)
   - **Step 5:** Click **Finish**.
3. Wait for ingest to finish, then inspect **Data Artifacts** in the left tree (including **Call Logs**, **Messages**, and **Web Searches**).
![Autopsy Data Artifacts](../images/lab8/09-autopsy-artifacts.jpeg)

## 4. Practical Notes & Troubleshooting

- **PowerShell script execution:** Windows PowerShell does not run scripts from the current directory without `.\`; use `.\rootAVD.bat` instead of `rootAVD.bat`.
- **Android Studio `Missing system image` warning:** If a system image was installed via `sdkmanager` while Android Studio was open, restart Android Studio to refresh the SDK cache. Do **not** click the re-download icon, as it will overwrite the Magisk-patched `ramdisk.img`.
- **Multiple emulators running:** Close other AVDs before running `adb shell su` or `adb pull`, or specify the target with `adb -s emulator-5554 ...`.
- **Non-Play Store (`google_apis`) images:** `adb root` also works directly on userdebug `google_apis` images, and Magisk works cleanly via `rootAVD` as well.

## References

- [rootAVD GitHub Repository](https://github.com/newbit1/rootAVD)
- [Android Forensic Logical Acquisition (Infosec Institute)](https://resources.infosecinstitute.com/topic/android-forensic-logical-acquisition/)
- [Autopsy Android Analyzer (aLEAPP) Documentation](http://sleuthkit.org/autopsy/docs/user-docs/4.18.0/aleapp_page.html)
