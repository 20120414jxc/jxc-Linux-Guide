# 最小化安装(不带应用)
## 开始安装
```
sudo pacman -Syyu plasma-desktop networkmanager noto-fonts noto-fonts-cjk noto-fonts-emoji pipewire pipewire-pulse konsole plasma-x11-session
sudo systemctl enable --now NetworkManager plasmalogin
```
`plasma-desktop`是基础桌面环境，`networkmanager`是网络管理器，`noto-fonts noto-fonts-cjk noto-fonts-emoji`是中文字体，不装会乱码，`pipewire pipewire-pulse`是音频服务，`konsole`可以让你在安装好后进入桌面敲命令，`plasma-x11-session`让你有x11显示协议的kde桌面环境。
`sudo systemctl enable --now NetworkManager plasmalogin`这是为了开机自启动网络管理软件和登录管理器。
接下来登录管理器应该会启动，点击左下角的plasma(wayland)，切换为plasma(x11)，然后输入密码，登录。
打开左下角的启动器(类似于Windows的开始菜单)，找到konsole，接着敲代码(你仍然可以在ssh中敲代码)
## 补充软件
```
sudo pacman -S dolphin konsole kate ark gwenview okular plasma-nm plasma-pa kdeconnetc spectacle kcalc kio-admin ffmpegthumbs packagekit-qt6
```
Dolphin（文件管理器）
Konsole（终端）
Kate（文本编辑器）
Ark（压缩解压）
Gwenview（看图）
Okular（PDF/文档查看）
plasma-nm（网络托盘）
plasma-pa（音量托盘）
spectacle（截图）
kcalc（计算器）
KDE Connect（手机电脑协同）
kio-admin（以管理员身份编辑文件）
ffmpegthumbs（视频缩略图）
packagekit-qt6（软件中心后台支持）
# 带一些常用软件
```
sudo pacman -Syu plasma
```
# 带很多软件
```
sudo pacman -Syu plasma-meta
```
# 带kde所有软件
```
sudo pacman -Syu kde-applications-meta
```
[[常用软件安装]]