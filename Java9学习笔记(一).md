## 模块化

### 什么是模块化
模块化必须遵守三个原则:
1. 封装性
2. 设计良好的接口
3. 明确的依赖

## 模块和模块化的JDK
### 模块描述器
模块描述器`module-inf.java`定义了模块的依赖和输出的结构.
```java
module java.prefs {
	requires java.xml;
	exports java.util.prefs;
}
```

模块描述器总是以`module`关键词开头. `java.base`是不需要明确`requires`的

模块名称要求全局唯一

模块化的访问性遵循两个原则:
1. Java本身的Access Modifier(public, protected, default, private)
2. 模块化中被`exports`

因此, 只有`public`且被`exports`的类才可以在别的模块中引入.另一个需要注意的地方在于反射中的`setAccessible()`方法, 其对于别的模块中`exports`出来的对象不再有效(即比如不能再将private修改为public)

### 隐式引入(requries transitive)
有时候, 当我们引入一个module时, 希望将其依赖的模块也自动引入, 而不是手动再通过`requires`关键词来引入, 则可以通过`requires transitive`来实现. 比如`java.sql`模块描述符:
```java
module java.sql {
    requires transitive java.logging;
    requires transitive java.xml;
    exports java.sql;
    exports javax.sql;
    exports javax.transaction.xa;
    uses java.sql.Driver;
}
```

这样, 当我们的模块app这么引用时:
```java
module app {
	requires java.sql;
}
```

其会将`java.logging`,`java.xml`模块自动引入

如果有兴趣, 可以查看下`java.se`和`java.se.ee`模块, 这两个模块都只有模块描述符, 没有源码

### 靶向输出
有时候, 我们希望`exports`的包只能给特定的模块使用, 这时候, 我们可以通过`exports package to module`的方式来指定. 比如:
```java
module java.xml {
	...
	exports com.sun.xml.internal.stream.writers to java.xml.ws
	...
}
```

如果要给多个模块, 可以通过逗号(,)分隔

### 模块解析和模块路径
