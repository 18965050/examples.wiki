## 模块化模式
对于模块的划分, 一般来说有两种方式:
1. 应用领域划分, 这种方式实现比较简单, 模块一般会比较大, 但不可复用
2. 可复用划分, 这种方式实现比较复杂, 但模块一般比较精细, 有利于后期的扩展

### 精干模块

### API模块
#### 隐式读取
隐式读取是一个不太容易发现的问题. 举个例子, 我们目前有三个模块:
- `easytext.domain.api`模块, 里面有个Bean对象
	```java
	package easytext.domain.api;
	
	public class Text {
	
	   private String theText;
	
	   public String getTheText() {
	      return this.theText;
	   }
	
	   public void setTheText(String theText) {
	      this.theText = theText;
	   }
	
	   public int wordcount() {
	      return 42; // Why not
	   }
	
	}
	```

	其暴露出的包为
	```java
	module easytext.domain.api {
	   exports easytext.domain.api;
	}	
	```

- `easytext.repository.api`模块,module-info.java为:
	```java
	module easytext.repository.api {
	   exports easytext.repository.api;
	   requires  easytext.domain.api;
	}
	```

	其有一个接口
	```java
	package easytext.repository.api;
	
	import easytext.domain.api.Text;
	
	public interface TextRepository {
	//注意这个接口返回的是Text对象
	  Text findText(String id);
	}
	```

- `easytext.client`模块, 其module-info.java为:
	```java
	module easytext.client {
	   requires easytext.repository.api;
	   uses easytext.repository.api.TextRepository;
	}
	```

	有一个主类,为:
	```java
	package easytext.client;
	
	import java.util.ServiceLoader;
	
	import easytext.repository.api.TextRepository;
	
	public class Client {
	
	   public static void main(String... args) {
	      TextRepository repository = ServiceLoader.load(TextRepository.class)
	         .iterator().next();
	
	      repository.findText("HHGTTG").toString();
	   }
	
	}
	```

注意, 在这种情况下编译是不通过的, 因为Client.java中repository.findText()方法返回的是Text对象, 并没有在模块`easytext.client`中被引入进来. 

我们可以通过在模块`easytext.repository.api`的module-info.java中通过transitive关键词来解决此问题. 

另外, jdk也提供了`-Xlint:exports`参数来协助查询隐式读取的问题. 
```java
javac -Xlint:exports --module-source-path src -d out -m easytext.repository.api
```

#### 带默认实现的API模块
带默认实现的API模块是暴露出的API和实现在同一个模块中, 这种方式有好有坏, 好的方面在于确保API有个默认的实现,这样在使用`ServiceLoader.load()`方法时不会由于没有实现类而抛出异常, 但坏的方面在于其他API实现依赖的模块就比较重,因为还包括默认的实现

### 聚合模块
聚合模块指的是模块中只有module-info.java文件, 而没有其他代码的模块.在module-info.java文件中, 通过`requires`引入其他模块. 比如JDK9中的`java.se`和`java.se.ee`模块. 
这类模块一般使用在两个地方:
1. 快速的引入所有需要的模块,而不考虑精确的模块引入
2. 当一个大模块需要拆分为若干个小模块时, 通过这种方式可安全的进行拆分

### 避免循环依赖
将一个jar包拆分为多个模块并不是一个容易的是, 一个需要避免的方面在于两个模块之间的直接循环依赖, 这是不被支持的. 一种解决方式是可以通过抽象出接口, 通过间接循环依赖的方式来避免直接循环依赖的问题

### 可选依赖
#### 静态引入
静态引入(requires static)类似于maven中的`provided scope`, 指的是引入的模块只在编译时有效, 在运行时无效

static还可以和transitive结合使用,比如:
```java
module questionable {
	exports questionable.api;
	requires transitive static fastjsonlib;
}
```

### 版本
JDK中的模块管理没有版本的概念, 而是通过构建工具(Maven,Gradle)来进行版本的控制.

### 资源封装
从另一个模块中加载资源(比如xml, prop文件等)和从classpath中加载资源完全不同(classpath中jar包里面的资源默认是可以访问的). 模块中的资源默认是封装的,即不能被另一个模块加载.

运行`chapter5\resource_encapsulation`中的例子(原始例子有问题, firstresourcemodule需要依赖secondresourcemodule),我们发现:
- 不在模块暴露出的package中的资源可以访问
- 在模块暴露出的package中的class文件可以访问
- 在模块暴露出的package中资源不可访问