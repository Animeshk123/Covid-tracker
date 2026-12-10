# Student Management

Spring Boot + JPA + Thymeleaf + MySQL web app for student CRUD. Standalone: not a frontend for SQLJDBC (different DB and table).

## Features
- List, add, edit, delete students (first name, last name, email)
- Bootstrap UI, tables auto-created by Hibernate

## Setup
1. Java 17+, MySQL, `CREATE DATABASE tsms;`
2. Set in `application.properties`:
```
spring.datasource.url=jdbc:mysql://localhost:3306/tsms
spring.datasource.username=<user>
spring.datasource.password=<password>
```
3. `./mvnw spring-boot:run`, open http://localhost:8082/students

## Routes
`GET /students`, `GET /students/new`, `POST /students`, `GET /students/edit/{id}`, `POST /students/{id}`, `GET /students/{id}` (delete)

## Known issues
- DB password is committed: rotate it
- Delete via GET
- Unknown id gives a 500
- No validation or auth
