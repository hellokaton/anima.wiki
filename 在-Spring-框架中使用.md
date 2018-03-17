## Spring XML 方式

```xml
<bean id="mysqlDS" class="org.apache.commons.dbcp.BasicDataSource">
    <property name="driverClassName">com.mysql.jdbc.Driver</property>
    <property name="url">jdbc:mysql://localhost:3306/testDB</property>
    <property name="username">user</property>
    <property name="password">pass</property>
</bean>
<bean id="anima" class="io.github.biezhi.anima.Anima">
    <constructor-arg index="0" ref="mysqlDS"/>
</bean>
```

## Spring Boot

```java
@Autowired
private DataSource dataSource;

@Bean
public Anima anima(){
    return new Anima(dataSource);
}
```

