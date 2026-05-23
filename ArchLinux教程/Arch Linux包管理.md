# pacman
pacman 是 Arch Linux 系统的核心包管理器，名字源于 Package Manager。它能帮你安装、升级、删除软件，并自动处理依赖。使用.pkg.tar.zst包。

## 核心操作

### 1. 更新系统
建议运行任何安装操作前先更新，以保证系统状态最新。

```bash
sudo pacman -Syu
```

参数拆解：-S (同步/操作包) + -y (刷新仓库) + -u (升级系统)
**注意！系统全面更新不能中断！**
### 2. 查找软件

```bash
pacman -Ss 关键词    # 在仓库中搜索
pacman -Qs 关键词    # 在已安装包中搜索
pacman -Qi 包名      # 显示已安装包的详细信息
```

### 3. 安装软件

```bash
sudo pacman -S 包名          # 从仓库安装
sudo pacman -U 包名.pkg.tar.zst  # 安装本地 .pkg 文件
```

### 4. 删除软件

```bash
sudo pacman -R 包名          # 删除（但保留依赖和配置文件）
sudo pacman -Rs 包名         # 删除 + 删其孤立的依赖（推荐）
sudo pacman -Rns 包名        # 再 + 删全局配置文件（彻底清理）
```

### 5. 清理缓存
下载的安装包缓存在 /var/cache/pacman/pkg/，随时间推移会很大。

```bash
sudo pacman -Sc     # 删除已卸载的旧包缓存
sudo pacman -Scc    # 清空所有缓存（谨慎操作）
```
##  pacman软件源
## pacman软件源介绍
pacman软件源，就是pacman包管理器下载软件的地址列表。它像是一个巨大的网上仓库，告诉系统“去哪里下载软件包及其更新”。
这个列表的具体配置，就写在 /etc/pacman.d.mirrorlist这个文件(系统软件源)，这个源有core，extra，multilib，testing(测试，不建议启用)，可以在/etc/pacman.conf中启用或禁用。
一个标准的/etc/pacman.d/mirrorlist为：
```
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch
#后边可以添加多行官方镜像源
```
一个标准的/etc/pacman.conf核心代码为：
```
[core]
Include = /etc/pacman.d/mirrorlist

[extra]
Include = /etc/pacman.d/mirrorlist

[multilib]
Include = /etc/pacman.d/mirrorlist
#这里三大可靠组建启用
```
下边还可以添加第三方源，例如arch4edu，archlinuxcn，blackarch等
### 添加arch4edu源：
运行以下代码导入密钥(密钥是让pacman信任一个源的唯一凭证)(也可以在没有密钥的情况下强制信任)：
```
sudo pacman-key --recv-keys 7931B6D628C8D3BA
sudo pacman-key --finger 7931B6D628C8D3BA
sudo pacman-key --lsign-key 7931B6D628C8D3BA
```
导入源：
```
printf '%s' '[arch4edu]
Server = https://mirrors.cernet.edu.cn/arch4edu/$arch
' | sudo tee -a /etc/pacman.conf
```
## 添加archlinuxcn源
运行以下代码导入密钥：
```
sudo pacman -Sy archlinuxcn-keyring
```
导入源：
```
printf '%s' '[archlinuxcn]
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch
' | sudo tee -a /etc/pacman.conf
```
## 添加blackarch源：
运行以下代码导入密钥：
```
pacman-key --recv-keys 7533BAFE69A25079
pacman-key --finger 7533BAFE69A25079
pacman-key --lsign-key 7533BAFE69A25079
sudo pacman -Sy blackarch-keyring
```
导入源：
```
printf '%s' '[blackarch]
Server = https://mirrors.tuna.tsinghua.edu.cn/blackarch/$repo/os/$arch
' | sudo tee -a /etc/pacman.conf
```
然后强制刷新软件列表并且全面更新系统：
```
sudo pacman -Syyu
```
**注意！系统全面更新不能中断！**


