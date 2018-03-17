Saving data through `Anima` is a process of persisting a Java object to a database, so you only need to create an object and then save it. Anima will return you a `ResultKey` object through which you can save the database. The primary key.

```java
User user = new User();
user.setUserName("save1");
user.setAge(99);
Integer id = user.save().asInt();
```

You can also save it with the ʻAnima` static methods `save` and `saveBatch`.

```java
Anima.save(new User("save3", 100));
```

```java
List<User> users = new ArrayList<>();
users.add(new User("user1", 10));
users.add(new User("user2", 11));
users.add(new User("user3", 12));
Anima.saveBatch(users);
```