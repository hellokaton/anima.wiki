## Update Data

**Database Update**

```java
String newName = "biezhi_" + System.currentTimeMillis();
int result = update().from(User.class).set("user_name", newName).execute();
// UPDATE users SET user_name = ?

result = update().from(User.class).set("user_name", newName).where("id", 1).execute();
// UPDATE users SET user_name = ? WHERE id = ?
```

**Instance Update**

```java
User user = new User();
user.setId(1);
user.setAge(22);
user.setUserName("jack");
user.update();
// UPDATE users SET age = ?, user_name = ? WHERE id = ?
```

**Update By Primary Key**

```java
new User().set("user_name", "jack").updateById(3);
// UPDATE users SET user_name = ? WHERE id = ?
```

## Delete Data

```java
int result = delete().from(User.class).where("id", 1).execute();
// DELETE FROM users WHERE id = ?
```

**Instance Delete**

```java
User user = new User();
user.setAge(15);
user.setUserName("jack");
user.delete();
// DELETE FROM users WHERE age = ? AND user_name = ?
```

**Delete By Primary Key**

```java
Anima.deleteById(User.class, 5);
// DELETE FROM users WHERE id = ?
```

**Batch Delete**

```java
Anima.deleteBatch(User.class, 1, 2, 3);

Anima.deleteBatch(User.class, List<Integer>);

// DELETE FROM users WHERE id in (?, ?, ?)
```