# aur
尽管arch的官方源和第三方源已经让软件无比丰富，但是还有些软件无法安装，这是，aur就起作用了！
## aur介绍
AUR（Arch User Repository，Arch 用户软件仓库）是一个由社区维护的软件仓库，主要存放官方源里没有的软件。它的核心工作方式是：用户提供 PKGBUILD 脚本，再由你本地的 makepkg 工具根据脚本自动下载源码、编译并打包成 .pkg.tar.zst 文件，最后用 pacman 安装。
**千万不要安装aur上边无人维护，使用的包或者来源不明的包！因为aur不像archlinux官方源，archlinixcn，arch4edu，blackarch源一样，它的软件没有任何审核机制！**
如何使用 AUR
## 如何安装aur包？
1. 手动方式（最原始、最安全）

```bash
git clone https://aur.archlinux.org/软件包名.git
cd 软件包名
makepkg -si   # -s 自动处理依赖，-i 安装
```

- 优点：能清楚看到 PKGBUILD 内容，安全性可控
- 缺点：依赖需要手动解决（虽然 -s 会用 pacman 自动装，但升级得重复操作）

2. 使用 AUR 助手（更方便）

yay 和 paru 是最常用的助手，它们封装了上述流程，用法几乎和 pacman 一样。

安装 yay和paru：

