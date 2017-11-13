## 模块化开发

### 一个例子
#### 结构
![例子目录](attachment/img/2/example-directory.png)

```java
module helloworld {

}
```
一般情况下, 我们要求模块的名称和目录的名称一致

#### 编译
```java
javac -d out/helloworld \
src/helloworld/com/javamodularity/helloworld/HelloWorld.java \
src/helloworld/module-info.java
```

#### 打包

```java
# 需要先创建mods目录
jar -cfe mods/helloworld.jar com.javamodularity.helloworld.HelloWorld \
-C out/helloworld .
```

说明: mods目录需要先创建, jdk9中jar参数`-e`指明了entrypoint(即mainclass), `-C`为打包文件路径, `-c`为输出文件路径

#### 运行
```java
# 方式一
java --module-path out \
--module helloworld/com.javamodularity.helloworld.HelloWorld

# 方式二 (jar包方式)
java --module-path mods --module helloworld
```

说明: `--module-path`也可以使用`-p`,`--module`可可以使用`-m`,`-m`参数必须放在最后一个

### 模块路径
模块路径遵循的一般方式为:
```java
[模块根路径]/[模块路径]/[模块jar包]
```

如果不同目录下的模块名称相同, 那么只有第一个被加载的模块有效, 而其余的均为忽略

### 连接模块
我们可以使用`jlink`命令来制作一个运行时的可执行模块, 只包含依赖的模块.
```java
jlink --module-path mods/:$JAVA_HOME/jmods --add-modules helloworld --launcher hello=helloworld --output helloworld-image
```

上述命令会生成一个运行时的镜像(image), 结构如下:
![jlink输出目录结构](attachment/img/2/jlink-output.png)

### JDK模块
JDK内部的模块可通过:
```
java --list-modules
```
来查看

- `java`开头的: JavaSE的规范
- `javafx`开头的: JavaFX API
- `jdk`开头的: 跨平台不同实现的

### 模块依赖
模块之间不能直接的循环引用, 否则会抛出`cyclic dependence` 异常, 但间接的循环引用是可以的.

另外一点是: 依赖分为编译时依赖和运行时依赖. 如果两个依赖是不同类型的, 他们是可以直接循环依赖的. 比如`chapter3\easytext-threemodules`这个例子, 他们的依赖关系图为:
![循环依赖](attachment/img/2/circle-dependency.png)

`easytext.gui`编译时依赖`javafx.graphics`,而`javafx.graphics`运行时依赖`easytext.gui`