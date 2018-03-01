### 时间复杂度(下述代码运行于python3.6）
出于各种各样的原因我们会使用不同的容器(containers and collections），在讨论各类容器之前，我们需要理清**时间复杂度**这一概念。

我们使用`o(n)`（字母o）来描述复杂度，举个简单例子，对于一个拥有1000个元素的list，判断某个元素是否在这个list中，python会去遍历这个列表
的元素，与所要寻找的元素对比，也就是1000次，n = 1000。但是在dict（字典）中，这个操作只需1次，n = 1。体现在计算机中就是运行时间的差别，判断100个元素的情况下：

    n = 1000
    a = list(range(n))
    b = dict.fromkeys(range(n))
    for i in range(100):
        i in a # takes n=1000 steps
        i in b # takes 1 step
在糟糕的循环嵌套中，复杂度更是会以指数级增长
### list-一种有序容器
承接上述的复杂度，list的许多方法，诸如：`append`, `get`, `set`, `len`, 都只有o(1)，然而像`remove` `insert`这样的就是o(n)的复杂度了，这主要取决于函数的内部机制。`remove` `insert`内部会这样运行：

```
def remove(items, value):
    new_items = []
    found = False
    for item in items:
        # skip the first item which equal to value
        if not found and item == value:
            found = True
            continue
        new_items.append(item)
    if not found:
        raise ValueError('list.remove(x): x not in list')

    return new_items


def insert(items, index, value):
    new_items = []
    for i, item in enumerate(items):
        if i == index:
            new_items.append(value)
        new_items.append(item)
    return new_items
```
- - -
    In [25]: items = list(range(10))

    In [26]: items = remove(items, 6)

    In [27]: items
    Out[27]: [0, 1, 2, 3, 4, 5, 7, 8, 9]

    In [28]: items.insert(2, 'extra')

    In [29]: items
    Out[29]: [0, 1, 'extra', 2, 3, 4, 5, 7, 8, 9]
发现，在`remove` `insert`方法内部，实际上是重新创建了一个列表

### dict-无序但可以快速检索
创建一个dict时，python会用hash函数对dict的key进行转换，这里举了一个简单的hash方程来近似说明其工作机制
```
#取一个数字的最高位
def most_significant(value):
    while value >= 10:
        value //= 10
    return value

In [34]: most_significant(12345)
Out[34]: 1

In [35]: most_significant(23)
Out[35]: 2

In [36]: most_significant(0)
Out[36]: 0
```
然后定义以下函数
```
#向collection中添加键值元组
def add(collection, key, value):
    index = most_significant(key)
    collection[index].append((key, value))

#检验某个key是否在collection中
def contains(collection, key):
    index = most_significant(key)
    for k, v in collection[index]:
        if k == key:
            return True
    return False

#创建collection,一个1x10的二维list
collection = [[], [], [], [], [], [], [], [], [], []]
```
```
#collection中添加元素，等于我们创建dict
In [40]: add(collection, 123, 'a')

In [41]: add(collection, 456, 'b')

In [42]: add(collection, 789, 'c')

In [43]: add(collection, 101, 'c')

In [44]: collection
Out[44]:
[[],
 [(123, 'a'), (101, 'c')],
 [],
 [],
 [(456, 'b')],
 [],
 [],
 [(789, 'c')],
 [],
 []]#这就是dict内部地图

In [45]: contains(collection, 123)#寻找一个key，contains函数直接对应到collection的index即可
Out[45]: True

In [46]: contains(collection, 101)
Out[46]: True

In [47]: contains(collection, 1)
Out[47]: False
```
当然实际上的hash要比这复杂，还有哈希碰撞等问题，本人也不懂，对于dict就先了解这么多吧，当我们创建完成一个dict后，相当于有了一张key与value的地图，要检验某个key或value，只需一个时间复杂度即可找到。

