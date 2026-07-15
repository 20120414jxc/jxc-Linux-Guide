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

## 手动安装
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
#### BIOS分区布局
先复习和学习新概念，参见[Linux文件系统](Linux基础知识/3.Linux文件系统.md)和[btrfs文件系统](./btrfs文件系统.md)
为了正常使用快照，根分区必须是btrfs文件系统，要想恢复内核，装载内核的/boot必须是btrfs文件系统
所以，我们只需一个分区即可，挂载点为/，内核与grub引导器装入/boot目录,不过建议再加一个swap分区，swap分区作用和Windows的虚拟内存相同，用于存储内存中的不活跃数据，减少内存压力
##### 分区
(建议使用ssh连接live环境，避免敲错命令)
首先运行
```
lsblk -ptl
```
示例输出
```
NAME       ALIGNMENT MIN-IO OPT-IO PHY-SEC LOG-SEC ROTA SCHED       RQ-SIZE   RA  WSAME
/dev/loop0         0    512      0     512     512    1 none            128 2560     0B
/dev/sr0           0   2048      0    2048    2048    1 mq-deadline      64  256     0B
/dev/vda           0    512      0     512     512    1 mq-deadline     256 8192     0B
```




[[第一次启动arch]]