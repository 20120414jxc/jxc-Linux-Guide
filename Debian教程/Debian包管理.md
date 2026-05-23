# Debian的包管理由2个程序组成，它们分别是apt和flatpak
# apt教程
## apt介绍
APT（Advanced Packaging Tool）是 Debian 及其衍生发行版（如 Ubuntu）的核心软件包管理器。它简化了在 Linux 系统上安装、更新、升级和卸载软件的过程，核心价值在于自动解决软件包之间的依赖关系。
软件包格式为.deb
简单来说，当你安装一个软件时，APT会自动找出它需要哪些其他组件才能运行，并一并帮你装好；删除时也能清理不再需要的依赖。
##  依赖是什么
简单来说，依赖就是一个软件正常运行所必需的其他软件或库。

## 为什么要有依赖？

这是为了避免重复造轮子，让开发更高效，软件体积也更小。

1. 代码复用：很多软件都需要解压 zip 文件，不必每个软件都自己写一套代码，而是共同依赖一个叫 libzip 的共享库就行。
2. 功能组合：开发一个视频播放器，不必从零开始写编解码功能，可以依赖独立的解码库。这种模块化让开发更灵活，也便于维护。
## apt常用命令(暂时不要执行)
```
sudo apt update #刷新软件包列表

sudo apt upgrade #升级系统软件

sudo apt full-upgrade #彻底升级系统(必要时还会删除部分依赖包来满足依赖关系，不过我用了无数次，没有出错)

sudo apt search <包名> #搜索包

sudo apt info <包名> #查看包信息

sudo apt install <包名> #安装包，后边可以跟上多个包名

sudo apt remove <包名> #卸载包(保留配置文件)

sudo apt purge <包名> #卸载包并且移除配置文件
```
##  apt软件源
APT软件源，就是APT包管理器下载软件的地址列表。它像是一个巨大的网上仓库，告诉系统“去哪里下载软件包及其更新”。

这个列表的具体配置，就写在 /etc/apt/sources.list 这个文件（Debian12以及之前的版本默认在这里）（系统源），以及 /etc/apt/sources.list.d/ 文件夹内的 .list 文件里（一般为附加的第三方源，但是从Debian13开始，系统源默认存放在这个文件夹，具体文件为debian.sources，并且格式为deb22格式，后边我们会讲）。

普通格式源示例：
```
# 默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释
deb https://mirrors.cernet.edu.cn/debian/ trixie main contrib non-free non-free-firmware
deb-src https://mirrors.cernet.edu.cn/debian/ trixie main contrib non-free non-free-firmware

deb https://mirrors.cernet.edu.cn/debian/ trixie-updates main contrib non-free non-free-firmware
deb-src https://mirrors.cernet.edu.cn/debian/ trixie-updates main contrib non-free non-free-firmware

deb https://mirrors.cernet.edu.cn/debian/ trixie-backports main contrib non-free non-free-firmware
deb-src https://mirrors.cernet.edu.cn/debian/ trixie-backports main contrib non-free non-free-firmware

# 以下安全更新软件源为官方源配置
deb https://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware
deb-src https://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware

```
deb22源格式示例
```
Types: deb
URIs: https://mirrors.cernet.edu.cn/debian
Suites: trixie trixie-updates trixie-backports
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

# 默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释
Types: deb-src
URIs: https://mirrors.cernet.edu.cn/debian
Suites: trixie trixie-updates trixie-backports
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

# 以下安全更新软件源为官方源配置
Types: deb
URIs: https://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb-src
URIs: https://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

```
上边这些是中国教育源，可以根据你的位置自动选择源，比如在山西，下载软件包时自动选择至南洋理工大的镜像站。

