[To table of content](table-of-content)
***

application.properties file is the main config file.
For meaning of quick start there is predefined application.properties , located in https://github.com/sergmain/mhbp/blob/main/src/main/resources/application.properties

There are some methods to redefine default parameters:
  - define OS environment variables
  - create a new application.properties file
  - others

Full documentation on how to configure parameters for application can be found at -  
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
The current supported database are H2 and mysql. MariaDB should work as well.
We strongly recommend to use mysql/mariadb for real testing, i.e. using OpenAI's 'evals' repository. 

H2 is being used as default database is working in 'file' mode and can't handle too many promptsCurrently, OpenAI's 'evals' repository contains 300k+ prompts.

To configure Mysql you need to set the following OS environment variables
- MHBP_DB_URL
- MHBP_DB_USERNAME
- MHBP_DB_PASSWORD

db url for default installation of Mysql is:

```text
jdbc:mysql://localhost:3306/mhbp?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=CONVERT_TO_NULL&autoReconnect=true&failOverReadOnly=false&maxReconnects=10&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=America/Los_Angeles&sslMode=DISABLED&allowPublicKeyRetrieval=true
```
where:
- localhost - address on which mysql is listening
- 3306 - port (default value for mysql)
- mhbp - name of scheme to use 

> - For mysql Connect/J 5.7 the value zeroDateTimeBehavior must be zeroDateTimeBehavior=convertToNull
> - for version 8.x correct value is zeroDateTimeBehavior=CONVERT_TO_NULL


To use mysql as a target database profile must be specified in command line:

```text
java -Dprofile=mysql -jar target/mhbp.jar
```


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
    
