#### 摘自《masteringpython》
闭包作用于局部区域，能够在不覆盖上级区域或全局的情况下定义变量(例如函数内的变量定义）。
但是问题在于，python为了性能会尽可能的晚的绑定变量。通常情况下很有用，但也会出现一些意料之外的副作用。
比如下面的代码：
```
eggs = [lambda a: i * a for i in range(3)]
for egg in eggs:
    print(egg(5))
```
也许你认为结果是0，5，10.  
实际上是10，10，10.  
what happened?

简单来说，**lambda是匿名函数，lambda还没动，for i就结束了**

当执行for循环时，eggs中的列表解析运行for i in range(3)时引用了变量i，运行结束后(i=2）lambda函数才引用i。在运行嵌套函数的时候才会查找i的值，匿名函数并不是立即引用i,所以称为延迟绑定。

详细可搜索闭包相关
