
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

#### 使用encapsulated api编译
不同于上述运行(java命令)encapsulated api,由于提供了`--illegal-access=permit`参数, 不会抛出异常. 如果编译时(javac)使用未export的encapsulated api,会抛出异常.JDK9这么做是因为后续会逐步取消的强封闭包访问的违反, 但又需要兼容现有的代码. 

我们只有在编译时(javac)通过如下的参数来解决这个问题:
```java
#将sun.security.x509包暴露给所有classpath中的jar包
--add-exports java.base/sun.security.x509=ALL-UNNAMED
```

当然,我们最好不要这样做, 因为`sun.security.x509`包是不对外暴露的, 应该使用其他的替换包

#### 删掉的类
在JDK9中,有些类已经被删除了. 比如`sun.misc.BASE64Encoder`.因此即使在老版本中编译但在JDK9中运行, 也会抛出`ClassNotFoundException`. 注意这点和上面的违反deep reflection不同. 我们可以使用命令`jdeps`来进行分析(jdeps命令只对class文件进行分析)
```java
jdeps -jdkinternals removed/RemovedTypes.class
```

#### JavaEE API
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

#### jdk.unsupported模块
jdk.unsupported模块包含了应该是JDK内部使用的包, 比如`sun.misc`包(你们的Unsafe类被第三方使用).但由于这些包中的类被第三方使用, 又不能删除或不暴露出去. 因此将这些包放在了`jdk.unsupported`模块中. 如果要使用这些包, 需要明确将此模块通过`requires`关键词或`--add-module`参数添加进来. 将来这个模块中包可能会变更.

#### 其他变化
1. rt.jar这个巨大的文件不存在了.取而代之的是一个个模块
2. 不同于之前的版本名称以`1.X`表示, JDK9版本号直接从`9.0.0`开始
3. Endorsed Standard Override Mechanism机制(通过环境变量`java.endorsed.dirs`)不再被支持

### 迁移到模块系统
JDK9中, 如果使用模块系统, module路径是读取不到classpath的, 因此我们需要将类路径(classpath)的jar包放入模块路径中. 

#### 自动模块
针对上述, 为了兼容现有系统中很多未模块化的第三方依赖, 因此JDK9支持自动模块, 即放入模块路径(--module-path)中的jar包如果没有`mdule-info.java`文件,也可以将其作为一个模块来看待. 
自动模块具有如下特点:
1. 没有`module-info.java`文件
2. 如果META-INF/MANIFEST.MF文件中有定义模块名称(`Automatic-Module-Name`),则模块名为此模块名; 否则模块名根据文件名生成. 生成规则为: (1) 用点号(`.`)代替横杠(`-`);(2)忽略版本号. 比如jackson-core-2.8.8.jar的模块名为jackson.core
3. jar包对解析出来的依赖模块都是`requires transitive`
4. jar包exports所有package
5. 读的是类路径
6. 不能和其他模块拥有相同的包

请看例子`chapter8/jackson`,其结构图从左边变到了右边
![automatic-module](attachment/img/6/automatic-module.png)

在这个例子中还有一个地方需要注意: jackson-databind.jar包变成了automatic module,但其需要访问待json化的对象. 因此要么将此对象exports给jackson-databind.jar:
```java
exports demo to jackson.databind;
```

要么开放此对象的deep reflection权限, 让jackson-databind.jar可以通过反射访问:
```java
opens demo;
```

或者, 我们可以通过VM参数来实现:
```java
--add-exports books/demo=jackson.databind
--add-opens books/demo
```

对于automatic module是`export transitive`其依赖, 我们可以看个有趣的例子: chapter8\readability_rules. 在这个例子中, Main类引用到了`com.fasterxml.jackson.core.Versioned`类, 而这个类是在jackson-core.jar中, 虽然我们没有在module-info.java文件中明确指出依赖`requires jackson.core`,但依然可以编译通过. 这是由于我们的依赖`requires jackson.databind`对jackson.core是`exports transitive`

#### 自动模块和classpath
JDK9中,在classpath中的jar包称之为unnamed module. unnamed module可以读取所有明确定义的module(包括automatic module). unnamed module对classpath exports所有的包, 并可读取所有的其他module;automatic module可读取其他所有的module(包括unnamed module),而明确定义的module只能读取明确的module和automatic module.

#### jdeps
```java
jdeps -recursive -summary -cp lib/*.jar out
```

#### split package
split package指的是在不同的jar中拥有相同的package. 实际上, 在JDK9之前, 这是个很头疼的问题, 并且, 也不容易解决. 比如依赖相同library的不同version.
classpath是支持split package的, 其处理的策略为先读到谁就先用谁.但模块系统则不支持split package, 即不同的module不允许有split package,否则会编译失败. 

但为了减轻往模块化迁移的难度, JDK9又支持automatic module和unnamed module可以拥有split package. 在加载时, 只会加载automatic module中的package, 而unnamed module中的package则被忽略. 因此, 如果你准备改写第三方的代码实现, 可以将改写的内容放入automatic module. 但需要注意, 这个方法对JDK代码不适用. 