```bash
sudo pacman -S --needed git base-devel yay paru #注意！由于国内特殊网络环境，从源码编译yay和paru不现实，所以archlinuxcn上有编译好现成的包，需要添加archlinuxcn源！

```
如果你没有从头到尾读这篇文章，参见[[Arch Linux包管理#添加archlinuxcn源]]！
## 安装一个aur包
```
paru -S <包名>
yay -S <包名>
#一般来说，paru更现代化，但是某些包安装不成功时，请尝试yay！
#注意，paru和yay也可以安装pacman包，它们会首先查找pacman包，如果有，安装，如果没有，从aur查找
#注意，请勿使用管理员身份运行aur助手，包括切换至root终端运行或者在命令前加上sudo，不过如果用aur助手安装pacman包是没有问题的。
```
```
paru #全面系统更新(含aur包)(以后想更新系统用这个也可以，与pacman相同，千万不要中断！)
yay #全面系统更新(含aur包)(以后想更新系统用这个也可以，与pacman相同，千万不要中断！)
```
## aur助手如何编译aur包
AUR 助手（以 yay 为例）安装 AUR 包的过程，本质上是将手动操作自动化。下面分解其内部步骤：
完整工作流程
执行 yay -S 包名 后，yay 会依次做以下事情：
1. 查询与交互

- 搜索 AUR 和官方源中匹配的包
- 如果找到多个结果，会让你选择安装哪个
- 检查依赖关系（包括 AUR 依赖），列出待安装列表

2. 获取 PKGBUILD（关键步骤）

```bash
# 等效手动操作
git clone https://aur.archlinux.org/包名.git
cd 包名
```

- 默认下载到 ~/.cache/yay/包名/
- 如果已存在，会 git pull 更新

3. 审查 PKGBUILD（可选）

- 默认会暂停并显示 PKGBUILD 内容（可通过 --nopgcheck 等参数跳过）
- 按 q 退出查看后，询问是否继续（输入 Y 确认）

4. 解析依赖

- 检查 depends 和 makedepends
- 官方依赖：直接调用 sudo pacman -S 安装
- AUR 依赖：递归回到步骤 2，先安装依赖包

5. 构建软件包

```bash
# 等效手动操作
makepkg -s
```

- -s 自动处理缺失依赖（实际步骤4已处理）
- 实际执行：./configure && make && make install（或其他编译命令，取决于 PKGBUILD）

6. 安装

```bash
# 等效手动操作
sudo pacman -U 生成的包名.pkg.tar.zst
```

- 生成 .pkg.tar.zst 文件
- 调用 pacman 安装到系统

7. 清理缓存（可选）

- 默认保留构建目录（方便下次增量更新）
- 可通过 yay -Sc 清理未安装的缓存

关键区别：预编译包 vs 源码包
二进制包 -bin 直接下载预编译程序，跳过 makepkg -s 中的编译步骤。
源码包为无后缀或-git 需完整编译（可能耗时很长），慢（依赖项目大小），经常到github上边克隆代码，受国内网络环境影响。
# AppImage
## AppImage介绍
 AppImage 是一种 Linux 下的便携式软件打包格式，它的核心理念是“一个应用 = 一个文件”。

简单来说，它的目标就是：下载，双击，运行。就像 Windows 上的 .exe 绿色软件或 macOS 上的 .app，无需安装，即用即走。

## 核心优势
- 无需安装，开箱即用：下载后只需赋予执行权限就能直接运行，不会污染系统环境，卸载时直接删除文件即可。
- 跨发行版兼容：一次打包，能在 Ubuntu、Fedora、Debian、Arch 等绝大多数主流 Linux 发行版上直接运行。
- 依赖自包含，无冲突：软件所需的库文件都打包在里面，与系统其他软件隔离，彻底告别“依赖地狱”。
- 极致便携：可以放在 U 盘里，插到任何一台 Linux 电脑上直接运行。

## 主要局限
- 文件体积较大：因为包含了所有依赖，体积通常比普通安装包大不少。
- 更新不够方便：没有内置自动更新，通常需要手动下载新版文件覆盖。
- 系统集成有限：默认不会自动创建开始菜单快捷方式和文件关联，可以借助 AppImageLauncher 这类工具来解决。
- 安全性依赖来源：默认没有沙箱隔离，运行时拥有你用户的权限，请务必从官网或 GitHub  Releases 等可信渠道下载。

## 如何使用
1. 下载文件：获得后缀为 .AppImage 的文件。
2. 赋予权限：在终端执行 chmod +x 你的软件.AppImage，或者在文件管理器右键属性里勾选“允许作为程序执行”。
3. 双击运行：直接双击文件即可启动。如果想把图标放到菜单里，可以安装 AppImageLauncher 来帮忙。
# flatpak
这里不过多介绍，安装：
```
sudo pacman -Sy flatpak
```
剩下的东西参见[[Debian包管理#flatpak教程]]

# 常用软件安装
```
yay -S git base-devel vim nano vim neovim wget curl aria2 fastfetch yazi zsh btop htop top snapper timeshift wps-office onlyoffice-bin libreoffice obsidian firefox linuxqq-appimage wechat-appimage code 
```
git 分布式版本控制系统(必装)
base-devel 编译工具集（gcc/make等）(必装)
vim/nano/neovim 终端文本编辑器（nano最简，vim/neovim功能强大）(必装)(neovim后边有美化教程)
wget/curl 命令行文件下载工具(必装)
aria2 多线程加速下载工具(必装)
fastfetch 系统信息显示工具（neofetch升级版，速度更快）(必装)
yazi 终端下的文件管理器（Rust编写，支持图片预览）(必装)
zsh 功能强大的shell（常搭配oh-my-zsh使用）(必装)(后期美化，参见[[Debian shell美化]])
btop/htop/top 系统资源监控（top最简，htop交互更强，btop界面最炫酷）
snapper 文件系统快照管理工具（需配合btrfs使用）(必装)(后边会讲)
timeshift 系统备份恢复工具（类似Windows系统还原）
wps-office WPS办公套件（兼容MS Office最佳）
onlyoffice-bin ONLYOFFICE办公套件（界面现代）
libreoffice 开源办公套件（功能最全）
obsidian Markdown笔记软件（双向链接、知识管理）
firefox 火狐浏览器(必装)
linuxqq-appimage - QQ的AppImage打包版，无需编译，安装极快
wechat-appimage - 微信的AppImage打包版，无需编译，安装极快
code - Visual Studio Code（微软开源编辑器）
不少包可以按照自己的需要安装。
需要常用软件？请先先安装桌面环境[[kde桌面环境]]或者你有了桌面环境，[[常用软件安装]]