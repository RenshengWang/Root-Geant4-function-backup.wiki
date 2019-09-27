在Linux下写代码，分析数据，在windows下写文档或是PPT，这时就有个问题就是如何将Linux中的文件传递到windows下。使用U盘固然可以，但是频繁的copy将使得这个活麻烦起来。实际上，在不安装任何软件的前提下，可以通过windows下的文件共享来简单实现这件事。  
* 在windows下，选择一个文件夹-属性->共享->高级共享->共享此文件夹->权限（根据需求选择权限，一般自己用，就选择完全控制就好，这样在linux下可以读、写了）  
* 在Linux下，主文件夹->connect to server-> smb://IP address->Connect。填写windows的用户名和密码就可以啦。  
