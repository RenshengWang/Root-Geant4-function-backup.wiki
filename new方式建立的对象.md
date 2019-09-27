**new**方式建立的对象存放在内存的动态内存区，若想删除，需要使用delete()函数；在root中，需要使用**Delete()**。  
注意，使用**delete()**,并没有将相应的指针清零，故为避免以后的问题，一般在**delete()**之后，都将相应的指针清零；  
注意：对于指针数组或数组的初始化，可以使用如下方法：  
`TClonesArray** fArray = new TClonesArray*[100];` //初始化一个指针数组的方法。  
`double* fArray = new double[100];`//初始化一个100维的double数组。  
