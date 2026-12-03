# Enterprise Application Development
# Lab 1: Introduction to JDBC with MySQL

## Main Topics
- Introduction to Maven and JDBC using MySQL
- Understanding and using annotations provided by Lombok and JPA

## Major Explanations
### **File Name: Main.java (package org.example)**
- Explanation of major annotations:
    - `@Entity` defines model *Movie* as a persistent database entity.
    - `@Data` makes Lombok generate getters, setters, toString(), equals() and hashCode()
    - `@Id` identifies the variable as a primary key
    - `@GeneratedValue` generates the value using the strategy defined in the parenthesis (IDENTITY; i.e. incremental values)

***PREVIOUS MISTAKES:***
1. `@GeneratedValue(strategy = GenerationType.IDENTITY)` wasn't included; the id doesn't increment well.
2. `id` is better to be the type of `Integer` rather than `int`. The type `Integer` falls back to `null` when the `id` is `null`.



### **File Name: hibernate.cfg.xml (src/main/resources/)**
- Contains the configurations that connect Java to the database
- Contains the connection driver, url, username and password
- It also contains the entity mappings (which is the `Movie` model here)



### **File Name: Main.java (package org.example)**
- We create a `Movie` object named `movie` and we use the setters to define its variable values.
- We create a `Configuration` object to read the `hibernate.cfg.xml' file by default.
- We create a `sessionFactory`; it creates a factory for opening hibernate sessions.
- We open one `session` and begin transactions.
- Use `persist` to make the object persistent in the database.
- Finally we use `commit()` to commit the database transaction finally to the database.

***IMROVEMENTS***:
1. Closed session and sessionFactory after completing the transaction.
2. Used try-catch-finally, since the transaction must roll back if any failure occurs on the `persist()` or `commit()` stages.