这里不确认下面的方法是唯一，或是真正的解决方法，但是它确实将库链接上了，先临时记在下面：  
1，首先确认系统的版本：`dpkg --print-architecture`  
2，确认打开多构架支持功能：`dpkg --print-foreign-architectures`   
3，如果步骤2报错，说明你没有打开多构架支持功能，按照如下方法打开：  
* `sudo dpkg --add-architecture i386`  
* `sudo apt -get update`  
* `sudo apt-get dist-upgrade`  

4，再保证G++，Gcc对32位库的识别：  
* `apt-get install gcc-multilib g++-multilib `  
注1：Ubuntu安装后，也会出现编译错误，具体不知道什么原因，但也整理在下面了：  
* `#For the libraries of Ubuntu are not in the standard place  `
* `export LIBRARY_PATH=/usr/lib/$(gcc -print-multiarch)  `
* `export C_INCLUDE_PATH=/usr/include/$(gcc -print-multiarch)  `
* `export CPLUS_INCLUDE_PATH=/usr/include/$(gcc -print-multiarch)`  
  把上面的这四行copy到.bashrc文件中（第一行是注释）。  
