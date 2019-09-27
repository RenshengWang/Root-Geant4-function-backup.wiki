### NTFS格式的硬盘挂载
有一些版本的Linux并不能自动挂载NFTS格式的硬盘，这时，你必须手动挂载：.
`（1）Ntfs-3g is asked;`
`（2）mount -t ntfs-3g /dev/sdb  /mnt/ntfs`
`（3）umount /mnt/ntfs`

