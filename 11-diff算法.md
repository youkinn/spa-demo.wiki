### key对于diff算法的影响

#### - 没有key的场合，往数组中添加一个元素
1. 在index=0的位置，插入新的元素：后续的元素index，依次后移一位。共：1 + 数组的长度 次dom操作。
```
// 以操作数组为例
let list = [1, 2, 3, 4, 5];

<ul>
    <li v-for="item in list">{{item}}</li>
</ul>
```

```
this.list.unshift(Math.random() * 100);
```

#### - 有key的场合，往数组中添加一个元素

```
<ul>
    <li v-for="(item, index) in list" :key="index">{{item.name}}</li>
</ul>
```

```
this.list.unshift(Math.random() * 100);
```

<br/>

发现，**dom操作次数跟上面第一种情况是一样的**！！！不是说会复用吗，难道是理解错了？

> key 的特殊属性主要用在 Vue 的虚拟 DOM 算法，在新旧 nodes 对比时辨识 VNodes。如果不使用 key，Vue 会使用一种最大限度减少动态元素并且尽可能的尝试修复/再利用相同类型元素的算法。使用 key，**它会基于 key 的变化重新排列元素顺序**，并且会移除 key 不存在的元素。

验证了一下，官网的理论是ok的，**关键在于key的设定错了**。**将key设置为index的场合，key的值每次都是从0到数组长度减1**。因此，会被当成一样的节点，然后进行比较。结果就是，这种情况的key**跟无key的情况是一模一样的**。
```
<ul>
    <li v-for="(item, index) in list" :key="index">{{item.name}}</li>
</ul>
```
                                  ↓
```
<ul>
    <li v-for="(item, index) in list" :key="item.id">{{item.name}}</li>
</ul>
```
ok，像上面那样设置了唯一的且不是index的key后，动作就正常了。

每次依次取从新旧child列表尾部的一个元素进行比较，由于我们是在头部添加的元素。因此，在列表所有元素比较完成后，都不会有dom操作(我们没对他们做过任何操作)。最终，新的child列表里边新添加的那个元素会被多出来。把它添加到页面即可，共：1次dom操作。
