# linux命令

## centos内核源代码下载
源代码的官网： http://vault.centos.org/ 

进入官网后，依次是进入 6.5/，进入os/，进入Source/，进入SPackages/，找到 kernel-2.6.32-431.el6.src.rpm，下载就行了。
## 配置内核选择
https://blog.csdn.net/xuyuefei1988/article/details/8635539 

make menuconfig 

Y－-将该功能编译进内核 
N－-不将该功能编译进内核 
M－-将该功能编译成可以在需要时动态插入到内核中的模块 

## centos安装命令
yum install -y 

yum install -y openssl-devel

## lspci
查看系统的PCI设备信息 
lspci -v 

## 查找函数
grep __devm_regmap_init_i2c *  -rn

grep '|\*'     T100G-60-80-2128.log

// 转移字符

$ ---> \$  
( ---> \(  
) ---> \)  
* ---> \*  
+ ---> \+  
. ---> \.  
[ ---> \[  
] ---> \]  
? ---> \?  
\ ---> \\  
/ ---> \/  
^ ---> \^  
{ ---> \{  
} ---> \}  

## .rpm文件安装和解压

1.rpm文件安装 

rpm -ivh kernel-4.18.0-193.6.3.el8_2.src.rpm 

2.rpm文件解压 

rpm2cpio   xxxx.rpm  | cpio -idv 

3..xz文件解压 

先 xz -d xxx.tar.xz 将 xxx.tar.xz解压成 xxx.tar 然后，再用 tar xvf xxx.tar来解包。 

4.x文件压缩 

创建tar.xz文件：只要先 tar cvf xxx.tar xxx/ 这样创建xxx.tar文件先，然后使用 xz -z xxx.tar 来将 xxx.tar压缩成为 xxx.tar.xz 

tar命令 -v 有打印信息  不加-v无打印信息 

## linux 内核编译
https://www.linuxidc.com/Linux/2017-10/147905.htm 

将下载的rpm包解压成内核代码之后，将需要的config文件拷贝到内核代码中 
cp kernel-x86_64-debug.config      ./linux-4.18.0-193.6.3.el8_2/.config 

[root@localhost linux-4.18.0-193.6.3.el8_2]# ls 
arch     COPYING        drivers   init     kernel       Makefile          README    sound 
block    CREDITS        firmware  ipc      lib          Makefile.rhelver  samples   tools 
certs    crypto         fs        Kbuild   LICENSES     mm                scripts   usr 
configs  Documentation  include   Kconfig  MAINTAINERS  net               security  virt 

make menuconfig 命令配置选项 

make -j2 进行编译  几个内核j后面就跟几 

编译后： 
1.安装模块 
make modules_install 

2.安装内核相关文件 
make install 

重新启动设备选择要启动的centos版本 

## centos 启动samba服务器
[root@localhost bf-bsp]# systemctl restart smb.service

[root@localhost bf-bsp]# systemctl restart nmb.service

## vim 显示函数参数列表
https://blog.csdn.net/networkhunter/article/details/91952294 

不用用旧的ctags，用新的叫Exuberant Ctags 
sudo apt-get install exuberant-ctags 
如果安装出现失败，连接不上某某网址，有可能是域名不对，在ip配置的地方dns server配置为本地的网关，或者网上找到的有效的域名服务器。 

下载安装taglist_42.zip 
//下载地址： 
http://www.vim.org/scripts/download_script.php?src_id=7701 
如果虚拟机里用的是ubuntu，可以在windows里往虚拟机里边拖的。 

//安装 
如果/home/user目录下没有.vim目录就新建一个 
mkdir .vim 
cd ~/.vim 进入.vim 目录 
unzip ~/taglist_42.zip 把这个解压到.vim目录中, 把解压出来的plugin和doc 两个目录放到 ~/.vim 目录中。 
cd ~/.vim/doc 进入刚刚解压的doc目录中。 
vim //开启vim 
:helptags . //记得加后边的点，这是为了生成ctags帮助文件的索引，然后才能正常使用帮助。（原来vi帮助中的ctrl+]进入链接、ctrl+T返回也是这么来的） 

