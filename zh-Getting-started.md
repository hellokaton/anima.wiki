现在我们开始尝试使用 Anima 操作数据库，Anima 是基于 Java8 创造的，所以你必须确定已经安装了 Java8。

## 使用 Maven

**在你的 `pom.xml` 文件中引入 `anima` 依赖**

```xml
<dependency>
    <groupId>io.github.biezhi</groupId>
    <artifactId>anima</artifactId>
    <version>0.0.3</version>
</dependency>
```

## 使用 Gradle

```bash
compile 'io.github.biezhi:anima:0.0.3'
```

现在你已经完成了配置，请尽量使用较新版本的依赖，可以在 README 中看到最新的 maven 版本号。

## 配置数据库连接

下面分别是 MySQL、SQLite、H2 的配置示例，在生产环境下你可以给 `open` 方法传递一个 `DataSource` 对象。

```java
// MySQL
Anima.open("jdbc:mysql://127.0.0.1:3306/demo", "root", "123456");

// SQLite
Anima.open("jdbc:sqlite:./demo.db", null, null);

// H2
Anima.open("jdbc:h2:file:~/demo;FILE_LOCK=FS;PAGE_SIZE=1024;CACHE_SIZE=8192", "sa", "");
```

> 这里会创建一个全局的 `Sql2o` 对象 (Sql2o 为数据库操作作支持，Anima修改了部分源码)

下面我们开始创建一个 `Model` 来操作数据库吧。