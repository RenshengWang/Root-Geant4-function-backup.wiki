```
string test = “abc123”;  
string a = test.substr (0,3);//a将等于“abc”  
string b = test.substr(1,3);//b将等于“bc”  
string c = test.substr (test.length-3);//c将等于“123”，从右方开始截取3个字符。  
int index = test.find_last_of(‘b’); //找到最后一个字符’b’,返回其在字符中的序列号。  
int index = test.find_first_of(‘a’); //找到第一个字符’a’,返回其在字符中的序列号。  
a.find(string x)  ;// 在string a中，找到字符串x的首位置。  
```