重新打开你所要查看函数列表的c文件，键入：Tlist，就可以看到函数列表了。 

简单使用方法 
:Tlist //在用vim打开的c文件中启用函数列表 
Ctrl+w //切换光标是在函数列表框，还是在源文件框里 

## ubuntu启动进入initramfs

https://www.jianshu.com/p/d9414a5c448a 

使用fsck -y /dev/sdb4 命令 修复。修复完毕重启reboot即可

## 查看当前目录下文件占用空间的大小
du: 显示每个文件和目录的磁盘使用空间，就是文件的大小
du -h --max-depth=1

df:显示磁盘分区上可以使用的磁盘空间
df - h

## windows文件夹映射到centos虚拟机中

https://blog.csdn.net/weixin_45383198/article/details/104014582

yum -y install open-vm-tools-desktop open-vm-tools
mkdir /app ;vmhgfs-fuse .host:/ /app

这样就把Windows下aaaa111下的东西映射到Linux /app下了

## ubuntu 共享文件夹

apt-get install open-vm-tools
vmhgfs-fuse .host:/  /mnt/hgfs

共享文件夹  /mnt/hgfs

# git 命令
https://blog.csdn.net/weelyy/article/details/82823798

## git 设置颜色
git config --global color.diff auto
git config --global color.status auto
git config --global color.branch auto
git config --global color.ui true

## git 配置用户名和邮箱
git config --global user.name "jizhendong"
git config --global user.email  "jizhendong@eversec.cn"

## git提交远程分支
git push origin mybranch     //把当前提交到git本地仓库的代码推送到远程主机origin的mybranch分支上。
git push origin <local_branch_name>:<remote_branch_name>

git push origin keil:keil

git fetch --all     
git reset --hard origin/master     
git pull

## git clone 出错
root@jzd:~# git clone https://192.168.130.238/fusion/ipmc.git
正克隆到 'ipmc'...
fatal: 无法访问 'https://192.168.130.238/fusion/ipmc.git/'：server certificate verification failed. CAfile: none CRLfile: none

git config --global http.sslVerify false

解决

## git 强制更新远程库
git fetch --all     
git reset --hard origin/master     
git pull

## git 追加提交
git commit --amend

# SVN在linux下的操作

## SVN安装
1、Svn介绍
SVN全名Subversion，即版本控制系统。SVN与CVS一样，是一个跨平台的软件，支持大多数常见的操作系统。作为一个开源的版本控制系统,Subversion管理着随时间改变的数据。这些数据放置在一个中央资料档案库(repository)中。这个档案库很像一个普通的文件服务器,不过它会记住每一次文件的变动。这样你就可以把档案恢复到旧的版本,或是浏览文件的变动历史。Subversion是一个通用的系统,可用来管理任何类型的文件,其中包括了程序源码。


Linux下安装SVN服务端

http://blog.csdn.net/qq_27968607/article/details/54971408

yum install -y subversion

2、配置
2.1、创建仓库
我们这里在 /home 下建立一个名为 svn 的仓库（repository），以后所有代码都放在这个下面，创建成功后在svn下面多了几个文件夹。

cd /home
mkdir svn
svnadmin create /home/svn
ls svn

conf  db  format  hooks  locks  README.txt


我们这里特别关注一下 conf 文件夹，这个是存放配置文件的

cd svn/conf
ls

authz  passwd  svnserve.conf

其中：

authz 是权限控制文件
passwd 是帐号密码文件
svnserve.conf 是SVN服务配置文件
接下来我们依次修改这3个文件。
2.2、配置passwd
vi passwd

[users]
phper=phper
jser=jser


上面的例子中我们创建了2个用户，一个phper，一个jser

2.3、配置authz
vi authz

[/]             //仓库下所有文件
phper=rw        //可读可写
js=r            //只读
*=              //其他用户无任何权限

2.4、拓展：使用用户分组
这个我一般不用，但是记录下来
还是这个文件：

vi authz

[groups]
php = phper
js= jser,jser2
[/]
@php= rw
@js= r
* =

上面配置中创建了2个分组，分组1的用户可读可写，分组2的用户只读。