## 国内外源的区别
- 官方源：服务器在国外，国内访问可能很慢。
- 镜像源：由国内厂商（如阿里云、清华、中科大）同步的副本，下载速度快，内容与官方一致，是国内用户的普遍选择。
## 如何换成国内源？
访问[教育源](https://help.mirrors.cernet.edu.cn/debian/)
配置前一定要确认自己Debian版本，建议老手使用其他版本的源
建议使用快速配置，更加保险可靠。
然后运行命令
```
sudo apt update #刷新软件列表
sudo apt full-upgrade -y #彻底系统升级
sudo apt autoremove -y #删除孤儿包(无用依赖)
sudo apt clean #(清除缓存)
```
## 从软件源上看，Debian有哪些版本
1. 稳定版：截止2026.5.20，稳定版为Debian13，但是Debian12，11仍旧支持
2. testing：软件包更新，有些不稳定
3. sid：软件包最新，不稳定
## 附加源可以选什么？
由于Debian稳定版软件包较旧，某些软件比如firefox还是长期支持版本，包名为firefox-esr，比标准版缺少一些功能，所以可以添加firefox源。
添加方法[Mozilla教育源](https://help.mirrors.cernet.edu.cn/mozilla/)
**重要提示！**
添加源时需要按照[火狐官方网站](https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-deb-package-for-debian-based-distributions)的方法导入密钥，再导入教育源（不使用教育源的密钥导入方法）。

然后：
```
sudo apt update 
sudo apt full-upgrade -y
sudo purge firefox-esr -y #如果安装了forefox-esr
sudo apt install firefox firefox-l10n-zh-cn #这个是汉语包
```
## 云端仓库没有我们所需要的软件怎么办？
如果这个软件有.deb包，下载它，然后运行`sudo apt install <软件包路径>`
## apt的局限性
APT 的“依赖地狱”问题由来已久。
1. 强依赖与冲突：APT 包通常不携带所有依赖，而是声明对系统库的“强依赖”关系。当软件A需要 libX v1.0，而软件B需要 libX v2.0 时，就会发生依赖冲突，导致两者无法同时安装。
2. 多版本共存困难：由于依赖直接安装到系统核心目录，APT 体系下很难让同一软件的不同大版本（如 GIMP 2.10 和 GIMP 3.0）干净地共存。
3. 系统升级风险：添加过多的第三方 APT 源（PPA）后，在系统大版本升级（如 Ubuntu 22.04 升到 24.04）时，极易因依赖不匹配而升级失败，甚至拖垮系统。
于是，flatpak出场了
# flatpak教程
## flatpak介绍
Flatpak 是一个为 Linux 设计的通用软件打包和沙盒运行框架。它的核心目标是：让开发者一次打包，就能在所有 Linux 发行版上运行，同时通过沙盒技术提升系统安全性。

要理解 Flatpak，关键是搞懂它几个独特的设计：

1. 运行时 (Runtime)：相当于一套完整的、与系统隔离的“基础系统库”（如 GNOME 或 KDE 库），不同应用可以共享它。这是应用跨发行版运行的关键。
2. 应用包 (App)：开发者打包好的软件本体。
3. 远程仓库 (Remote)：官方的通用仓库是 Flathub，你可以把它理解成 Flatpak 世界的“应用商店”。
4. 沙盒 (Sandbox)：每个 Flatpak 应用都运行在严格隔离的环境里，默认无法访问你的个人文件、网络或硬件设备。权限需要你主动授予，这极大限制了恶意软件的破坏力。
## 如何安装并配置？
1. 使用apt安装flatpak
```
sudo apt update && sudo apt install flatpak -y # 加上-y可以无需确认，直接安装
```
2. 添加远程源
```
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
sudo flatpak remote-modify flathub --url=https://mirrors.cernet.edu.cn/flathub
```
flatpak常用命令
```
sudo flatpak update #升级系统软件包
sudo flatpak search <包名> #搜索包
sudo flatpak info <包名> #查看包信息
sudo flatpak install <包名> #安装包，后边可以跟上多个包名
sudo flatpak run <包名> #运行包(也可以到桌面环境菜单寻找)
sudo flatpak uninstall <包名> #卸载包
```
# 常用apt软件
krita 专业绘画
gimp 照片编辑
kdenlive 视频编辑
vlc 视频播放
build-essential cmake gdb 必装，编译工具链
audacity 音频编辑
obsidian markdown文件阅读器(本教程可以用此软件查看)

# 下一章：
[[Debian shell美化]]
