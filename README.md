# SQLJDBC

Console student CRUD in plain Java + JDBC + MySQL.

## Features
- Menu: insert, view by id, update age, delete, list all
- PreparedStatements, config from `Application.properties`
- `UTILJDBC`: connection + resource-closing helpers

## Setup
1. Java 8+, MySQL, Connector/J on the classpath (Eclipse user library `MySQLlib`).
2. Create the DB:
```sql
CREATE DATABASE sinfo; USE sinfo;
CREATE TABLE student(id INT AUTO_INCREMENT PRIMARY KEY, rollno INT, name VARCHAR(100), age INT);
```
3. `Application.properties` in the working dir:
```
url=jdbc:mysql:///sinfo
user=<user>
password=<password>
```
4. Run `com.preparedstatements.query.StudentDBMS`.

## Structure
`src/com/Util/JDBC` helper, `src/com/preparedstatements/query` menu + operations, `src/com/Insert` Statement demo.

## Known issues
- DB password is committed: rotate it, gitignore the file
- Connection errors are swallowed (NPE later)
- Names with spaces are truncated (`Scanner.next()`)
- `bin/` committed, no build tool or tests
