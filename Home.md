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


