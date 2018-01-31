# 时间复杂度(下述代码运行于python3.6）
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
## list-一种有序容器
承接上述的复杂度，list的许多方法，诸如：`append`, `get`, `set`, `len`, 都只有o(1)，然而像`remove` `insert`这样的就是o(n)的复杂度了，这主要取决于函数的内部机制。`remove`会这样运行：

    In [12]: def remove(items, value):
    ...:     new_items = []
    ...:     found = False
    ...:     for item in items:
    ...:         # skip the first item which equal to value
    ...:         if not found and item == value:
    ...:             found = True
    ...:             continue
    ...:         new_items.append(item)
    ...:     if not found:
    ...:         raise ValueError('list.remove(x): x not in list')
    ...:
    ...:     return new_items
    ...:
    ...:

    In [13]: items = list(range(10))

    In [14]: items = remove(items, 6)

    In [15]: items
    Out[15]: [0, 1, 2, 3, 4, 5, 7, 8, 9]
