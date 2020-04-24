Add the following in your `application.properties`, adapting to your mySQL settings :

```
spring.datasource.username=root
spring.datasource.password=password
spring.datasource.url=jdbc:mysql://mysql-standalone:3306/todont
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```