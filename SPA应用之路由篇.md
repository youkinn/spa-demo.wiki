# SPA应用之路由篇

### 首先思考几个问题
- 什么是路由
- 路由上一般都包含哪些信息
- 路由的实现方式
- 如何快捷地访问路由上的参数

### 路由常见的2种模式
- hash模式
- history模式

### hash模式
> hash即URL中"#"字符后面的部分，有如下几个特性：
- 改变#号后的参数，页面并不会重载
- hash值不会随请求发送到服务器端
- 通过location.hash可以获取到当前hash的值

##### 实现原理
- ie8及以上，支持hashchange事件。在hash发生变化时，该事件处理函数会被调用。hashchange事件触发时加载相应页面即可。
- 对于那些不支持hashchange事件的浏览器，可以降级使用定时器setInterval来检测hash的变化。

```
(function () {

    var current = ''; // 当前url

    // url变化监听器
    if( ('onhashchange' in window) && ((typeof document.documentMode === 'undefined') || document.documentMode == 8)) {
        window.onhashchange = hashChange;
        return;
    }

    // ie8以下不支持onhashchange，借助定时器实现
    setInterval(function () {

        // 检测hash值是否更改
        var ischanged = isHashChanged();
        if (ischanged) {
            current = $.getUrlParam('loginurl', location.hash);
            hashChange();
        }
    }, 150);

    // 检测hash值是否发生改变
    function isHashChanged () {
        return current !== getUrlParam('url', location.hash);
    }

    // 获取url上的参数
    function getUrlParam (name, str) {
        var reg = new RegExp('(^|&)' + name + '=([^&]*)(&|$)');
        var target = str || window.location.search;
        var r = target.substr(1).match(reg);
        if (r != null) return unescape(r[2]);
        return null;
    }

    // 监听触发操作
    function hashChange() {
        // todos 加载页面
    }
})();
```

### history模式
> 未完