#### 文档说明大致如下：
##### class collections.defaultdict([default_factory[, ...]])
- 返回一个新的类字典对象，defaultdict是dict的一个子类，它覆盖了一个方法，增加了一个可写的实例变量,其余功能与dict相同。第一个参数为default_factory提供了一个初始值,默认为None，如果default_factory不为None（一般为函数名），它会不带参数的被调用，为给定的键提供一个默认值。
看一个例子：
```
def tree():
    return defaultdict(tree)
```
返回了一个可无限嵌套字典的结构，也就是`值`（value)也是字典。defaultdict的参数为函数变量名，而不是带括号的函数调用（即函数返回值）。

参数为tree(）时报错如下：
```
RecursionError                            Traceback (most recent call last)
<ipython-input-67-bbbf0652b2c9> in <module>()
----> 1 tree()

<ipython-input-66-c9ac37ffeed0> in tree()
      1 def tree():
----> 2     return collections.defaultdict(tree())

... last 1 frames repeated, from the frame below ...

<ipython-input-66-c9ac37ffeed0> in tree()
      1 def tree():
----> 2     return collections.defaultdict(tree())

RecursionError: maximum recursion depth exceeded
```