Anima provides a way to query the database in the same way as using Stream in Java 8 and its syntax looks like writing a SQL statement.

First we import the `select` global static method `Anima`.

```java
import static io.github.biezhi.anima.Anima.select;
```

## Query By Primary Key

```java
User user = select().from(User.class).byId();
```

This method will produce a SQL statement `SELECT * FROM users WHERE id = ?`. Anima uses the placeholders in `PreparedStatement` to pass parameters.
At the same time, specific parameter information will also be printed out on the console.

## Query By Primary Key List

```java
List<User> users = select().from(User.class).byIds(1, 2, 3);
// SELECT * FROM users WHERE id in (?, ?, ?)
```

## Query count

```java
long count = select().from(User.class).count();
// SELECT COUNT(*) FROM users
```

## Query By Condition

```java
List<User> users = select().from(User.class).like("user_name", "%o%").all();
// SELECT * FROM users WHERE user_name LIKE ?
```

There are many conditions here, below is a table of conditions.

| Conditions | Param Example | SQL |
|:-----:|:-----|:-----|
| `where` | `where("id", 10)`  | `WEHRE id = ?` |
| `where` | `where("age > ?", 10)`  | `WEHRE age > ?` |
| `like` | `like("user_name", "jac%")`  | `WEHRE user_name like ?` |
| `isNotNull` | `isNotNull("user_name")`  | `WEHRE user_name IS NOT NULL` |
| `isNull` | `isNull("user_name")`  | `WEHRE user_name IS NULL` |
| `not` | `not("age", 27)`  | `WEHRE age <> ?` |
| `in` | `in("age", 10, 22, 32)`  | `WEHRE age IN (?, ?, ?)` |
| `in` | `in("age", list)`  | `WEHRE in (?, ?, ?)` |
| `between` | `between("age", 10, 22)`  | `WEHRE age BETWEEN ? and ?` |
| `gt` | `gt("age", 10)`  | `WEHRE age > ?` |
| `gte` | `gte("age", 10)`  | `WEHRE age >= ?` |
| `lt` | `lt("age", 10)`  | `WEHRE age < ?` |
| `lte` | `lte("age", 10)`  | `WEHRE age <= ?` |

## Query By Custom SQL

```java
String name = select().bySQL(String.class, "select user_name from users limit 1").one();
```

or 

```java
List<String> names = select().bySQL(String.class, "select user_name from users limit ?", 3).all();
```

## Query the specified column

```java
User user = select("user_name").from(User.class).one();
// SELECT user_name FROM users LIMIT 1
```

## Order By

```java
User user = select("user_name").from(User.class).order("id desc").one();
// SELECT user_name FROM users ORDER BY id desc LIMIT 1
```

## Query limit

```java
List<User> users = select().from(User.class).order("id desc").limit(5);
// SELECT * FROM users ORDER BY id desc LIMIT 5
```

```java
List<User> users = select().from(User.class).order("id desc").limit(2, 3);
// SELECT * FROM users ORDER BY id desc LIMIT 2, 3
```

## Paging

```java
Page<User> userPage = select().from(User.class).order("id desc").page(1, 3);
// SELECT COUNT(*) FROM (SELECT * FROM users) tmp
// SELECT * FROM users ORDER BY id desc LIMIT ?, ?
```

The paging object `Page` stores information such as the top and bottom pages, the total number of records, the total number of pages, whether there are top and bottom pages, and so on.

## Lambda expressions

Sometimes people do not like to write blunt SQL because they will encounter refactoring issues, such as writing `user_age > ?` When modifying fields, you may forget to modify the SQL statement. In Anima you can use lambda expressions to improve this problem, with a few examples.

```java
User user = select().from(User.class).where(User::getUserName).eq("jack").one();
```

```java
List<User> user = select().from(User.class)
                .where(User::getUserName).notNull()
                .and(User::getAge).gt(10)
                .all();
```

As you can see, in fact, the changes are simpler than the previous ones, except that the column to be operated on is replaced by a method reference (`User::getUserName`). The others are the same.