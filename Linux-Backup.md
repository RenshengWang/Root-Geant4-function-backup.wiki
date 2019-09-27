### NTFS格式的硬盘挂载
有一些版本的Linux并不能自动挂载NFTS格式的硬盘，这时，你必须手动挂载：.
1. `Ntfs-3g is asked;`
1. `mount -t ntfs-3g /dev/sdb  /mnt/ntfs`
1. `umount /mnt/ntfs`

### 网络磁盘映射
通过ssh可以登录到已知IP的另外一台电脑上（ssh username@IP），进行相关操作。但有时涉及到两台电脑之间大量文件的传输，比如临时处理结果或是新版本的代码等，虽然可以使用scp来完成，但是命令行打来打去还是挺麻烦的，所以创建一个网络映射就是很必要的了。
sshfs username@IP:/path_to_folder /path_to_holder
注意：该命令所创建的映射在每次重新登陆后都会丧失，所以，你可以在.bashrc中使用alias定义一个命令，便于使用。