格式说明：

版本库目录格式：
[<版本库>:/项目/目录]
@<用户组名> = <权限>
<用户名> = <权限>

3、配置svnserve.conf
vi svnserve.conf 

打开下面的5个注释
anon-access = read #匿名用户可读
auth-access = write #授权用户可写
password-db = passwd #使用哪个文件作为账号文件
authz-db = authz #使用哪个文件作为权限文件
realm = /home/svn # 认证空间名，版本库所在目录

注意：

最后一行的realm记得改成你的svn目录
打开注释时切记前面不要留有空格，否则可能有问题（网上说的，我没有亲测）
4、启动与停止
svnserve -d -r /home/svn
killall svnserve

上述启动命令中， -d 表示守护进程， -r 表示在后台执行。停止还可以采用杀死进程的方式：

ps -ef|grep svnserve
root      4908     1  0 21:32 ?        00:00:00 svnserve -d -r /home/svn
root      4949  4822  0 22:05 pts/0    00:00:00 grep svnserve
kill -9 4908


5、客户端连接
这里使用TortoiseSVN，输入地址 svn://你的IP 即可，不出意外输入用户名和密码就能连接成功了。

默认端口3690，如果你修改了端口，那么要记得加上端口号。

## SVN客户端的使用

https://blog.csdn.net/qq_27968607/article/details/55253997

1.将文件checkout到本地目录
svn checkout svn_path local_path
//例如：
svn checkout svn://192.168.1.131/45dian/brand
//推荐添加本地目录：
svn checkout svn://192.168.1.131/45dian/brand ./brand/
//简写 
svn co
2.往版本库添加新的文件
svn add file
//例如(添加test.php)： 
svn add test.php 
//添加当前目录下所有的php文件
svn add *.php
//添加user目录(同时将目录下所有内容（递归）添加)
svn add user
3.将改动的文件提交到版本库
svn commit -m '注释内容' [-N] [--no-unlock] PATH
//简写 
svn ci
//提交文件夹及目录          
svn ci -m '添加新文件' test.php
svn ci -m '添加新目录(递归)' user

4. 加锁/解锁
svn lock -m '加锁注释内容' [--force] PATH
//例如：
svn lock -m "锁定文件" test.php
//解锁内容
svn unlock PATH 
5、更新版本
svn update -r m PATH
//更新到最新版本：
svn update
//将文件还原到历史版本200
svn -r 200 test.php
//把test.php 更新到最新版本
svn update test.php
//简写
svn up

6、查看文件或者目录状态
svn status PATH
//显示文件及子目录的状态，正常不显示
// ? 不在svn的控制中
// M 内容被修改
// C 发生冲突
// A 预订加入到版本库
// K 被锁定
svn status -v PATH
//例如：
svn status
svn status -v
//简写
svn st

7、删除文件
svn delete PATH -m '注释内容'
//例如：
svn delete svn://192.168.1.133/45dian/brand/test.php -m '删除svn中文件'
//或者（推荐使用）
svn delete test.php
svn ci -m '提交删除的文件'
//简写
svn (del,remove,rm)

10、比较文件及目录差异
svn diff PATH
//将修改的文件与仓库中最新版本比较
svn diff test.php

//版本之间对比
svn diff -r m:n PATH
//版本m与版本n比较差异
svn diff -r 200:201 test.php

# vim 

## vim 注释
3,5 s/^/#/g 注释第3-5行
3,5 s/^#//g 解除3-5行的注释

## vimrc
set   nocompatible              " 去除VI一致性,必须要添加
set   number
set   cursorline
"set   cursorcolumn
set   incsearch
set   expandtab
set   hlsearch
set   nowrap
set   nocp
set   autoindent
set   hls
set   helplang=cn
set   fileencodings=utf-8,gb2312,gbk,gb18030,ucs-bom,cp936
set   fileformat=unix
set   noic
set   nobackup
set   cindent
set   scrolloff=5
set   tabstop=4
syntax on
set ts=4
set sw=4
"set   completeopt=menuone,longest
set   completeopt=menuone
set   ut=10000
set t_Co=256

