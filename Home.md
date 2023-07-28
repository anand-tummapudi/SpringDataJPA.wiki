**_SpringDataJPA_** is used for implementing ORM module in spring framework. 
Inorder to implement it, we need to create spring starter application with the dependencies spring web, spring jpa, lombok, driver class required for the respective database we use. In application.properties file, we need to ad the required datasource configurations. For example the following configurations for MySQL database.

`spring.jpa.hibernate.ddl-auto = update`

`spring.datasource.url = jdbc:mysql://localhost:3306/studentdb`

`spring.datasource.username= root`

`spring.datasource.password = mysql123`

`spring.datasource.driver-class-name = com.mysql.jdbc.Driver`

`spring.jpa.show-sql = true`

1. spring.jpa.hibernate.ddl-autp = update property is used to map the entities with the relations. Whatever the changes we do to the entities, that will be reflected to the relation or a table.
2. We can create the entity and start the application, the created entity will create the database table with the entity name in the database given in the data source details.
3. Following are the various annotations we use
     * @Table - annotation is used to specify the table name. If we start the application, a new table with name STUDENT_TBL will be created in the database.
       `@Table(name="STUDENT_TBL")`
     * @Column - Annotation is used to define the column. By default column names with the attribute name will be created. If we specify the column name, column will be added with the given name.
`@Column(name="email_address")`
    * @SequenceGenerator - used to create a sequence and use it for the Id 
    
   ` @SequenceGenerator(
            name="student_sequence",
            sequenceName = "student_sequence",
            allocationSize = 1
    )`

   ` @GeneratedValue(
            strategy = GenerationType.SEQUENCE,
            generator = "student_sequence"
    )`

 4. Declaring constraints in the table. using UniqueContraints attribute in @Table annotation we can define the constraints.

    `@Table(name="STUDENT_TBL",
    uniqueConstraints = @UniqueConstraint(
            name="emailid_unique",
            columnNames = "email_address "
    )
)`




 

