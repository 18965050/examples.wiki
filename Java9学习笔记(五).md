## 高级模块化模式

### deep reflection问题
在JDK9之前, 我们可以通过反射中的`setAccessable(true)`来访问对象中非public的字段. 但在JDK9的模块中, 这种方式不行了, 会抛出InaccessibleObjectException异常

要解决这个问题, 可使用`open module`,其允许使用deep reflection来访问模块中类的非public字段
```java
open module deepreflection {
	exports api;
}
```

上例中, deepreflection模块对模块中所有类的非public字段都可以通过deep reflection方式访问, 而其他模块对于暴露出去的api包中的非public字段可通过deep reflection方式访问

也可以使用`opens`关键词(注意: 不是open)也可以放在包前面, 比如:
```java
module deepreflection {
	exports api;
	opens internal;
}
```

注意, 这个包含义和之前(open关键词放在模块前)不同, 其表明只有internal包可以使用deep reflection,而api包则不行. 

`opens`关键词也可以给指定模块开放deep reflection功能, 比如:
```java
module deepreflection {
	exports api;
	opens internal to library;
}
```

如果要对JDK中的类或其他第三方框架中的类使用deep reflection, 我们就不能通过上述方式了(除非我们自己修改并编译源码),我们可以通过下面的java命令参数来实现:
```java
--add-opens <module>/<package>=<targetmodule>
```

### 反射中的模块
JDK9中添加了一个类:`java.lang.Module`, 其被用来:
- 反射: 获取模块属性
- 修改: 改变运行时的模块特性
- 访问: 从模块中获取资源

#### 反射
Module可用通过class获取:
```java
Module module = String.class.getModule();
```

Module中有个不可变的ModuleDescriptor字段, 用于获取配置在module-info.java中的信息

![module-class-diagram](attachment/img/5/module-class-diagram.png)

#### 修改
Module.java提供了4个方法用于修改:
- addExports(String packageName, Module target)
- addOpens(String packageName, Module target)
- addReads(Module other)
- addUses(Class<?> serviceType)

我们应该尽量不使用这些方法来在运行时修改模块的性质.

#### 模块注解
和`package-info.java`文件中可以给package添加注解类型, `module-info.java`文件中也可以给模块添加注解. 为此, `java.lang.annotation.ElementType`枚举特地添加了一个枚举元素`MODULE`,比如:
```java
@Deprecated
module m {
}
```

我们也可以自定义模块注解:
```java
package javamodularity.annotatedmodule;

import java.lang.annotation.*;
import static java.lang.annotation.ElementType.*;

@Retention(RetentionPolicy.RUNTIME)
@Target(value={PACKAGE, MODULE})
public @interface CustomAnnotation {
}

//使用
import javamodularity.annotatedmodule.CustomAnnotation;

@CustomAnnotation
module annotated { }
```

### 容器应用类型

#### layer和configuration
module layer相对于module类似于class loader相对于class,都是一种加载和实例化的机制. 
module layer中放置的为已解析的模块.module layer可以指向父layer并形成单向图. 最底层的为boot layer.
如果要创建一个ModuleLayer,则必须先创建出描绘此layer中模块图的configuration.一般的流程为:
1. 通过ModuleFinder定位出文件系统中一个或多个路径的模块
2. 通过父configuration来构建自己的configuration
3. 通过父ModuleLayer的defineModulesWithOneLoader来构建新的ModuleLayer

#### 插件体系
我们可以不通过模块依赖(`--module-path`)而是通过动态创建ModuleLayer的方式来加载插件实现. 这种方式下, 不同的ModuleLayer可以有不同的ClassLoader,能实现同一模块不同版本共存. 
```java
public static void main(String... args) {
	if (args.length < 1) {
	  System.out.println("Please provide plugin directories");
	  return;
	}
	
	//arg为编译后的模块路径
	System.out.println("Loading plugins from " + Arrays.toString(args));
	
	Stream<ModuleLayer> pluginLayers = Stream
	  .of(args)
	  .map(dir -> createPluginLayer(dir)); //<1>
	
	pluginLayers
	  .flatMap(layer -> toStream(ServiceLoader.load(layer, Plugin.class))) // <2>
	  .forEach(plugin -> {
	     System.out.println("Invoking " + plugin.getName());
	     plugin.doWork(); // <3>
	  });
}

static ModuleLayer createPluginLayer(String dir) {
	ModuleFinder finder = ModuleFinder.of(Paths.get(dir));
	
	Set<ModuleReference> pluginModuleRefs = finder.findAll();
	Set<String> pluginRoots = pluginModuleRefs.stream()
	         .map(ref -> ref.descriptor().name())
	         .filter(name -> name.startsWith("plugin")) // <1>
	         .collect(Collectors.toSet());
	
	ModuleLayer parent = ModuleLayer.boot();
	Configuration cf = parent.configuration()
	  .resolve(finder, ModuleFinder.of(), pluginRoots); // <2>
	
	ClassLoader scl = ClassLoader.getSystemClassLoader();
	ModuleLayer layer = parent.defineModulesWithOneLoader(cf, scl); // <3>
	
	return layer;
}

static <T> Stream<T> toStream(Iterable<T> iterable) {
	return StreamSupport.stream(iterable.spliterator(), false);
}
```

#### 容器体系
请查看例子`chapter6\container`, 注意这个例子中输入参数:
- appDir: 包含rootModule的完整路径, 比如`L:\github\java9\examples\classes\production\app.a`
- rootmodule: 模块名. 比如`app.a`
- appClass: 类的全限定名.比如`app.a.AppA`
- appClassPkg: 包名. 比如`app.a`(这里的app.a不是模块名,只是碰巧相同而已)

#### 容器的平台模块(platform modules)依赖
如果容器在启动中不需要某个平台模块, 但容器加载的插件需要摸个平台模块时,该怎么办呢? 可以在容器启动中使用`--add-modules ALL-SYSTEM`参数来解决这个问题. 保证容器依赖完整的平台模块