"colorscheme github

au BufReadPost * if line("'\"") > 1 && line("'\"") <= line("$") | exe "normal! g`\"" | endif

filetype off                  " 必须要添加
                              " 设置包括vundle和初始化相关的runtime path
set rtp+=~/.vim/bundle/Vundle.vim
call vundle#begin()

"Plugin 'Valloric/YouCompleteMe'
"Plugin 'L9'
"Plugin 'git://git.wincent.com/command-t.git'
"Plugin 'rstacruz/sparkup', {'rtp': 'vim/'}
"Plugin 'VundleVim/Vundle.vim'
 Plugin 'Lokaltog/vim-powerline'
"Plugin 'scrooloose/nerdtree'
"Plugin 'Yggdroot/indentLine'
 Plugin 'jiangmiao/auto-pairs'


"Plugin 'tell-k/vim-autopep8'
"Plugin 'scrooloose/nerdcommenter'


call vundle#end()

filetype plugin indent on
" 忽视插件改变缩进,可以使用以下替代:
"filetype plugin on
set laststatus=2

nmap = gt
nmap - gT
let mapleader = "["
map <silent> <leader>ss :source ~/.vimrc<cr>
map <silent> <leader>ee :e ~/.vimrc<cr>
map <silent> <leader>le :set  cursorcolumn<cr>
map <silent> <leader>ql :set  nocursorcolumn<cr>
map <silent> <leader>nc :set  ignorecase<cr>
map <silent> <leader>ca :set  ignorecase<cr>
map <silent> <leader>pt :set  paste<cr>
map <silent> <leader>np :set  nopaste<cr>
map <silent> <leader>sp :sp<cr>
map <silent> <leader>vs :vs<cr>

"set foldmethod=indent
"set foldlevel=99
"
nmap <Space> %
nmap 9      $
nmap t <C-b>
nmap f <C-f>
nmap zz za
nmap zm zM

nmap yl y$
nmap zf zf%
nmap dl d$
nmap <Tab> 0i<Tab><Esc>


"=====================
"TagList plugin
"=====================
let Tlist_Ctags_Cmd = '/usr/bin/ctags'              "设定linux系统中ctags程序的位置
let Tlist_Show_One_File = 1                         "不同时显示多个文件的tag,只显示当前文件的
let Tlist_Exit_OnlyWindow = 1                       "如果taglist窗口是最后一个窗口,则退出vim
let Tlist_Use_Right_Window = 0                      "在右侧窗口中显示taglist窗口
let Tlist_GainFocus_On_ToggleOpen = 1
let Tlist_Enable_Fold_Column = 0
let Tlist_WinWidth = 50
let Tlist_Close_On_Select = 1

nmap <silent> ;a :TlistToggle<CR>

"hight specific words
nmap <silent> ,hh :call matchadd("DiffText", expand("<cword>"))<CR>
nmap <silent> ,hc :call clearmatches()<CR>

"======== markd setting ========
nmap <silent> <leader>hh <Plug>MarkSet
vmap <silent> <leader>hh <Plug>MarkSet
nmap <silent> <leader>hc <Plug>MarkClear
vmap <silent> <leader>hc <Plug>MarkClear

"======== cscope setting ========
"cs a ./cscope.out
nmap <silent> <leader>s :cs find s <C-R>=expand("<cword>")<CR><CR>
nmap <silent> <leader>g :cs find g <C-R>=expand("<cword>")<CR><CR>
nmap <silent> <leader>c :cs find c <C-R>=expand("<cword>")<CR><CR>
nmap <silent> <leader>t :cs find t <C-R>=expand("<cword>")<CR><CR>
nmap <silent> <leader>d :cs find d <C-R>=expand("<cword>")<CR><CR>

nmap ,te :tabe<Space>

