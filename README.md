## OpenCore 1.0.8 升级记录

- 本次分支：`update/opencore-1.0.8-tahoe-26.7.3`，目标系统写作 macOS Tahoe 26.7.3；Haswell-ULT 平台尚未完成适配验证，不能视为 Tahoe 可用承诺。
- 引导升级至 OpenCore 1.0.8 RELEASE，补齐配置字段与 `HideVerbose`，移除旧 ApfsDriverLoader，修正 UIScale 与 BlessOverride。
- 更新 Lilu 1.7.2、WhateverGreen 1.7.1、AppleALC 1.9.8；FakeSMC、FakePCIID、ApplePS2SmartTouchPad、ATH9KFixup 和 RealtekRTL8111 按原配置保留。
- 原 EFI 备份：`Backup/EFI-master-4b54fc4ed728.zip`，SHA-256 `54f9ee4cd1232c367ff91abdf0aa4dabe9578f7b29f3a92675f1ccb396f5f5ff`。
- 配置 SHA-256：`0823f9761f9e745219a2a4c81ddf7b89f3395442ff9100f9e7ac57b72cf0258c`。
- OpenCore 1.0.8 `ocvalidate` 结果为 `No issues found.`；启用路径和 Kext 文件检查通过。
- AppleHDA、HD 4400、NVIDIA 820M 与 Atheros 无线在 Tahoe 下均未验证。

### Laptop Configuration

```
Computer model              Asus F455LD Notebook 
CPU                         Intel Core i5-4210u 
Operate System              macOS Mojave + Windows 10 Professional Workstation + Ubuntu 18.04 LTSB 
Main board                  Asus X455LD Intel Haswell-ULT - Lynx Point-LP 
Discret egraphics           Nvidia GeForce 820M 2G 
Integrated graphics         Intel HD Graphics 4400 
Audio                       Realtek @ Intel Lynx Point-LP  High Definition Audio (CX20751) 
Ethernet                    Realtek RTL8168/8111/8112 Gigabit Ethernet Controller / Asus 
Wireless network adapter    Atheros AR956X 
```

### Working
> Backlight Controller

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Backlight-Controller.png)

> Full Power Manager

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Full-Power-Manager-1.png)

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Full-Power-Manager-2.png)

> SmartTouch Pad

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/SmartTouchPad-1.png)

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/SmartTouchPad-2.png)

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/SmartTouchPad-3.png)

> Fake Mouse

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/FakeMouse.png)

> Audio

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Audio-Insert-Headphone.png)

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Audio-Remove-Headphone.png)

> Bluetooth(Have set some fake to disable)

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Bluetooth.png)

> Ethernet

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Ethernet.png)

> Wireless

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Wireless.png)

> Graphics

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Graphics.png)

> USB

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/USB.png)

> Bettery

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Bettery.png)

> PCI List

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/PCI-List.png)

> Brightness Control

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Brightness-Control.png)

> Audio Control

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Audio-Control-1.png)

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Audio-Control-2.png)

> About

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/About.png)

> Display built in

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/Display-Built-In.png)

> HDMI Audio

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/HDMI-Audio-1.png)

![](https://raw.githubusercontent.com/athlonreg/ASUS-F455LD-i5-4210u/master/Screens/HDMI-Audio-2.png)

### Contribute
I will appreciate if somebody can improve the configurator files。

And you can fork my repo to you github and commit some feature work to push to dev branch, then pull a request, i will check the work you do, and merge to master ´◡`

### Credits
- [syscl](https://github.com/syscl)
- [RehabMan](https://github.com/RehabMan)
- [PMheart](https://github.com/PMheart)
- [chunnann](https://github.com/chunnann)
- [vit9696](https://github.com/vit9696)
- [lvs1974](https://github.com/lvs1974)
- so on ...

### Changelog
More information to click [Changelog](https://github.com/athlonreg/ASUS-F455LD-i5-4210u/blob/master/Changelog.md)


