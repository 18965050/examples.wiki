
## 迁移

### 不使用module系统的迁移
在JDK9中,classpath参数依然有效, 不管是否使用模块体系.

但有一点需要注意, 即前面说到的deep reflection问题. 根据前面的说明, 如果模块中的package没有open给其他模块, 则不能使用deep reflection. 但为了兼容现有的JDK,防止升级到JDK9之后其他第三方包(比如javassist等)不能使用deep reflection,java命令可以有如下配置参数:
- `--illegal-access=permit`: 默认配置, 允许deep reflection.仅在第一次违反时打印一条提示
- `--illegal-access=warn`: 类似`--illegal-access=permit`配置项, 但对每次违反都打印提示
- `-illegal-access=debug`: 允许, 但打印详细的堆栈信息
- `--illegal-access=deny`: 不允许.在将来的JDK中会是默认配置

需要注意的是, `--illegal-access=permit`仅仅对在JDK9之前的封装包有效, JDK9新增的封装包则无效

如果不希望违反强封装, 我们还可这样:
```java
java --add-opens java.base/java.lang=ALL-UNNAMED
```

上面的例子中将java.base模块java.lang包开放给所有在classpath中的jar包. 这样就可以正常使用deep reflection了.

### 使用encapsulated api编译
不同于上述运行(java命令)encapsulated api,由于提供了`--illegal-access=permit`参数, 不会抛出异常. 如果编译时(javac)使用未export的encapsulated api,会抛出异常.JDK9这么做是因为后续会逐步取消的强封闭包访问的违反, 但又需要兼容现有的代码. 

我们只有在编译时(javac)通过如下的参数来解决这个问题:
```java
#将sun.security.x509包暴露给所有classpath中的jar包
--add-exports java.base/sun.security.x509=ALL-UNNAMED
```

当然,我们最好不要这样做, 因为`sun.security.x509`包是不对外暴露的, 应该使用其他的替换包

### 删掉的类
在JDK9中,有些类已经被删除了. 比如`sun.misc.BASE64Encoder`.因此即使在老版本中编译但在JDK9中运行, 也会抛出`ClassNotFoundException`. 注意这点和上面的违反deep reflection不同. 我们可以使用命令`jdeps`来进行分析(jdeps命令只对class文件进行分析)
```java
jdeps -jdkinternals removed/RemovedTypes.class
```

### JavaEE API
在之前的JDK版本中, 有些JavaEE API仍然放在JDK中, 比如如下包:
```java
java.activation
java.corba
java.transaction
java.xml.bind
java.xml.ws
java.xml.ws.annotation
```

在JDK9中, 这些包放在`java.se.ee`模块中,但JDK9中编译默认使用的模块为`java.se`,因此对于这些包会编译不通过.我们可以通过`--add-module`参数来解决这个问题. 

另外, JDK9中对于注解`@Deprecated`添加了一个属性:`forRemoval`, 其默认值为false. 如果为true,表示将在下一个JDK版本中删除. 

### jdk.unsupported模块
jdk.unsupported模块包含了应该是JDK内部使用的包, 比如`sun.misc`包(你们的Unsafe类被第三方使用).但由于这些包中的类被第三方使用, 又不能删除或不暴露出去. 因此将这些包放在了`jdk.unsupported`模块中. 如果要使用这些包, 需要明确将此模块通过`requires`关键词或`--add-module`参数添加进来. 将来这个模块中包可能会变更.

### 其他变化
1. rt.jar这个巨大的文件不存在了.取而代之的是一个个模块
2. 不同于之前的版本名称以`1.X`表示, JDK9版本号直接从`9.0.0`开始
3. Endorsed Standard Override Mechanism机制(通过环境变量`java.endorsed.dirs`)不再被支持