"""""""""""""""""""""""""""""
"lookupfile plugin
"""""""""""""""""""""""""""""
nmap <silent> <leader>lu :LookupFile<cr>
nmap <silent> ;f :tabe<cr>:LUTags<cr>
let g:LookupFile_MinPatLength = 2
let g:LookupFile_PreserveLastPattern = 0
let g:LookupFile_PreservePatternHistory = 1
let g:LookupFile_AlwaysAcceptFirst = 1
let g:LookupFile_AllowNewFiles = 0
"let g:LookupFile_TagsExpandCamelCase = 0
"let g:LookupFile_TagExpr = '"./filenametags"'
"let g:LookupFile_TagExpr = '"./mytags"'

function! RunShell(Msg, Shell)
    echo a:Msg . '...'
    call system(a:Shell)
    echon 'done'
endfunction

"nmap <F9> :call RunShell("Generate tags", "ctags -R --c++-kinds=+p --fields=+iaS --extra=+q .")<cr>
nmap <F9> :call RunShell("Generate tags", "ctags -R")<cr>
nmap <F8> :call RunShell("Generate cscope", "cscope -Rb")<cr>:cs add cscope.out<cr>

"""""""""""""""""""""""""""""
"tabline setting
"""""""""""""""""""""""""""""
:set tabline=%!MyTabLine()

function MyTabLine()
  let s = ''
  for i in range(tabpagenr('$'))
    " select the highlighting
    if i + 1 == tabpagenr()
      let s .= '%#TabLineSel#'
    else
      let s .= '%#TabLine#'
    endif

    " set the tab page number (for mouse clicks)
    let s .= '%' . (i + 1) . 'T'

    " the label is made by MyTabLabel()
    let s .= ' %{MyTabLabel(' . (i + 1) . ')} '
  endfor

  " after the last tab fill with TabLineFill and reset tab page nr
  let s .= '%#TabLineFill#%T'

  " right-align the label to close the current tab page
"  if tabpagenr('$') > 1
"    let s .= '%=%#TabLine#%999Xclose'
"  endif

  return s
endfunction

function MyTabLabel(n)
  let modifyflag = ""
  let final = ""
  let buflist = tabpagebuflist(a:n)

  for bufnr in buflist
    if getbufvar(bufnr, "&modified")
      let modifyflag = '+'
      break
    endif
  endfor

  let winnr = tabpagewinnr(a:n)
  let buf_name = bufname(buflist[winnr - 1])
  if buf_name == ""
     let final = "[new]"
  else
     if buf_name[strlen(buf_name)-1] == '/'
        let buf_name = strpart(buf_name,0,strlen(buf_name)-1)
     endif
     let final = strpart(buf_name, match(buf_name,"[^/]*$"))
  endif
  return modifyflag . final
endfunction


"" 另一种选择, 指定一个vundle安装插件的路径
""call vundle#begin('~/some/path/here')
"
"" 让vundle管理插件版本,必须
"Plugin 'VundleVim/Vundle.vim'
"
"" 以下范例用来支持不同格式的插件安装.
"" 请将安装插件的命令放在vundle#begin和vundle#end之间.
"" Github上的插件
"" 格式为 Plugin '用户名/插件仓库名'
""
"Plugin 'tpope/vim-fugitive'
"" 来自 http://vim-scripts.org/vim/scripts.html 的插件
"" Plugin '插件名称' 实际上是 Plugin 'vim-scripts/插件仓库名' 只是此处的用户名可以省略
"Plugin 'L9'
"" 由Git支持但不再github上的插件仓库 Plugin 'git clone 后面的地址'
"Plugin 'git://git.wincent.com/command-t.git'
"" 本地的Git仓库(例如自己的插件) Plugin 'file:///+本地插件仓库绝对路径'
"Plugin 'file:///home/gmarik/path/to/plugin'
"" 插件在仓库的子目录中.

# i2c调试

## i2ctool工具的使用

i2c-tools使用及调试： https://blog.csdn.net/kai_zone/article/details/80491706 

1.查看有几组i2c总线在系统上 i2detect -l 

2.查看i2c总线上的器件 i2cdetect -r -y 1 (检测总线1上的器件 i2c - 1) 

3.查看器件所有寄存器的值  i2cdump  -f -y 1 0x20 (查看总线1上地址为0x20的器件) 

