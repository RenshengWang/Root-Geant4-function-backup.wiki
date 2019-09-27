  void main( int argc, char* argv[] )  
  编译出来的程序需要参数的输入。  
  int argc记录有多少个参数，若不加参数，argc=1，（命令本身也算一个参数）。然后，一个“-”代表一个字符数组的开始。argv是指针的指针。  
比如：` ./hello –r  9  6  –h  good  –g  yes  3`  
这行命令中，argc=4，并且：  
argv[1][1]=r; argv[1][2]=9; argv[1][3]=6;  
argv[2][1]=h; argv[2][2]=good;  
argv[3][1]=g; argv[3][2]=yes; argv[3][3]=3;  
