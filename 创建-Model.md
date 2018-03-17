创建一个数据库 `Model` 非常容易，Anima 需要你知道一些约定，这样你在编程中会省去更多不必要的操作。

## Model 约定

* 模型类以驼峰式命名（`HelloWorld`、`User`）
* 对应的数据库表是类名的复数形式，以下划线(`_`)分隔（`hello_words`、`users`）
* 字段命名也是同样
* 默认表的主键是 `id`

## 创建 Model

假设目前我们有一张数据表，它是类似下面的结构

```sql
CREATE TABLE `users` (
  `id` int(10) NOT NULL AUTO_INCREMENT,
  `user_name` varchar(50) NOT NULL DEFAULT '',
  `age` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

那么我们创建一个 `Model` 

```java
public class User extends Model {
    private Integer id;
    private String userName;
    private Integer age;
    // getter 和 setter 省略
}
```

这样就完成了 `Model` 的创建。