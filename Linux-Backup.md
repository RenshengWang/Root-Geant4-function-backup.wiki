### NTFS格式的硬盘挂载
有一些版本的Linux并不能自动挂载NFTS格式的硬盘，这时，你必须手动挂载：.
1. `Ntfs-3g is asked;`
1. `mount -t ntfs-3g /dev/sdb  /mnt/ntfs`
1. `umount /mnt/ntfs`

### 网络磁盘映射
通过ssh可以登录到已知IP的另外一台电脑上（ssh username@IP），进行相关操作。但有时涉及到两台电脑之间大量文件的传输，比如临时处理结果或是新版本的代码等，虽然可以使用scp来完成，但是命令行打来打去还是挺麻烦的，所以创建一个网络映射就是很必要的了。
sshfs username@IP:/path_to_folder /path_to_holder
注意：该命令所创建的映射在每次重新登陆后都会丧失，所以，你可以在.bashrc中使用alias定义一个命令，便于使用。

### Linux共享windows的文件夹
在Linux下写代码，分析数据，在windows下写文档或是PPT，这时就有个问题就是如何将Linux中的文件传递到windows下。使用U盘固然可以，但是频繁的copy将使得这个活麻烦起来。实际上，在不安装任何软件的前提下，可以通过windows下的文件共享来简单实现这件事。
1. 在windows下，选择一个文件夹-属性->共享->高级共享->共享此文件夹->权限（根据需求选择权限，一般自己用，就选择完全控制就好，这样在linux下可以读、写了）
1. Linux下，主文件夹->connect to server-> smb://IP address->Connect。填写windows的用户名和密码就可以啦。

### shell脚本的一些注意事项
1. 在Linux的shell脚本里，$(shell command)可以直接调用shell里的命令;
1. Makefile里可以直接调用shell环境下的环境变量

### 合并eps或是pdf格式的文件
for pdf
1. `pdftk a.pdf b.pdf cat output out.pdf`
2. `a.pdf b.pdf, these two files can be merged into out.pdf`

for ps 
1. `gs –SDEVICE = pswrite –s OutputFile = out.ps in1.eps in2.eps…`

### 文件的压缩与解压缩
解压缩： `tar zxvf fileName.tar.tgz`
压缩：  ` tar zcvf filename.tar.tgz filename`

### 在ubuntu下查询、安装库
1，查询：sudo apt-cache search ***
2，安装：sudo apt-get install ***












