[To table of content](table-of-content)
***

application.properties file is the main config file.
For meaning of quick start there is predefined application.properties , located in https://github.com/sergmain/mhbp/blob/main/src/main/resources/application.properties

To redefine default parameters you need to create a new application.properties file.

Full documentation on how to configure application.properties can be found at -  
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html

#### OS environment variables
The easiest way to change properties is to use OS environment variables.

change property mhbp.home: 
```
MHBP_HOME=/mhbp_home_refactoring
```

change property mhbp.threads.queryApi: 
```
MHBP_THREADS_QUERYAPI=4
```

#### Database
Properties for defining other datasource (not H2) are: 

```properties
# ===============================
# = DATA SOURCE
# ===============================

# start of postgresql section db @localhost
#spring.datasource.url=jdbc:postgresql://localhost:5432/mh?user=mh&password=qwe321&sslmode=require
#spring.datasource.username=mh
#spring.datasource.password=qwe321
#spring.datasource.driver-class-name=org.postgresql.Driver
#spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQL95Dialect
# end of postgresql section

# # start of mysql section db @localhost
spring.datasource.url = jdbc:mysql://localhost:3306/mh?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=CONVERT_TO_NULL&autoReconnect=true&failOverReadOnly=false&maxReconnects=10&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=America/Los_Angeles&sslMode=DISABLED&allowPublicKeyRetrieval=true
spring.datasource.username = mh
spring.datasource.password = qwe321
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL57Dialect
# end of mysql section

spring.jpa.properties.hibernate.temp.use_jdbc_metadata_defaults = false

spring.datasource.maxActive=100
spring.datasource.maxIdle=50
spring.datasource.minIdle=50
spring.datasource.initialSize=50
spring.datasource.removeAbandoned=true

spring.jpa.show-sql = false

# Keep the connection alive if idle for a long time (needed in production)
spring.datasource.testWhileIdle = true
spring.datasource.validationQuery = SELECT 1
```
> - For mysql Connect/J 5.7 the value zeroDateTimeBehavior must be zeroDateTimeBehavior=convertToNull
> - for version 8.x correct value is zeroDateTimeBehavior=CONVERT_TO_NULL


The full list of Spring's properties you can find here:
https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html

#### MHBP properties

```properties
mhbp.cors-allowed-origins=http://localhost:4200, http://localhost:8888, http://localhost:8080, https://amhbp8080.metaheuristic.ai

mhbp.ssl-required=false

# password - 123
mhbp.main-password=$2a$10$jaQkP.gqwgenn.xKtjWIbeP4X.LDJx92FKaQ9VfrN2jgdOUTPTMIu
mhbp.main-username=q
```

Globals properties   
- mh.cors-allowed-origins - string, comma separated list of site urls which will be allowed by CORS, 
    i.e. http://acme.com . There isn't default value for this property.
- mhbp.ssl-required - boolean, is ssl/tsl required or simple HTTP request is allowed
- mhbp.main-password - password for user with role ROLE_MAIN_ADMIN. pre-defined password is 123 
 
to encode password the following code can be used:
#### Python
`bcrypt.gensalt(rounds = 10, prefix=b"2a")`
> Source: https://stackoverflow.com/questions/48373718/what-is-the-equivalent-of-java-bcryptpasswordencoder-in-python-cli

#### Java, Spring Boot
```java
@SpringBootApplication
public class EncryptPassword implements CommandLineRunner {

    @Configuration
    public static class Config {
        @Bean
        public PasswordEncoder getPasswordEncoder() {
            return new BCryptPasswordEncoder(10);
        }
    }

    private final PasswordEncoder passwordEncoder;
    public EncryptPassword(PasswordEncoder passwordEncoder) {
        this.passwordEncoder = passwordEncoder;
    }

    public static void main(String[] args) {
        SpringApplication.run(EncryptPassword.class, args);
    }

    @Override
    public void run(String... args) {
        if (args.length==0) {
            System.out.println("EncryptPassword <password>");
            return;
        }
        System.out.println("Passwords:");
        System.out.println("\tplain password:   " + args[0]);
        System.out.println("\tpassword encoded: " + passwordEncoder.encode(args[0]));
   }
}
```
    
