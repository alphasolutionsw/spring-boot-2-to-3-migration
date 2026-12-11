# Spring Boot 2.7 / Java 11 to Spring Boot 3.3 / Java 21: a worked migration

A small customer service (REST + JPA + Spring Security) that shows what actually changes when you move a Spring Boot 2.7 app on Java 11 up to Spring Boot 3.3 on Java 21. It is deliberately small, so every change is easy to spot. The "before" code is kept in the comments next to the "after" code, and the tests prove the migrated version behaves.

Spring Boot 2.7 is out of open-source support, and a lot of libraries now only ship Jakarta EE 9+ builds. Most teams hit the same handful of problems. They are all here.

## What changed

| Area | Spring Boot 2.7 / Java 11 | Spring Boot 3.3 / Java 21 | Where to look |
|---|---|---|---|
| Java baseline | `java.version` 11 | 17 minimum, 21 here | `pom.xml` |
| Parent | `spring-boot-starter-parent` 2.7.18 | 3.3.13 | `pom.xml` |
| JPA annotations | `javax.persistence.*` | `jakarta.persistence.*` | `customer/Customer.java` |
| Bean Validation | `javax.validation.constraints.*` | `jakarta.validation.constraints.*` | `customer/CustomerRequest.java` |
| Servlet API | `javax.servlet.*` | `jakarta.servlet.*` | (anything touching filters) |
| Security config | `extends WebSecurityConfigurerAdapter` | `SecurityFilterChain` bean | `config/SecurityConfig.java` |
| Security DSL | chained `.and()` | lambda DSL | `config/SecurityConfig.java` |
| Request matching | `authorizeRequests()` + `antMatchers()` | `authorizeHttpRequests()` + `requestMatchers()` | `config/SecurityConfig.java` |
| Method security | `@EnableGlobalMethodSecurity` | `@EnableMethodSecurity` | `config/SecurityConfig.java` |
| Hibernate | 5.6 | 6.5 (stricter HQL, new sequence defaults, auto dialect) | `customer/CustomerRepository.java`, `application.yml` |
| Error bodies | custom `ErrorResponse` class | RFC 7807 `ProblemDetail` | `web/ApiExceptionHandler.java` |
| DTOs | getter/setter classes | records | `customer/CustomerRequest.java` |
| Config properties | `@ConstructorBinding` needed | records bind by constructor by default | `config/DemoUsersProperties.java` |

## Migration checklist

Roughly the order I work in on a real codebase:

1. **Get to Spring Boot 2.7.18 first** and fix every deprecation warning. Doing it in two hops is much less painful than jumping from 2.3 or 2.5.
2. **Move to Java 17+** on 2.7 before changing Spring. That separates JDK problems (removed APIs, illegal reflective access, old Lombok or Mockito versions) from framework problems.
3. **Add `spring-boot-properties-migrator`** temporarily. It prints renamed or removed properties at startup.
4. **Bump the parent to 3.x.**
5. **Rewrite `javax.*` imports** for `persistence`, `validation`, `servlet`, `annotation` and `transaction` to `jakarta.*`. Note that `javax.sql`, `javax.crypto` and `javax.net` do *not* move, since they are part of the JDK. OpenRewrite's `UpgradeSpringBoot_3_3` recipe does most of this automatically, and you should still read the diff.
6. **Replace `WebSecurityConfigurerAdapter`** with a `SecurityFilterChain` bean, swap `antMatchers` for `requestMatchers`, and move to the lambda DSL.
7. **Run the app against a copy of production data.** Hibernate 6 is where the surprises are (see below).
8. **Check third-party libraries** for Jakarta-compatible releases: Springfox (replace with springdoc), old JWT/OAuth libs, Flyway/Liquibase versions, anything that registers servlet filters.
9. **Update the Dockerfile and CI** to a Java 21 base image and JDK.
10. **Run the tests, then load test**. Virtual threads (`spring.threads.virtual.enabled=true`) are a one-line change on 3.2+, but measure before you turn them on in production.

## Things that tend to bite

- **Hibernate 6 HQL is stricter.** Queries that were sloppy in Hibernate 5 can fail at startup. Check every `@Query`.
- **`GenerationType.AUTO` / `SEQUENCE` behaves differently.** Sequence names and allocation sizes changed. If you have an existing schema, set the strategy explicitly (this repo uses `IDENTITY`) or confirm the sequences match.
- **Trailing-slash matching is off by default** in Spring 6: `/api/customers/` no longer matches `/api/customers`. Clients that relied on it get 404s.
- **Spring Security 6 secures every dispatch type**, including error dispatches, so `/error` needs an explicit `permitAll()` if you want proper error bodies for anonymous callers.
- **`@ConstructorBinding` moved packages**, and for records or single-constructor classes it is not needed anymore.
- **Actuator, metrics and tracing changed.** Spring Cloud Sleuth is gone, and Micrometer Tracing replaces it.
- **Test slices** such as `@WebMvcTest` now need the Security config you actually use, or `spring-security-test`.

## Running it

You need JDK 21 and Maven.

```bash
mvn test
mvn spring-boot:run
```

Demo users (override the passwords with `DEMO_USERS_USER_PASSWORD` / `DEMO_USERS_ADMIN_PASSWORD`):

```bash
# list active customers (USER or ADMIN)
curl -u user:user-demo-pass http://localhost:8080/api/customers

# create one
curl -u user:user-demo-pass -H 'Content-Type: application/json' \
  -d '{"name":"Ada Lovelace","email":"ada@example.com"}' \
  http://localhost:8080/api/customers

# bad input gets an RFC 7807 problem+json response
curl -i -u user:user-demo-pass -H 'Content-Type: application/json' \
  -d '{"name":"","email":"nope"}' http://localhost:8080/api/customers

# delete (ADMIN only)
curl -X DELETE -u admin:admin-demo-pass http://localhost:8080/api/customers/1
```

A validation failure looks like this:

```json
{
  "type": "https://example.com/problems/validation-failed",
  "title": "Validation failed",
  "status": 400,
  "detail": "Invalid request content.",
  "instance": "/api/customers",
  "errors": { "name": "name is required", "email": "email must be a valid address" }
}
```

## Tests

- `CustomerApiTest`: `@SpringBootTest` + MockMvc. Covers authentication, role checks (`@PreAuthorize`), validation errors, 404 and 409 problem responses.
- `CustomerRepositoryTest`: `@DataJpaTest` against H2. Exercises the Hibernate 6 query and the derived queries.

## Layout

```
src/main/java/dev/alphasolutions/migration
  customer/   entity, repository, service, controller, request/response records
  config/     SecurityConfig (SecurityFilterChain), demo user properties
  web/        ApiExceptionHandler (ProblemDetail)
docs/BEFORE.md   the Spring Boot 2.7 versions of the pieces that changed most
```

## Need this done on your app?

Real codebases are messier than a demo: Lombok, Springfox, custom filters, old Hibernate mappings and a CI pipeline that still builds on Java 8. I do this kind of upgrade for a living, including the tests and the CI changes.

- [Upgrade your Java app to 17 or 21 and Spring Boot 3](https://www.fiverr.com/alphasolutionsw/upgrade-your-java-app-to-17-or-21-and-spring-boot-3) on Fiverr
- [Alpha Solutions on Fiverr](https://www.fiverr.com/alphasolutionsw)

MIT licensed. Use whatever is useful.
