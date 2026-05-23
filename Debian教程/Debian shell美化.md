前边我们说到zsh自定义强大[[5.Linux shell介绍#Linux Shell 是什么？]]并且默认bash太丑了，怎么办？
我要使用tmoe-tool美化终端，这个工具以后也要用的，功能很多。
```
git clone https://gitee.com/mo2/linux.git #克隆仓库
cd linux
chmod +x debian.sh
./debian.sh
```
运行后应该是这样的
![[Screenshot_20260521_220013_com_termux_TermuxActivity.jpg]]
点击键盘上的右键，把红色区域移到`Manager`
![[Screenshot_20260521_220414_com_termux_TermuxActivity.jpg]]
回车
![[Screenshot_20260521_220454_com_termux_TermuxActivity.jpg]]
使用下键移到美化终端这一项
![[Screenshot_20260521_220546_com_termux_TermuxActivity.jpg]]回车
![[Screenshot_20260521_220612_com_termux_TermuxActivity_edit_117521222575115.jpg]]
回车
![[Screenshot_20260521_220720_com_termux_TermuxActivity_edit_117601920525397.jpg]]
回车
上边的说明内容如下：
```
您已安装zsh,之后可以单独输zshtheme -h来获取切换主题的帮助信息,输 zsh-i进入zsh插件管理工具。                                             You have installed zsh,type zshtheme -h to get theme help info,type zsh-i to start tmoe-zsh tool.                                           ------------                                                        插件名称PLUGIN NAME:z
    命令COMMAND:z                                                       Description:记录访问目录，输z获取,输$(z 目录名称)快速跳转           若您曾访问过~/sd/Download，则您可以输z Down或z load来快速跳转， 访问列表可以输 z获取。                                                  This plugin defines the [z command](https://github.com/rupa/z) that tracks your most visited directories and allows you to access them with very few keystrokes.                                            Just type z                                                         ------------
    插件名称PLUGIN NAME:colored-man-pages                               命令COMMAND:man                                                     Description: man手册彩色输出 This plugin adds colors to man pages..                                                                     输入man 软件包或命令名称获取该软件包的文档。
    用法示例：man ssh高亮显示ssh-client的文档（用户手册）。             man bash获取bash的用户手册。                                        ------------                                                        应用名称 APP NAME:bat                                               命令COMMAND:bat                                                     alias lcat=/bin/cat                                                 alias cat='bat -p'                                                  bat是cat的替代品，支持多语言语法高亮。                              用法示例：bat -l zsh /etc/os-release                                输入bat -L获取支持的语言                                            lcat命令为原版cat                                                   ------------                                                        应用名称 APP NAME:exa                                               命令COMMAND:exa                                                     alias lls=ls                                                        alias l="exa -lbah"                                                 若您的系统满足依赖条件，则ls将alias为exa.                           exa是一款优秀的ls替代品,拥有更好的文件展示体验,输出结果更快,使用rust编写。                                                              Exa is a modern version of ls.                                      输入l,将显示当前目录的文件列表。                                    输入lst,将展示类似于tree的树状列表。                                输入lls,使用原版ls                                                  You can type l to list current file list.                           -----------
    插件名称PLUGIN NAME:extract                                         命令COMMAND:x
    Description: This plugin defines a function called "extract" that extracts the archive file you pass it, and it supports a wide variety of archive filetypes.                                               例如某文件名为233.tar.xz，则您无需输tar -Jxf 233.tar.xz，只需输x 233.tar.xz。                                                           同理，若另一文件为233.7z，则您只需输入x 233.7z即可解压。            注意：您在解压前必须先安装相关依赖，例如：zip需要unzip，7z需要p7zip，zst需要zstd, 安装方法类似于eatmydata apt install -y zstd           You can type x 233.tar.zst to extract 233.tar.zst                   -----------                                                         插件名称PLUGIN NAME:sudo                                            Description: 按两下ESC键,可以在当前命令前加上sudo前缀.              Easily prefix your current or previous commands with sudo by pressing ESC twice
    ------------                                                        Other
    补全插件:输入已知命令或函数的部分字符后，按下TAB键⇄                 用法示例：输入zsht后，按下⇄补全为zshtheme,按下空格，再按下TAB键
    Description:You can press TAB KEY ⇄  to use auto completion plugin.                                                                     For example,type git,and press space key, and press ⇄               ------------                                                        插件名称PLUGIN NAME:zsh-autosuggestions                             历史记录插件用法:输入曾输过的命令，按方向键上↑或右→进行补全。       Description:It suggests commands as you type based on history and completions.
    Just press arrow key ↑ or →                                         ------------                                                        Plugins such as extract, git, fast-syntax-highlighting, fzf-tab, zshtheme and z have been configured for you. Enjoy the fun of zsh! Press enter to continue.                                            按回车键继续                                                      
```
![[Screenshot_20260521_220930_com_termux_TermuxActivity_edit_117705974222128.jpg]]
这些是主题名称
输入数字，然后回车
会弹出这个窗口
![[Screenshot_20260521_221833_com_termux_TermuxActivity.jpg]]
我用的是powerlevel10k
效果如下：

![[Screenshot_20260521_221414_com_termux_TermuxActivity.jpg]]
使用技巧上边有，自己看看，至此，一个好用的终端配置好了。
