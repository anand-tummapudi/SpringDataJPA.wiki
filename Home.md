**_SpringDataJPA_** is used for implementing ORM module in spring framework. 
Inorder to implement it, we need to create spring starter application with the dependencies spring web, spring jpa, lombok, driver class required for the respective database we use. In application.properties file, we need to ad the required datasource configurations. For example the following configurations for MySQL database.

`spring.jpa.hibernate.ddl-auto = update

spring.datasource.url = jdbc:mysql://localhost:3306/studentdb

spring.datasource.username= root

spring.datasource.password = mysql123

spring.datasource.driver-class-name = com.mysql.jdbc.Driver

spring.jpa.show-sql = true
`


