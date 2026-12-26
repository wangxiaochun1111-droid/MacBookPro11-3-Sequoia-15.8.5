# MacBookPro11,3 (Mid-2014) — macOS Sequoia 15.8.5 + ChatGPT desktop & Computer Use

**Successful community case / 实测成功案例 · 2026-12-27**

[English](#english) | [中文](#中文)

This is an individual test report, not an official compatibility guarantee. In public searches on 2026-12-27 we did not find an earlier complete report for this exact model, build and ChatGPT desktop plus local computer-use combination. That is not proof of a worldwide first. It documents a practical route when the Sequoia USB installer cannot reach the internet, and how we restored Wi-Fi, graphics and the built-in camera afterward.

## English

### Hardware and software

- MacBook Pro (Retina, 15-inch, Mid 2014), A1398, model identifier `MacBookPro11,3`
- 2.5 GHz quad-core Intel Core i7; 16 GB 1600 MHz DDR3
- Intel Iris Pro + NVIDIA GeForce GT 750M (2 GB)
- Original 512 GB Apple SSD (approximately 500 GB displayed)
- Native fallback system: macOS Big Sur 11.7.11
- Target: macOS Sequoia 15.8.5, build 24H350
- OpenCore Legacy Patcher (OCLP) 2.5.1
- Existing 128 GB USB flash drive; no new Ethernet adapter or replacement hardware required

### 1. Prepare a fallback system and installer

Restore/install the latest natively supported macOS on the machine first. In this case we restored Apple macOS and reached Big Sur 11.7.11. Back up important files and keep the original working OS.

Download [OCLP 2.5.1](https://github.com/dortania/OpenCore-Legacy-Patcher/releases/tag/2.5.1) from the official project. Download the full Sequoia installer using OCLP and create the bootable USB. Building OpenCore once failed with a missing temporary `OpenCore-RELEASE.zip`; quitting and relaunching OCLP before rebuilding resolved that error in our run. Install the generated OpenCore EFI to the USB, not the internal disk yet.

In Disk Utility, select the existing internal APFS container and add a separate APFS **volume** named `Sequoia`. Keep `Macintosh HD` (Big Sur) intact. Do not erase the internal disk just to add Sequoia. Creating installation media itself erases the selected USB, so double-check the target and back up its files.

### 2. Work around unavailable Wi-Fi in the USB installation environment

Boot holding Option, select the USB's EFI Boot, and then choose Install macOS Sequoia in OpenCore. The installer launched but could not see Wi-Fi networks or complete validation. The installation log included `NSURLErrorDomain -1009` and an error verifying the clock with Apple's server.

Instead of purchasing an Ethernet adapter, we did the following:

1. Restart and hold Option. Select the **USB EFI Boot** again.
2. From OpenCore's picker, select the existing **Macintosh HD (Big Sur)**, not the installer.
3. Connect to the internet from Big Sur using its working native Wi-Fi. Confirm that Big Sur is running through OpenCore (our OCLP-version NVRAM entry reported 2.5.1).
4. Launch the full `Install macOS Sequoia.app` already present in Applications. Select **Show All Disks** and choose the new `Sequoia` APFS volume.
5. Keep the USB connected through the automatic installation stages and restarts. If prompted in OpenCore's picker, select the new Sequoia volume until Setup Assistant appears.

Running the same installer from Big Sur **without** booting via OpenCore had failed the compatibility check. Running it from Big Sur **through** OpenCore worked on this machine.

### 3. Install OCLP in Sequoia and restore networking first

In Setup Assistant, create a local administrator and skip network-dependent setup and migration temporarily. The new system initially showed a plain white desktop and lacked working Wi-Fi. The Patcher app was not yet installed.

We reused the complete, official `OpenCore-Patcher.pkg` from Big Sur. On Big Sur, copy it to the new volume's data volume, under `Users/Shared`, then boot Sequoia through the USB EFI. Do not confuse a partial Safari `.download` file with the complete package. The GUI installer did not finish on our first attempt, so we ran the following in Terminal **within Sequoia**:

```sh
sudo installer -pkg /Users/Shared/OpenCore-Patcher.pkg -target /
```

Enter the local administrator password privately. The terminal reported that installation succeeded.

Open OCLP > Post-Install Root Patch. At first, the only available patch was **Networking: Modern Wireless**. Apply that patch and reboot through the USB EFI. Wi-Fi recovered, Safari loaded a public website, and AirDrop from an iPhone worked.

### 4. Restore graphics acceleration and FaceTime camera

The graphics packages still did not appear in OCLP's patch list after networking was restored. The USB's Packages folder contained AutoPkg-Assets.pkg but no standalone matching Metallib installer. We obtained the matching build-specific official package:

[MetallibSupportPkg 15.8.5-24H350](https://github.com/dortania/MetallibSupportPkg/releases/tag/15.8.5-24H350)

Download the package for your **exact macOS build**. In our case, downloading it on an iPhone and sending it via AirDrop to the Mac was quick. Run the package installer, then quit and reopen OCLP. Post-Install Root Patch now listed:

- Graphics: Intel Haswell
- Graphics: Nvidia Kepler
- Networking: Modern Wireless
- Miscellaneous: PCIe FaceTime Camera

Choose Start Root Patching. Wait for the success dialog; reboot with the USB still connected. The normal Sequoia wallpaper, translucent Dock and desktop rendering returned. Photo Booth successfully accessed the built-in camera. This is evidence of a working desktop after graphics patching; separate sustained GPU benchmarks were not performed.

### 5. Make the internal SSD independently bootable

Once the updated system booted, use OCLP's **Build and Install OpenCore** to build for MacBookPro11,3. Select the internal Apple SSD (disk0 in our case) and its EFI partition (disk0s1). Disk numbers may differ on other Macs; identify by name and capacity, not just the number.

After OCLP reported installation success, shut down completely. Remove the installer USB and power on while holding Option. Choose the internal EFI Boot; Control + Return selects it as the default. Then select Sequoia in the OpenCore picker.

The machine booted successfully into Sequoia with the USB removed. Macintosh HD remained listed as the separate Big Sur fallback. Keep the installation USB for recovery.

### 6. Install and test ChatGPT

After the system was running, we signed into the Apple account, set the computer name and login password, and installed the current unified ChatGPT desktop app using the [official download page](https://chatgpt.com/download/). The installer went through verification; we then signed in and sent a real message through the macOS ChatGPT client.

**Confirmed:** the ChatGPT desktop client launched, signed in and sent messages from the Intel Mac. This is a real usage test, not just an installed app icon.

### 7. Verify local computer use from ChatGPT

We connected the new Mac to ChatGPT and granted the required device and Computer Use permissions. A remote read-only command ran successfully on the physical Intel Mac:

```text
$ sw_vers
ProductName: macOS
ProductVersion: 15.8.5
BuildVersion: 24H350
$ uname -m
x86_64
```

Initially, the Accessibility permission showed Done, but Screenshots was not enabled and Chrome Extension was not installed. We enabled screen recording for the Computer Use helper and restarted it when macOS requested that. The official Chrome extension listing showed 'This item is not available' on this device/session, so we did not install it from any unofficial source. Native Chrome UI control then succeeded: ChatGPT read the browser interface, opened a GitHub tab and, after the owner personally completed sign-in verification, created this public repository. This verifies remote shell access and native browser operation, independently of the browser extension. A standalone Codex development task remains to be tested.

OpenAI states that official support for Intel Mac ChatGPT desktop and Codex ends on January 15, 2027; existing installations are not planned to be disabled, but ongoing compatibility is not guaranteed. [Official Intel support notice](https://help.openai.com/en/articles/20001756-end-of-intel-mac-support-for-chatgpt-and-codex).

### Results and limitations

| Feature | Result in this test |
| --- | --- |
| macOS Sequoia 15.8.5 | Booted successfully |
| Boot without USB | Verified |
| Wi-Fi / Safari access | Verified |
| AirDrop from iPhone | Verified |
| Intel Haswell and NVIDIA Kepler root patches | Installation successful; normal desktop restored |
| FaceTime camera | Verified in Photo Booth |
| Big Sur fallback | Retained and shown in boot menu |
| ChatGPT desktop | Signed in and exchanged messages |
| Remote ChatGPT computer connection and read-only shell | Verified on physical Intel Mac |
| Native Chrome UI operations | Verified; this GitHub repository was created through Computer Use |
| Standalone Codex development task | Not yet tested |
| Long-term stability, sleep/wake, audio and GPU benchmarks | Not yet fully tested |

System Settings briefly became unresponsive (Software Update and About This Mac). Activity Monitor showed very low CPU utilization and green memory pressure; quitting System Settings resolved the immediate issue. Automatic macOS download/install was disabled to avoid an unplanned update that might replace root patches. Review security and OCLP compatibility before manually updating; don't assume later versions are supported.

No new hardware was purchased. Thanks to the Dortania/OCLP contributors and the open-source community. The key takeaway is to reuse the working native OS and installation drive, restore networking first, and then install the exact-build Metallib package before applying all remaining patches.

**References:** [OCLP installation guide](https://dortania.github.io/OpenCore-Legacy-Patcher/INSTALLER.html) · [Post-installation guide](https://dortania.github.io/OpenCore-Legacy-Patcher/POST-INSTALL.html) · [OCLP releases](https://github.com/dortania/OpenCore-Legacy-Patcher/releases) · [MetallibSupportPkg](https://github.com/dortania/MetallibSupportPkg/releases)

---

## 中文

### 设备及版本

- 2014 年中款 15 英寸 Retina MacBook Pro（A1398，MacBookPro11,3）
- 2.5GHz 四核 Intel Core i7，16GB DDR3；Intel Iris Pro 核显及 NVIDIA GT 750M 2GB 独显
- 原装 512GB SSD（系统显示约 500GB），128GB 现有 U 盘
- 原生保底系统：macOS Big Sur 11.7.11
- 新系统：macOS Sequoia 15.8.5（24H350），OCLP 2.5.1

### 完整实测流程

1. 恢复原生苹果系统并升级到 Big Sur，保留为可用保底系统。先备份重要数据。
2. 用官方 OCLP 下载完整 Sequoia 安装程序、制作 U 盘。构建 OpenCore 时曾因临时文件 OpenCore-RELEASE.zip 丢失失败；退出 OCLP 重新打开再构建解决。将 EFI 安装到 U 盘。
3. 磁盘工具中，在现有 APFS 容器下新增名为 Sequoia 的**宗卷**，保留旧系统 Macintosh HD，不抹除内置硬盘。制作启动 U 盘会清除所选 U 盘的数据，请认准设备。
4. 从 U 盘 EFI 进入安装环境，发现 Wi-Fi 无法连接，安装验证出错（日志含 NSURLErrorDomain -1009 和苹果服务器时间验证失败）。没有购买网卡，改为按住 Option 开机 → **U 盘 EFI Boot** → **Macintosh HD（Big Sur）**。在旧系统联网，直接打开已下载的完整 Sequoia 安装程序，选择显示所有磁盘，再选新建的 Sequoia 宗卷。保持 U 盘连接，经多次自动重启完成安装。旧系统直接原生启动时安装器会拒绝不兼容机器，关键是要经过 OpenCore 引导。
5. 首次进入新系统时暂不登录 Apple 账户，先建立本地管理员。此时没有可用 Wi-Fi、桌面为白色。在旧系统找到完整的官方 OpenCore-Patcher.pkg，复制到新系统数据卷的 Users/Shared。再进入新系统，使用上述终端安装命令（注意 -pkg 与路径之间的空格），或正常运行完整安装包。
6. OCLP 首次只列出 Modern Wireless 无线补丁。安装并重启后，Wi-Fi、Safari 联网与 iPhone 隔空投送恢复。
7. OCLP 仍没有识别出显卡补丁，检查启动 U 盘发现没有独立的 Metallib 安装包。用 iPhone 下载对应 **15.8.5-24H350** 的[官方 MetallibSupportPkg](https://github.com/dortania/MetallibSupportPkg/releases/tag/15.8.5-24H350)，隔空投送到 Mac，安装后退出并重新打开 OCLP。此时可见 Intel Haswell、NVIDIA Kepler、Modern Wireless 和 PCIe FaceTime Camera 四项补丁。
8. 运行 Start Root Patching，等待提示成功后重启。Sequoia 森林壁纸、透明 Dock 恢复，Photo Booth 摄像头实测正常。
9. 在 OCLP 中构建并安装适用于本机的 OpenCore 至内置 Apple SSD 的 EFI 分区。本机为 disk0、disk0s1，其他机器以实际磁盘标识为准。安装成功后完全关机、拔掉 U 盘，按 Option 开机，选择内置 EFI Boot（Control+回车可设为默认），再选择 Sequoia。已实测不插 U 盘可独立进入新系统，Big Sur 启动项仍保留。
10. 登录 Apple 账户，从 ChatGPT 官方下载页面安装新客户端。经过安装验证后成功登录，并直接从这台 Intel Mac 的 macOS 客户端发送和接收聊天消息。
11. 连接 ChatGPT 本地设备，实测远程执行只读命令，确认系统为 15.8.5、24H350、Intel x86_64。初期辅助功能已开启，但截图权限未开启；为 Computer Use 单独授权屏幕录制并按提示重启后，成功读取和操作 Chrome。官方 Chrome 扩展显示不可用，没有从第三方安装。本人完成 GitHub 新设备验证后，ChatGPT 通过本机 Chrome 创建了本公开仓库。

### 测试结论

已验证：新系统独立启动、Wi-Fi、Safari 联网、隔空投送、摄像头、双显卡根补丁安装成功并恢复正常桌面，以及 ChatGPT 客户端实际聊天、远程只读命令与本机 Chrome 界面控制。未完成：独立的 Codex 开发任务、长期稳定性及详细的睡眠、音频、GPU 性能测试。

截至 2026 年 12 月 27 日，在公开搜索中尚未找到同型号、同系统构建版本及新版 ChatGPT/Computer Use 完整实测的更早记录；公开检索并非穷尽，不能证明全球首例。

曾有系统设置的“软件更新”和“关于本机”进程无响应，CPU 和内存压力并不高，强制退出系统设置后恢复。建议保留 U 盘作为应急引导，提前备份，并在更新 macOS 前核实 OCLP 版本兼容性。此次关闭了 macOS 自动下载及安装；不建议无限期忽视安全更新。

截至实测日期，ChatGPT Intel 版仍可运行；OpenAI 已公告 2027 年 1 月 15 日结束官方 Intel Mac 支持，并不计划禁用现有安装，但未来兼容性不作保证。

感谢 OCLP 开发者及开源社区。整个过程利用了原有电脑、U 盘及 iPhone，没有额外购买硬件。希望这个真实案例能为遇到同样安装验证和显卡补丁问题的朋友节省时间。