4.设置器件寄存器的值 i2cset -f -y 1 0x20 0x77 0x3f （设置i2c-1上0x20器件的0x77寄存器值为0x3f） 

5.获取寄存器的值 i2cget -f -y 1 0x20 0x77 （读取i2c-1上0x20器件的0x77寄存器值） 
 
# 映射samba服务器

```

yum install samba*


[root@localhost bf-bsp]# vi /etc/samba/smb.conf
[root@localhost bf-bsp]# smbpasswd -a jzd
New SMB password:
Retype new SMB password:
Failed to add entry for user jzd.

[root@localhost bf-bsp]# smbpasswd -a root
New SMB password:
Retype new SMB password:
Added user root.


[root@localhost bf-bsp]# systemctl restart smb.service
[root@localhost bf-bsp]# systemctl status smb.service



[root@localhost bf-bsp]# systemctl restart nmb.service
[root@localhost bf-bsp]# systemctl status nmb.service

[root@localhost bf-bsp]# vi /etc/samba/smb.conf
#============================ Share Definitions ==============================
  9 [bsp]
 10 path = /root/jzd-bsp
 11 browsable =yes
 12 writable = yes
 13 write list = @printadmin root
 14 guest ok = yes
 15 public = yes
 16 read only = no

 
 mbpa	
 
  [xukd]
     39     comment = share folder
     40     browseable = yes
     41     path = /home/xukd/
     42     create mask = 0700
     43     directory mask = 0700
     44     valid users = xukd
     45     force user = xukd
     46     force group = xukd
     47     public = yes
     48     available = yes
     49     writable = yes

 42 [root]
 43 #comment = Public stuff
 44 path = /root
 45 security = share
 46 #available = yes
 47 browseable =yes
 48 writable = yes
 49 guest ok = yes
 50 #public = yes
 51 #printable = no
 52 write list = @sambausers @printadmin root
 53 guest ok = yes
 54 create mask = 0777
 55 directory mask = 0777
 56 valid users = root
 57 force user = root
 58 force group = root


[root@localhost bf-bsp]# smbpasswd -a root

mount.cifs  //192.168.130.203/bsp /root/jzd-bsp

vi .bashrc

[root@localhost ~]# umount  jzd-bsp/

[root@localhost ~]# bsp_mount

alias bsp_mount="mount.cifs -o username=root,password=123 //192.168.130.203/bsp /root/jzd-bsp"

df -h   //查看是否挂载上  

alias bsp_mount="mount.cifs -o username=root,password=123 //192.168.130.203/bsp /root/jzd-bsp"


-bash: mount.cifs: command not found           //没有cifs这个命令  
[root@localhost dong]#
[root@localhost dong]# yum install cifs* -y



Window访问Linux共享"您可能没有权限使用网络资源"问题解决

http://blog.chinaunix.net/uid-21740281-id-421941.html


那就是SELinux在作怪了
要是想让共享目录能访问，可以使用命令
#setenforce 0
暂时停掉SELinux


使用
#setenforce 1
启用SELinux

```

#ip配置

```
/etc/sysconfig/network-scripts

1 TYPE=Ethernet
  2 PROXY_METHOD=none
  3 BROWSER_ONLY=no
  4 #BOOTPROTO=dhcp
  5 DEFROUTE=yes
  6 IPV4_FAILURE_FATAL=no
  7 IPV6INIT=yes
  8 IPV6_AUTOCONF=yes
  9 IPV6_DEFROUTE=yes
 10 IPV6_FAILURE_FATAL=no
 11 IPV6_ADDR_GEN_MODE=stable-privacy
 12 NAME=enp3s0
 13 UUID=cfab96e5-fa8f-477f-8111-c5463b359c2b
 14 DEVICE=enp3s0
 15 ONBOOT=yes
 16 IPADDR=192.168.130.203
 17 NETMASK=255.255.255.0
 18 GATEWAY=192.168.130.1
 19 DNS1=8.8.8.8


 TYPE=Ethernet
 PROXY_METHOD=none
 BROWSER_ONLY=no
 #BOOTPROTO=dhcp
 DEFROUTE=yes
 IPV4_FAILURE_FATAL=no
 IPV6INIT=yes
 IPV6_AUTOCONF=yes
 IPV6_DEFROUTE=yes
 IPV6_FAILURE_FATAL=no
 IPV6_ADDR_GEN_MODE=stable-privacy
 NAME=enp4s0
 UUID=e7a899e5-5c56-47b1-b540-b5775471e459
 DEVICE=enp4s0
 ONBOOT=yes
 IPADDR=192.168.32.33
 NETMASK=255.255.255.0
 GATEWAY=192.168.32.1


TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=dhcp
DEFROUTE=yes
IPV4_FAILURE_FATAL=no
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=ens33
UUID=1f425311-9260-497c-85c4-530e2bf8fae7
DEVICE=ens33
ONBOOT=yes
ZONE=public
```
# bootloader

