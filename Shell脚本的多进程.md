使用shell来控制一个程序，多种参数的运行是很愉快的事情，这样，你再也不用等一个程序运行结束后，再手动的运行另外一个程序。但是，大家都知道，现在的计算机都是多核，像这样一个一个的执行有些浪费计算机啊，那么如何让一个脚本能够同时开启多个进程，把所有的核都用上呢？  

**初始例子：**  
```
#!/bin/bash
for ((i=0;i<5;i++));do
{
sleep 3;
echo 1>>aa && echo "done!"
}
done
wait
cat aa|wc -l
rm aa 
```

上面这个例子将会每隔3s运行echo语句，然后待整个循环运行结束后，再执行下面的语句。使用：time bash a.sh来运行这个脚本，将得到如下显示：
```
done!
done!
done!
done! 
done!
5

real 0m15.030s
user 0m0.008s
sys 0m0.004s
```

**初始例子修改位多进程**：  
可以看到，如我们所希望看到的。那么如何执行多进程呢？看下面这个脚本  
```
#!/bin/bash
for ((i=0;i<5;i++));do
{
sleep 3;
echo 1>>aa && echo "done!" 
}&
done
wait
cat aa|wc -l
rm aa
```

使用time bash a_multiProcess.sh来执行，可以看到如下结果：  
```
done!
done!
done! 
done! 
done! 
5

real 0m3.014s  
user 0m0.000s  
sys 0m0.004s  
```
可以看到这个新脚本与上一个仅仅差在for循环后面的&符。wait的作用是他要等for循环开启的所有进程结束后，再往下执行，否则程序本身会不管新开启的进程，直接往下运行。  

**控制进程数（每隔5s钟运行100个进程）：**
```
#!/bin/bash 
for((i=1;i<=10000;i++)); do  
echo $i &
if [ $(($i%100)) -eq 0 ];then  
sleep 5;
fi;
done  
```
但是上面的例子仅仅是让多进程运行，如何控制进程数目呢？  
多进程程序（通过管道文件控制，可控制进程数目，且每个进程可独立占用一个CPU，但这里还没有考虑CPU平衡的问题）：  

```
#!/bin/bash
#这个脚本解释了如何通过管道文件来控制一个脚本的进程数目
function a_sub
{
sleep 3
}
tmp_fifofile="/tmp/$$.fifo"
#建立了一个管道文件，并赋予了ID为6
mkfifo $tmp_fifofile
exec 6<>$tmp_fifofile
rm $tmp_fifofile

thread=15
for((i=0;i<$thread;i++));do
echo
done>&6

for((i=0;i<50;i++));do
#从6号文件读取一行数据，&&是指左边的命令执行成功，则再执行下面的命令，如果未成功，则执行||后面的命令
read -u6
{
a_sub && {
echo "a_sub is finished!"
}||{
echo "sub error!"
}
echo >&6
}&
done

wait
#关闭6号文件
exec 6>&-
exit 0
```




  
