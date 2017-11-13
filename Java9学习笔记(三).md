## 服务
在上例中, 模块并没有完全的解耦. 比如,我们必须引用实现类`FleschKincaid`来实例化词法解析器. 我们可以进一步使用服务的方式来进行完善.我们可以将实现拆分为api模块和实现模块

### providers和users
providers和users不同于exports和requires(编译时依赖),提供了一种运行时(runtime)的依赖:
![providers-users](attachment/img/3/providers-users.png)

在这种方式下, 服务提供方的module-info.java为:
```java
module provider.method.example {
    requires easytext.analysis.api;

    provides javamodularity.easytext.analysis.api.Analyzer
      with javamodularity.providers.method.ExampleProviderMethod;
}
```

服务实现可以有以下两种方式:
1. 无参数的构造函数
2. 无参数的`public provider`方法实现

服务使用方的module-info.java为:
```java
module main {
    requires easytext.analysis.api;

    uses javamodularity.easytext.analysis.api.Analyzer;
}
```

这样, 使用时, 可以通过ServiceLoader来获取实现类:
```java
Iterable<Analyzer> analyzers = ServiceLoader.load(Analyzer.class);

for (Analyzer analyzer : analyzers) {
    System.out.println(analyzer.getName());
}
```

需要注意的是: 使用方需要将接口实现对应的模块依赖进来. 

### 过滤
对服务实现的过滤是在消费方实现的. 比如下面这段代码:
```java
ServiceLoader<Analyzer> analyzers =
  ServiceLoader.load(Analyzer.class);

#只过滤出比较快(fast)的解析器
analyzers.stream()
  .filter(provider -> isFast(provider.type()))
  .map(ServiceLoader.Provider::get) 
  .forEach(analyzer -> System.out.println(analyzer.getName()));
```

在上面的例子中, 我们发现一个奇怪的现象, 我们居然可以获取被封装实现类的class(上面的`provider.type()`返回),而实现类并没有exports出来. 实际上, 这在JDK9中是被允许的, 但不能根据此class通过反射来实例化对象.


### jlink
在前面, 我们已经知道jlink命令可以制作一个运行时的可执行模块. 但默认情况下, jlink并不会将运行时的依赖(providers和users)模块打包进来.我们需要手动的添加进来.比如:
```java
#手动添加coleman,kincaid,naivesyllablecounter等模块
jlink --module-path mods/:$JAVA_HOME/jmods \
--add-modules easytext.cli \
--add-modules easytext.analysis.coleman \
--add-modules easytext.analysis.kincaid \
--add-modules easytext.analysis.naivesyllablecounter \
--output image
```

否则, 运行时通过`ServiceLoader.load()`方法会找不到实现类