这个问题的话，建议您上下http://www.deyisupport.com/quest ... x/f/96/t/70308.aspx
这个帖子中也有您碰到的问题。
如果碰到TI的片子的问题，还是去http://www.deyisupport.com。
另外，您的片子可能用到的人比较少，所以http://www.deyisupport.com/这个网站中的回答您也可参考下。



#PIPE脚本

```

脚本可以了，用 sh gen.sh PORTID > run.sh 
minicom  ctrl a g c run.sh CR

//gen.sh  start /////////////////////////////////////////////////////
c=0
port=$1
off=`expr $port \* 1024`
basereg=`printf "0x1200%04x" $off`
let basereg=${basereg}

show=`expr $basereg + $c`

for i in `seq 0 59`
do
    reg=`expr $basereg + $c`
    #printf "register read device 0 offset 0x%x\n" $reg
    str=`printf "reg r 0x%x\n" $reg`
    echo "send \"${str}\r\""
    cat << EOF
expect { 
    ">" 
}

EOF
    c=`expr $c + 4`
done

    str=`printf "reg r 0x%x\n" $show`
    echo "send \"${str}\r\""
    cat << EOF
expect { 
    ">" 
}
EOF

//gen.sh  end /////////////////////////////////////////////////////
```

#tcpreplay

```
tcpreplay -i enp7s0f0 -l0 -t *.pcap






enp5s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.0.2.113  netmask 255.255.255.0  broadcast 10.0.2.255
        ether 0c:73:eb:16:23:0d  txqueuelen 1000  (Ethernet)
        RX packets 61542  bytes 5360268 (5.1 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 6  bytes 508 (508.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device memory 0xdc900000-dc91ffff

enp7s0f0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 00:a0:c9:00:00:00  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

enp7s0f1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 34:12:78:56:01:00  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 1290650  bytes 118418106 (112.9 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1290650  bytes 118418106 (112.9 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[root@localhost ~]# tcpreplay -i enp7s0f0 -t *.pcap
Actual: 10088 packets (9866515 bytes) sent in 1.27 seconds
Rated: 7713578.1 Bps, 61.70 Mbps, 7886.73 pps
Statistics for network device: enp7s0f0
        Successful packets:        10088
        Failed packets:            0
        Truncated packets:         0
        Retried packets (ENOBUFS): 0
        Retried packets (EAGAIN):  0
[root@localhost ~]#
[root@localhost ~]# tcpreplay -i enp7s0f0 -t *.pcap -l0

tcpreplay -i enp7s0f0  -M 10 -l 0 10000.pcap

pcap包的可以有tcpdump 或者wireshark 抓包生成的包 

```

#iperf 

```
下载：
yum install -y iperf3

查看：
iperf3 -version


拷贝：
[root@localhost ~]# find / -name iperf3
/usr/bin/iperf3
[root@localhost ~]#
[root@localhost ~]# scp /usr/bin/iperf3 root@10.0.2.103:/usr/bin/


[root@localhost ~]# find / -name libiperf.so.0
/usr/lib64/libiperf.so.0
[root@localhost ~]# scp /usr/lib64/libiperf.so.0 root@10.0.2.103:/usr/lib64/


开启服务端：
iperf3 -s


客户端连接：
iperf3 -c 10.0.1.102

查看帮助：
iperf3 -help
```

