因为如果直接相互引用，那么编译器在编译程序的时候，就会出现死循环。

For class A.h: 
```
#include “B.h”
class A
{
  B b;
};
```
For class B.h:  
```
class A; //声明
class B
{
A *a;
};
//但在B.cpp中需要 #include “A.h”
```