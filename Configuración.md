Crear los siguientes archivos en el $USER_HOME/.sepomex

application-DEVELOPMENT.yml

```yaml
spring:
  datasource:
    url:  jdbc:mysql://localhost/sepomex
    username: sepomexUser
    password: s3p0m3xDB
    driverClassName: com.mysql.jdbc.Driver
    maxActive:  50
    maxIdle: 5
    minIdle: 25
    initialSize: 10
    validationQuery: SELECT 1
    testOnBorrow: true
    testOnReturn: false
    testWhileIdle: true
    timeBetweenEvictionRunsMillis: 5000
    minEvictableIdleTimeMillis: 60000
    maxWait: 10000
    template:
      cache: false
      jpa:
        generateDdl: true
```