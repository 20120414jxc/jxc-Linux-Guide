# 下载镜像
打开[清华大学开源软件镜像站](https://mirrors.tuna.tsinghua.edu.cn/)
按照步骤操作
![1.jpg](./Pictures/1.jpg)
![2.jpg](./Pictures/2.jpg)
![3.jpg](./Pictures/3.jpg)
# 制作启动盘
下载好的ISO镜像，使用rufus刻录进U盘
# 警告，一旦刻录，U盘里的所有文件会消失，请先备份！

进入了live环境
![4.png](./Pictures/4.png)
# 开始安装
## archinstall安装（很简单，但是不推荐）
输入命令：
```
pacman -S archlinux-keyring
pacman -S archinstall
archinstall
```
然后就是人类可以看懂的界面了
1. 第一个需要选择的语言选英文，选择中文会乱码。
2. 第二个选择语言选择zh-cn.utf-8。镜像地区选择china。
3. 时区选择shanghai
4. 磁盘分区选择自动。这样会使用整个硬盘，硬盘内的数据全部丢失，如果想和Windows共存，搜索archlinux简明安装指南 使用空格键选中第一个磁盘，回车，文件系统选择btrfs。
5. 网络配置选择最后一项
6. 到达附加软件包，搜索vim，nano，openssh，一旦看到需要的软件包，回车，然后用方向键移到上边 使用空格选中。
7. 最后点击确定即可安装
# 注：当你想使用ssh连接live环境时，你可以输入
```
passwd root
```
更改root用户密码，需要输两遍密码，输的时候看不见。
启动sshd服务
```
systemctl start sshd
```
查看IP地址
```
ip a
```
有二个IP地址，选择不是127.0.0.1的那个。
到任意一个电脑，如果是win7，win8，win8.1，win10 1809以前的，去清华大学开源软件镜像站的获取下载链接蓝色按钮，上边选应用软件，左侧选择git，下载64bit,exe，安装，打开git bash，输入
```
ssh root@<live环境的IP地址>
```
输入你刚才设置的密码，密码不会显示，连接成功，你就可以选择2个语言都为中文，因为win有中文字体，这样archinstall也变成了中文。
如果是win10 1809及以后的所有Windows版本，都自带ssh，直接输入
```
ssh root@<live环境的IP地址>
```
输入密码即可连接。
如果是Linux，直接输入
```
ssh root@<live环境的IP地址>
```
然后输入密码即可。
如果没有命令，使用系统的包管理器安装openssh
Debian系发行版
```
sudo apt update && sudo apt install openssh
```
Arch系发行版
```
sudo pacman -S openssh
```
RHEL系发行版
```
sudo dnf install openssh
```
如果提示未找到命令
```
sudo yum install openssh
```
手机上可以用zerotermux或者termux
```
pkg update && pkg upgrade -y && pkg install openssh -y
```
注意，由于可以使用的电脑有中文字体，所以连接好后，archinstall的语言也可以选为中文

## 手动安装（全盘安装）
### 前期准备
#### 必须备份硬盘数据，并且使用DG磁盘分区工具将所有分区删除
#### 学习引导和分区
### 电脑的引导
常见的引导方式有UEFI和BIOS
BIOS常见于旧的电脑，UEFI常见于新的电脑
我们可以在archlive环境下查看引导方式
```
ls /sys/firmware/efi
```
如果可以看见一大堆文件，就是UEFI引导，如果输出No等词，就是BIOS引导
这对之后安装有重要作用
### 分区的介绍
分区就是将硬盘分成一个或多个区域，每个区域都可以有不同的文件系统，举个小白熟悉的例子，Windows的每个盘符对应的就是一个分区
分区是安装Arch Linux的重要一步，它决定了系统在硬盘上的布局和性能。
#### 调大字体(可选)
```
setfont -d
```
#### 连接网络
如果是有线网络，电脑会自动连接
使用以下命令查看网络连接
```
ip a
ping bililibili.com -c 4
```
![5.png](./Pictures/5.png)
如果enp1s0下边有192.168.x.x的IP地址，并且ping成功，说明有线网络连接成功
如果是无线网络，需要手动连接
```
device list #列出设备

station wlan0 scan #扫描网络

station wlan0 get-networks #列出所有扫描的wifi

station wlan0 connect 【此处是你的wifi名字（不能是中文）】

exit #退出连接工具
```
#### 同步时间
```
timedatectl
```
![6.png](./Pictures/6.png)
如果出现以上情况，说明时间同步成功
如果没有，说明时间同步失败，需要手动同步时间
```
timedatectl set-ntp true
```

#### BIOS分区布局
先复习和学习新概念，参见[Linux文件系统](Linux基础知识/3.Linux文件系统.md)和[btrfs文件系统](./btrfs文件系统.md)
为了正常使用快照，根分区必须是btrfs文件系统，要想恢复内核，装载内核的/boot必须是btrfs文件系统
所以，我们只需一个分区即可，挂载点为/，内核与grub引导器装入/boot目录,不过建议再加一个swap分区，swap分区作用和Windows的虚拟内存相同，用于存储内存中的不活跃数据，减少内存压力
##### 分区
(建议使用ssh连接live环境，避免敲错命令)
首先运行
```
lsblk -pl
```
示例输出
```
NAME       MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
/dev/loop0   7:0    0 999.4M  1 loop /run/archiso/airootfs
/dev/sr0    11:0    1   1.5G  1 rom  /run/archiso/bootmnt
/dev/vda   254:0    0    20G  0 disk 
```
看硬盘容量确定你要使用的硬盘，一般为/dev/sda或者其他，根据实际情况选择。
**注意！硬盘要选对！这里是全盘安装！硬盘数据会全部丢失！**
##### 分区
运行
```
cfdisk /dev/sda
```
/dev/sda是你要使用的硬盘，根据实际情况选择
如果是新硬盘，选择dos
如果是用过的硬盘，要转化为dos
```
wipefs -a /dev/sda
```
然后用cfdisk选择dos
接下来使用tab键选择底下的菜单栏到new，回车，会让你创建一定大小的分区，删除前边的xxG，然后需要知晓你内存大小和硬盘大小，输入<内存大小>G，回车，然后回车，然后使用tab键移动到下方菜单栏的type，回车，使用方向键选中Linux swap / Solaris，回车。
用下键选中上方的Free space，回车，输入<硬盘大小>时，无须操作，直接回车，然后回车，然后使用tab键移动到下方菜单栏的Write，再输入yes，然后回车，分区完成。用tab键移动到下方菜单栏的Quit，回车，退出cfdisk
此时运行
```
lsblk -pl
```
查看分区情况，示例输出
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0    7:0    0 999.4M  1 loop /run/archiso/airootfs
sr0     11:0    1   1.5G  1 rom  /run/archiso/bootmnt
vda    254:0    0    20G  0 disk 
├─vda1 254:1    0     4G  0 part 
└─vda2 254:2    0    16G  0 part 
```
##### 格式化分区
运行以下命令格式化分区为btrfs文件系统
```
mkfs.btrfs /dev/vda2

#加上 -f 参数可以强制格式化

```
运行以下命令格式化swap分区
```
mkswap /dev/vda1
```
##### 挂载分区
```
mount -t btrfs /dev/vda2 /mnt

```
创建子卷
```

btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
umount /mnt
```
挂载子卷
```
mount -t btrfs -o subvol=/@,compress=zstd /dev/vda2 /mnt
mount --mkdir -t btrfs -o subvol=/@home,compress=zstd /dev/vda2 /mnt/home
swapon /dev/vda1
```
复查挂载
```
df -h
```
示例输出
```
Filesystem      Size  Used Avail Use% Mounted on
dev             1.8G     0  1.8G   0% /dev
run             2.0G  9.1M  1.9G   1% /run
/dev/sr0        1.5G  1.5G     0 100% /run/archiso/bootmnt
cowspace        256M  488K  256M   1% /run/archiso/cowspace
/dev/loop0     1000M 1000M     0 100% /run/archiso/airootfs
airootfs        256M  488K  256M   1% /
tmpfs           2.0G     0  2.0G   0% /dev/shm
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
tmpfs           2.0G     0  2.0G   0% /tmp
none            1.0M     0  1.0M   0% /run/credentials/systemd-resolved.service
tmpfs           2.0G  2.7M  2.0G   1% /etc/pacman.d/gnupg
none            1.0M     0  1.0M   0% /run/credentials/systemd-networkd.service
none            1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs           391M  8.0K  391M   1% /run/user/0
/dev/vda2        16G  6.2M   16G   1% /mnt
/dev/vda2        16G  6.2M   16G   1% /mnt/home
```
##### 选择镜像
```
printf '%s' 'Server = https://mirrors.cernet.edu.cn/archlinux/$repo/os/$arch
' | sudo tee /etc/pacman.d/mirrorlist
```
#### 安装基础系统
```
pacstrap -K /mnt base linux linux-firmware btrfs-progs networkmanager vim nano sudo amd-ucode zsh zsh-completions

# -K 初始化密钥
# base 基础系统
# linux 内核
# linux-firmware 固件
# btrfs-progs Btrfs文件系统的管理工具
# networkmanager 网络服务
# vim nano 文本编辑器
# sudo 权限管理
# amd-ucode 微码，修复和优化 CPU，Intel 用户安装 intel-ucode
# zsh 命令行shell，比bash更加强大，推荐使用
# zsh-completions zsh的自动补全插件
```
生成fstab文件
```
genfstab -U /mnt >> /mnt/etc/fstab
```
#### 配置系统
##### 进入系统
```
arch-chroot /mnt
```
##### 配置时区
```
timedatectl set-timezone Asia/Shanghai
```
##### 同步硬件时钟
```
hwclock --systohc
```
##### 本地化
1.编辑/etc/locale.gen文件
```
vim /etc/locale.gen
```
按i键进入编辑模式，将#en_US.UTF-8 UTF-8和#zh_CN.UTF-8 UTF-8的注释去掉，按下esc键退出编辑模式，输入:wq保存并退出vim
2.生成locale文件
```
locale-gen
```
##### 设置主机名
```
vim /etc/hostname

```
按i键进入编辑模式，输入主机名，按下esc键退出编辑模式，输入:wq保存并退出vim
##### 设置root密码
```
passwd
```
输入过程不显示，直接输入回车即可。

##### 配置引导
1. 安装GRUB引导程序
```
pacman -S grub efibootmgr

```
2. 配置GRUB引导程序
```
grub-install /dev/vda
```
**注意：/dev/vda是你要使用的硬盘，后边不能有数字，比如/dev/vda1**
3. 生成GRUB配置文件
```
grub-mkconfig -o /boot/grub/grub.cfg
```
##### 配置网络服务
启动网络服务
```
systemctl enable NetworkManager
```
systemctl 是systemd的命令行工具，用于管理系统服务。
##### ssh 配置(可选)
ssh介绍：
```
SSH（Secure Shell）是一种加密的网络协议，用于在两个计算机之间安全地传输数据。

1. 安装ssh服务器
```
pacman -S sshd
```
2. 配置ssh服务器
```
systemctl enable sshd
```
3. 启动ssh服务器
```
systemctl start sshd
```
4. 配置ssh服务器
```
systemctl enable sshd
```
5. 启动ssh服务器
```
systemctl start sshd
```
6. 配置ssh服务器
```
systemctl enable sshd
```
##### 退出系统
```
exit
```
##### 重启系统
```
reboot
```
[[第一次启动arch]]