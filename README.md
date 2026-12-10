# Blogging APIs

REST backend for a blog: users, categories, posts, comments and post images. Spring Boot 3.2 + Spring Data JPA + MySQL, Java 17, Maven.

## Features
- CRUD for users, categories, posts; add/delete comments
- Posts by user or category; keyword search
- Pagination and sorting (`pageNumber`, `pageSize`, `sortBy`, `sortDir`)
- Post image upload/download (10 MB max, saved in `images/`)
- DTO validation, global exception handler (ModelMapper)

## Setup
1. Java 17+, MySQL, `CREATE DATABASE newblog_apis;`
2. In `application.properties` set `spring.datasource.username` / `password`
3. `./mvnw spring-boot:run` -> http://localhost:9090 (tables auto-created)

## Endpoints (`/api`)
- `/users`, `/users/{userId}` : POST, GET, PUT, DELETE
- `/categories`, `/categories/{catId}` : POST, GET, PUT, DELETE
- `POST /user/{userId}/category/{categoryId}/posts`
- `GET /posts`, `/posts/{id}`, `/posts/search/{keywords}`, `/user/{id}/posts`, `/category/{id}/posts`
- `PUT|DELETE /posts/{id}`
- `POST /post/image/upload/{postId}` (form field `image`), `GET /post/image/{name}`
- `POST /post/{postId}/comments`, `DELETE /comments/{id}`

## Known issues
- `pom.xml` needs two local snapshots (`EmployeeDataMVC`, `FirstJPAProject`) not on Maven Central; remove them or the build fails
- DB password is committed: rotate it
- Passwords stored as plain text; `SecurityConfig` is empty, so Spring's default login (generated password, CSRF on) blocks all calls
- No tests; user images committed in `images/`
