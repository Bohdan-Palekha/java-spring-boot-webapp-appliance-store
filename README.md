# Appliance Store

> A server-rendered **Spring Boot 3 / Java 17** web application for a home-appliance shop: public catalogue with search and filters, client ordering with staff approval, a role-based back-office, and a layered authentication stack (form login, Google OAuth2/OIDC, stateless JWT, refresh-token REST API).

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot 3.3.4](https://img.shields.io/badge/Spring%20Boot-3.3.4-6DB33F?logo=springboot&logoColor=white)
![Build: Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)
![Database: H2 and PostgreSQL](https://img.shields.io/badge/DB-H2%20%2F%20PostgreSQL-336791?logo=postgresql&logoColor=white)
![Auth: JWT and OAuth2](https://img.shields.io/badge/Auth-JWT%20%2B%20OAuth2-black?logo=jsonwebtokens)

single deployable (layered monolith) · Thymeleaf UI + REST authentication API · relational persistence via Spring Data JPA (H2 in dev, PostgreSQL in prod) · EN/UK localisation · 260+ unit tests.

## Contents

[Features](#features) · [Tech stack](#tech-stack) · [Architecture](#architecture) · [Quick start](#quick-start) · [Configuration](#configuration) · [Security model](#security-model) · [REST API](#rest-api) · [Web routes](#web-routes) · [Data model](#data-model) · [Internationalisation](#internationalisation) · [Testing](#testing) · [Production deployment](#production-deployment) · [Project structure](#project-structure) · [Known limitations and roadmap](#known-limitations-and-roadmap)

---

## Features

**Catalogue (public)**
- Keyword search (name, description, characteristic) plus filters: category (`BIG`/`SMALL`), power type (`AC220`/`AC110`/`ACCUMULATOR`), manufacturer, price range.
- Sorting by name, price or power; pagination (default 12 per page, max 50). Built with JPA `Specification`s.
- Home page with the 8 newest appliances; detail page per appliance.

**Clients**
- Self-registration, login (form or Google), profile with an optional loyalty-card number.
- Place an order (appliance + quantity 1-100). The line total (unit price × quantity) is stored with the order, so later price edits don't change it.
- Track own orders and their status: pending, approved or rejected.
- Password reset by e-mail (single-use link valid for 1 hour).

**Staff and administrators**
- *Employees and admins:* create/edit appliances and manufacturers, work the order queue (approve or reject - a final decision that records the processing employee), dashboard counters, read-only employee list.
- *Admins only:* delete appliances and manufacturers (a manufacturer that still has appliances cannot be deleted), create/edit/delete clients, create/delete employees, change departments, search all users.
- Department `ADMIN` grants the admin role. Deleting or demoting the **last admin** through the employee screens is blocked.

**Platform**
- Authentication: BCrypt (strength 12), JWT access tokens (HttpOnly cookie or `Bearer` header), persisted refresh tokens, Google OAuth2/OIDC.
- Authorisation: URL rules plus `@PreAuthorize` on controllers *and* services (defence in depth).
- Bean Validation with localised messages and a custom `@UniqueEmail` constraint.
- AOP logging (service timings, slow-call warnings above 500 ms, authentication attempts), custom 400/403/404/409/500 pages, Actuator on the classpath.

## Tech stack

| Layer | Technology |
|---|---|
| Language / build | Java 17, Maven (wrapper pinned to Maven 3.6.3) |
| Framework | Spring Boot 3.3.4: Spring MVC, Spring Security 6, Spring Data JPA (Hibernate), Bean Validation, AOP, Actuator, Mail |
| View | Thymeleaf + `thymeleaf-extras-springsecurity6`; Bootstrap 5.3.2 and Bootstrap Icons 1.11.3 (loaded from jsDelivr CDN) |
| Authentication | Form login, Google OAuth2/OIDC (`spring-boot-starter-oauth2-client`), JWT with jjwt 0.12.6, BCrypt |
| Persistence | H2 in-memory (dev/test, PostgreSQL mode), PostgreSQL driver (prod), HikariCP |
| Utilities | Lombok, ModelMapper 3.2.0 (bean configured with strict matching), Spring DevTools |
| Testing | JUnit 5, Mockito, AssertJ (`spring-boot-starter-test`), `spring-security-test` |

## Architecture

```mermaid
flowchart LR
    B["Browser<br/>(Thymeleaf UI)"]
    C["API client"]
    G["Google OAuth2 / OIDC"]
    subgraph APP["Spring Boot application"]
        direction LR
        S["Security filter chain<br/>JwtAuthFilter, CSRF, URL rules"]
        K["Controllers<br/>MVC + /api/auth"]
        V["Services<br/>@Transactional, @PreAuthorize"]
        R["Spring Data JPA<br/>repositories"]
        S --> K --> V --> R
    end
    B -->|"JWT_TOKEN cookie"| S
    C -->|"Bearer JWT"| S
    S <-->|"OAuth2 login"| G
    R --> D[("H2 (dev) / PostgreSQL (prod)")]
    V -->|"password reset"| M["SMTP server"]
```

**Request flow:** `JwtAuthFilter` authenticates the request from the `JWT_TOKEN` cookie or an `Authorization: Bearer` header → URL rules in `SecurityConfig` → controller (`@PreAuthorize`) → service (`@Transactional`, `@PreAuthorize`) → repository.

**Design notes**
- Layers: thin controllers → service interfaces with `impl` classes → Spring Data repositories. DTOs are used for form input; entities are rendered by the templates.
- `spring.jpa.open-in-view=false`; `@EntityGraph` / `JOIN FETCH` queries avoid lazy-loading and N+1 problems; sort fields coming from request parameters are whitelisted.
- `User` uses single-table inheritance (`Client`, `Employee`). Roles are **derived**, not stored (see [Security model](#security-model)).
- Domain exceptions extend `AppException` (carry an i18n message key) and are mapped by `GlobalExceptionHandler` to the 404 / 409 / 403 / 400 / 500 error pages.
- The domain model (`Appliance`, `Manufacturer`, `Client`, `Employee`, `Orders`, `OrderRow`, `Category`, `PowerType`) follows the EPAM Autocode "appliance store" assessment, hence the `com.epam.rd.autocode.assessment.appliances` package.

## Quick start

**Prerequisites:** JDK 17 and Git. Maven is **not** required (the wrapper is included). PostgreSQL is only needed for the `prod` profile.

```bash
git clone https://github.com/Bohdan-Palekha/java-spring-boot-webapp-appliance-store.git
cd java-spring-boot-webapp-appliance-store
```

A profile must always be activated (the base `application.yml` defines no datasource). The base config also references mail and Google OAuth variables without defaults, so set them; dummy values are fine unless you use password-reset e-mails or Google sign-in.

**Linux / macOS**

```bash
export SPRING_PROFILES_ACTIVE=dev
export MAIL_HOST=localhost MAIL_USER=dummy MAIL_PASS=dummy
export CLIENT_ID=dummy CLIENT_SECRET=dummy
./mvnw spring-boot:run
```

**Windows (PowerShell)**

```powershell
$env:SPRING_PROFILES_ACTIVE = "dev"
$env:MAIL_HOST = "localhost"; $env:MAIL_USER = "dummy"; $env:MAIL_PASS = "dummy"
$env:CLIENT_ID = "dummy"; $env:CLIENT_SECRET = "dummy"
.\mvnw.cmd spring-boot:run
```

> If `./mvnw` is not executable on your system, run `chmod +x mvnw` or use `sh mvnw spring-boot:run`.

Then open **<http://localhost:8080>**. The log prints `Appliance Store started` with the active profile.

| What | Where (dev profile) |
|---|---|
| Application | `http://localhost:8080` |
| H2 console (requires an `ADMIN` login first) | `http://localhost:8080/h2-console`: JDBC URL `jdbc:h2:mem:appliancedb;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE;MODE=PostgreSQL`, user `sa`, empty password |
| Health | `http://localhost:8080/actuator/health` (requires authentication) |

**Seed data (dev only).** `src/main/resources/data.sql` is loaded on every start into a fresh in-memory database: 7 manufacturers, 10 appliances, 3 orders and four users:

| Email | Type | Role |
|---|---|---|
| `admin@store.com` | Employee, department `ADMIN` | ADMIN (+ EMPLOYEE) |
| `jane@store.com` | Employee, department `Sales` | EMPLOYEE |
| `oleksiy@example.com`, `iryna@example.com` | Client | CLIENT |

Passwords are stored as BCrypt hashes and no plaintext credentials are documented in the repository. To log in as a seeded user, replace its hash in `data.sql` with your own, e.g.:

```bash
htpasswd -bnBC 12 "" 'YourPassw0rd!' | tr -d ':\n' | sed 's/^\$2y/$2a/'
```

Alternatively register a new client at `/register`.

**Build and test**

```bash
./mvnw test                 # unit tests, no environment variables needed
./mvnw clean package        # builds target/appliances-1.0.0.jar
```

## Configuration

**Profiles** (activate with `SPRING_PROFILES_ACTIVE`, or `-Dspring-boot.run.profiles=...` when using the Maven plugin)

| Profile | Database | Schema and data | Notable settings |
|---|---|---|---|
| `dev` | H2 in-memory, `jdbc:h2:mem:appliancedb` (PostgreSQL mode) | `create-drop`; `data.sql` runs on every start, after Hibernate has created the schema | H2 console on, Thymeleaf cache off, DEBUG logging for the app and Spring Security, mail health check off |
| `prod` | PostgreSQL from `DB_*` variables; HikariCP 20 max / 5 min idle | `validate` with SQL init disabled: **the schema must already exist and there is no seed data** | Configurable `PORT`, optional TLS (`SSL_*`), root log level WARN (app INFO) |

Common to all profiles (`application.yml`): port 8080, `open-in-view=false`, UTF-8 message bundles without fallback to the system locale, error responses without stack traces, exception details or messages, whitelabel error page disabled.

**Environment variables**

| Variable | Profile | Default | Purpose |
|---|---|---|---|
| `SPRING_PROFILES_ACTIVE` | all | none | `dev` or `prod` |
| `JWT_SECRET` | all | `dev-secret-key-replace-in-production!!` | HMAC key used to sign JWTs, **at least 32 bytes**. The default is a development fallback: always override it in production |
| `MAIL_HOST`, `MAIL_USER`, `MAIL_PASS` | all | none | SMTP server and credentials (password-reset e-mails) |
| `MAIL_PORT` | all | `587` | SMTP port (SMTP auth and STARTTLS are enabled) |
| `CLIENT_ID`, `CLIENT_SECRET` | all | none | Google OAuth2 client. The YAML placeholders are `${CLIENT-ID}` / `${CLIENT-SECRET}`; Spring also resolves the underscore form, which POSIX shells can export |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | prod | `localhost`, `5432`, `appliancedb` | PostgreSQL location |
| `DB_USERNAME`, `DB_PASSWORD` | prod | none | PostgreSQL credentials |
| `PORT` | prod | `8080` | Server port |
| `SSL_ENABLED` | prod | `false` | Enable TLS in the embedded server |
| `SSL_KEYSTORE`, `SSL_KEYSTORE_PASSWORD`, `SSL_KEY_ALIAS` | prod | `classpath:keystore.p12`, `changeit`, `appliance` | PKCS12 keystore settings |

**JWT properties** (`application.yml`; override with the usual Spring mechanisms, e.g. the env var `APP_JWT_EXPIRATION_MS`)

| Property | Default | Meaning |
|---|---|---|
| `app.jwt.secret` | `${JWT_SECRET:...}` | Signing key. 32+ bytes required; longer keys automatically select HS384 / HS512 |
| `app.jwt.expiration-ms` | `900000` (15 min) | Access-token lifetime, also the web-login lifetime (cookie max-age) |
| `app.jwt.refresh-expiration-ms` | `604800000` (7 days) | Refresh-token lifetime |

**Google sign-in setup**
1. In Google Cloud Console create an *OAuth client ID* of type *Web application*.
2. Add the authorised redirect URI `http://localhost:8080/login/oauth2/code/google` (and your public URL for production).
3. Export `CLIENT_ID` / `CLIENT_SECRET`. Requested scopes: `openid`, `profile`, `email`.

## Security model

### Authentication

| Flow | Behaviour |
|---|---|
| Form login | `POST /login` with `email` and `password`. On success a JWT access token is stored in the `JWT_TOKEN` cookie (HttpOnly, path `/`, max-age = token lifetime) and the user is redirected to `/dashboard`. Failures redirect to `/login?error=true` and are counted per e-mail in `login_attempts`. |
| Registration | `POST /register` creates a `CLIENT`, sets the JWT cookie and redirects to `/profile`. |
| Google sign-in | Starts at `/oauth2/authorization/google`. The first login auto-creates a `CLIENT` (random password, name from Google); the JWT cookie is then set and the user lands on `/dashboard`. |
| REST API | `POST /api/auth/login` returns an access and a refresh token; send `Authorization: Bearer <accessToken>`. See [REST API](#rest-api). |
| Logout (web) | `POST /logout` (CSRF token required) clears the cookie and redirects to `/login?logout=true`. |

**Per request**, `JwtAuthFilter` reads the token from the `JWT_TOKEN` cookie or the `Authorization: Bearer` header, accepts only tokens whose `type` claim is `access`, and **reloads the user from the database**, so role changes and deletions take effect immediately. An invalid or expired token clears the cookie and the request continues unauthenticated.

JWTs carry `sub` (e-mail), `type` (`access` / `refresh`), `iat` and `exp`, and are HMAC-signed with `JWT_SECRET`. Web logins last as long as the access token (15 minutes by default); there is no sliding renewal, and refresh tokens are only used through the REST API.

### Roles (derived, not stored)

| Account | Granted authorities |
|---|---|
| Client (including Google sign-ins) | `ROLE_CLIENT` |
| Employee, department other than `ADMIN` | `ROLE_EMPLOYEE` |
| Employee, department `ADMIN` (case-insensitive) | `ROLE_ADMIN` and `ROLE_EMPLOYEE` |

### Authorisation matrix

| Area | Anonymous | Client | Employee | Admin |
|---|:---:|:---:|:---:|:---:|
| Home, catalogue, appliance details | ✔ | ✔ | ✔ | ✔ |
| Dashboard | – | ✔ | ✔ | ✔ |
| Place orders, own orders, profile / loyalty card | – | ✔ | – | – |
| Create / edit appliances and manufacturers | – | – | ✔ | ✔ |
| Order queue: view, approve, reject | – | – | ✔ | ✔ |
| View employee list | – | – | ✔ | ✔ |
| Delete appliances and manufacturers | – | – | – | ✔ |
| Manage clients and employees, change departments, search users | – | – | – | ✔ |
| H2 console (dev profile only) | – | – | – | ✔ |

Public (permit-all) paths: `/`, `/appliances/**`, `/register`, `/login`, `/logout`, `/forgot-password`, `/reset-password`, `/css/**`, `/js/**`, `/images/**`, `/webjars/**`, `/access-denied`, `/api/auth/**`. Everything else, including `/actuator/**`, requires authentication. The navigation menu shows *Manufacturers* and *Users* to admins only, although the manufacturer pages are authorised for employees as well.

Rules are enforced twice: URL rules in `SecurityConfig` and `@PreAuthorize` on controllers and on service methods. For example, changing a department is blocked for non-admins at the service layer.

### Protections in place

- **Passwords:** BCrypt (strength 12). Policy on registration and admin-created accounts: 8-72 characters with a lowercase letter, an uppercase letter, a digit and one of `@#$%^&+=!`.
- **Tokens:** HttpOnly cookie; no server-side authentication session (stateless); refresh tokens stored in the database and revocable.
- **CSRF:** enabled for all browser forms (Thymeleaf adds the token); disabled only for `/api/**` and `/h2-console/**`.
- **Password reset:** random UUID token, valid 1 hour, single-use, and the response never reveals whether an e-mail is registered.
- **Login errors:** a single generic message for unknown e-mail and wrong password.
- **Object-level access:** clients can only open their own orders.
- **Input hardening:** `sortBy` values are whitelisted; queries go through JPA (parameterised); H2 console is dev-only and admin-only; frames are limited to same-origin.
- **Admin safety:** deleting an employee or changing a department is rejected if it would remove the last admin.

## REST API

The REST surface is the authentication API; all other pages are server-rendered HTML.

| Method | Path | Request body | Success response |
|---|---|---|---|
| `POST` | `/api/auth/login` | `{"email": "...", "password": "..."}` | `200` `{"accessToken": "...", "refreshToken": "...", "tokenType": "Bearer"}` |
| `POST` | `/api/auth/refresh` | `{"refreshToken": "..."}` | `200` `{"accessToken": "...", "tokenType": "Bearer"}` |
| `POST` | `/api/auth/logout` | `{"refreshToken": "..."}` | `200` `{"message": "Logged out successfully"}` |

- Access token: 15 minutes by default. Refresh token: 7 days by default, stored in `refresh_tokens`, **one active refresh token per user** (a new login replaces the previous one). Refreshing does not rotate the refresh token. Logging out revokes the refresh token; already issued access tokens stay valid until they expire.
- CSRF protection is off for `/api/**` (Bearer authentication). Any other path under `/api/**` requires authentication, but no other REST resources exist yet.
- Failures (bad credentials, invalid or expired refresh token) are not yet mapped to JSON `401` responses; they propagate to the global MVC exception handler.

```bash
# 1. Obtain tokens
curl -s -X POST http://localhost:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"YourPassw0rd!"}'

# 2. Call a protected endpoint with the access token (returns that user's HTML dashboard)
curl -s http://localhost:8080/dashboard -H "Authorization: Bearer $ACCESS_TOKEN"

# 3. Get a new access token
curl -s -X POST http://localhost:8080/api/auth/refresh \
  -H 'Content-Type: application/json' -d "{\"refreshToken\":\"$REFRESH_TOKEN\"}"

# 4. Revoke the refresh token
curl -s -X POST http://localhost:8080/api/auth/logout \
  -H 'Content-Type: application/json' -d "{\"refreshToken\":\"$REFRESH_TOKEN\"}"
```

## Web routes

<details>
<summary>Show all routes</summary>

| Access | Route | Purpose |
|---|---|---|
| Public | `GET /` | Home page (8 newest appliances) |
| Public | `GET /appliances` | Catalogue. Params: `keyword`, `category`, `powerType`, `manufacturerId`, `minPrice`, `maxPrice`, `sortBy` (`name`, `price`, `power`), `sortDir` (`asc`, `desc`), `page` (0-based), `size` (default 12, max 50) |
| Public | `GET /appliances/{id}` | Appliance details |
| Public | `GET /login`, `GET` + `POST /register`, `POST /logout` | Authentication pages |
| Public | `GET` + `POST /forgot-password`, `GET` + `POST /reset-password` | Password reset (the e-mailed link carries `?token=`) |
| Public | `GET /oauth2/authorization/google` | Start Google sign-in |
| Public | any page with `?lang=en` or `?lang=uk` | Switch language |
| Authenticated | `GET /dashboard` | Role-specific dashboard |
| Client | `GET /orders`, `GET /orders/{id}` | Own orders and order details |
| Client | `GET /orders/place` (optional `applianceId`), `POST /orders/place` | Place an order |
| Client | `GET /profile`, `POST /profile/card` | Profile, update loyalty card |
| Admin, Employee | `GET /admin/appliances` (`page`, `size` default 20, `sortBy` = `id`, `name`, `price` or `category`, `sortDir`), `GET /admin/appliances/new`, `GET /admin/appliances/{id}/edit`, `POST /admin/appliances`, `POST /admin/appliances/{id}` | Appliance list, create, update |
| Admin, Employee | `/admin/manufacturers`, same route pattern as appliances | Manufacturers |
| Admin, Employee | `GET /admin/orders` (optional `approved=true` or `approved=false`), `GET /admin/orders/{id}`, `POST /admin/orders/{id}/approve`, `POST /admin/orders/{id}/reject` | Order queue and decisions |
| Admin, Employee | `GET /admin/users/employees` | Employee list |
| Admin | `POST /admin/appliances/{id}/delete`, `POST /admin/manufacturers/{id}/delete` | Deletions |
| Admin | `GET /admin/users` (optional `keyword`) | Search all users |
| Admin | `GET /admin/users/clients`, `/clients/new`, `/clients/{id}/edit`, `POST /admin/users/clients`, `POST /admin/users/clients/{id}`, `POST /admin/users/clients/{id}/delete` | Client management |
| Admin | `GET /admin/users/employees/new`, `POST /admin/users/employees`, `POST /admin/users/{id}/department`, `POST /admin/users/employees/{id}/delete` | Employee management |
| API | `POST /api/auth/login`, `/refresh`, `/logout` | See [REST API](#rest-api) |
| Ops | `GET /actuator/health` (any authenticated user), `/h2-console` (dev profile, Admin) | Health, database console |

</details>

## Data model

```mermaid
erDiagram
    MANUFACTURERS ||--o{ APPLIANCES : "makes"
    APPLIANCES ||--o{ ORDER_ROWS : "appears in"
    ORDERS ||--|{ ORDER_ROWS : "contains"
    USERS ||--o{ ORDERS : "places (client)"
    USERS |o--o{ ORDERS : "processes (employee)"
    USERS ||--o{ REFRESH_TOKENS : "owns"
    USERS ||--o{ PASSWORD_RESET_TOKENS : "requests"

    USERS {
        bigint id PK
        string user_type "CLIENT or EMPLOYEE"
        string name
        string email UK
        string password "BCrypt hash"
        string card "clients only"
        string department "employees only, ADMIN = administrator"
    }
    MANUFACTURERS {
        bigint id PK
        string name UK
    }
    APPLIANCES {
        bigint id PK
        string name
        string category "BIG or SMALL"
        string model
        bigint manufacturer_id FK
        string power_type "AC220, AC110 or ACCUMULATOR"
        string characteristic
        string description
        int power "watts"
        decimal price
    }
    ORDERS {
        bigint id PK
        boolean approved "null pending, true approved, false rejected"
        bigint client_id FK
        bigint employee_id FK "set when processed"
    }
    ORDER_ROWS {
        bigint id PK
        bigint orders_id FK
        bigint appliance_id FK
        decimal amount "line total"
        bigint number "quantity"
    }
    REFRESH_TOKENS {
        bigint id PK
        string token UK
        bigint user_id FK
        timestamp expires_at
        boolean revoked
    }
    PASSWORD_RESET_TOKENS {
        bigint id PK
        string token UK
        bigint user_id FK
        timestamp expires_at
        boolean used
    }
    LOGIN_ATTEMPTS {
        bigint id PK
        string email UK
        int fail_count
        timestamp last_fail
        timestamp locked_until
    }
```

- `Client` and `Employee` share the `users` table (single-table inheritance, discriminator `user_type`).
- Order status is derived from `orders.approved`: `NULL` pending, `TRUE` approved, `FALSE` rejected. A decision can be made only once.
- `order_rows.amount` stores the line total (unit price × quantity) at order time. Enums are stored as strings.
- `login_attempts` is keyed by e-mail and has no foreign key.

**Validation rules**

| Input | Rules |
|---|---|
| Appliance | name 2-200 characters; category, power type and manufacturer required; model up to 100; characteristic up to 500; description up to 2000; power 1-100000 W; price at least 0.01 with at most 8 integer and 2 fraction digits |
| Order | appliance required; quantity 1-100 |
| Manufacturer | name 2-100 characters, unique |
| Registration / admin-created user | name 2-100; valid e-mail, unique (compared in lower case); password policy as in [Protections in place](#protections-in-place); confirmation must match |
| Client edit (admin) | name 2-100; valid e-mail |

## Internationalisation

- English (default) and Ukrainian: `messages.properties` and `messages_uk.properties`. Switch with `?lang=en` / `?lang=uk` or the EN/UK buttons in the navbar; the choice is kept in the session (`SessionLocaleResolver`).
- Validation and error messages come from the same bundles.
- Prices are stored in USD. The English UI shows `$`; the Ukrainian UI shows `₴` converted at a **fixed rate of 40 UAH per USD** (`PriceHelper`), not a live exchange rate.
- To add a language, create `messages_xx.properties` (UTF-8) and add a switch link in `templates/layout.html`.

## Testing

```bash
./mvnw test                                # all tests
./mvnw -Dtest=UserServiceImplTest test     # a single class
```

- 27 test classes with 260+ test methods (JUnit 5, Mockito, AssertJ). They are **plain unit tests**: no Spring context, no database, no environment variables.
- Covered: all MVC controllers and the JWT API controller; the appliance, manufacturer, order, user, login-attempt, password-reset and refresh-token services; the entities (reflection-based structure checks driven by CSV fixtures in `src/test/resources`).
- Not covered yet: the security filter chain (`JwtAuthFilter`, `JwtUtil`, `SecurityConfig`), OAuth2 handlers, `GlobalExceptionHandler`, JPA specifications and repository queries, and the templates.

## Production deployment

1. **Database.** Create a PostgreSQL role and database:
   ```sql
   CREATE ROLE appliance LOGIN PASSWORD '<strong-password>';
   CREATE DATABASE appliancedb OWNER appliance;
   ```
2. **Schema.** The `prod` profile only *validates* the schema and no migration tool is bundled. Create the tables once, for example by starting the application a single time with `SPRING_JPA_HIBERNATE_DDL_AUTO=update` against the empty database, then restart without that override. (Flyway or Liquibase is the better long-term choice.)
3. **First administrator.** There is no seed data in `prod`. Insert an employee whose department is `ADMIN`, using a lower-case e-mail and a BCrypt hash (see the `htpasswd` example in [Quick start](#quick-start)):
   ```sql
   INSERT INTO users (user_type, name, email, password, department)
   VALUES ('EMPLOYEE', 'Administrator', 'admin@your-domain.com', '<BCRYPT_HASH>', 'ADMIN');
   ```
4. **Environment and run.**
   ```bash
   ./mvnw clean package
   export SPRING_PROFILES_ACTIVE=prod
   export DB_HOST=localhost DB_NAME=appliancedb DB_USERNAME=appliance DB_PASSWORD='<strong-password>'
   export JWT_SECRET="$(openssl rand -base64 48)"        # keep it stable across restarts and instances
   export MAIL_HOST=smtp.example.com MAIL_USER='<user>' MAIL_PASS='<password>'
   export CLIENT_ID='<google-client-id>' CLIENT_SECRET='<google-client-secret>'
   java -jar target/appliances-1.0.0.jar
   ```
5. **HTTPS and proxies.** Either terminate TLS at a reverse proxy (recommended) and set `SERVER_FORWARD_HEADERS_STRATEGY=framework` so generated links and the OAuth2 redirect use the public scheme and host, or enable TLS in the embedded server with `SSL_ENABLED=true` plus the `SSL_*` variables. Register the public redirect URI `https://<host>/login/oauth2/code/google` in Google Cloud Console.
6. **Scaling out.** Authentication is stateless, but the servlet session still holds the CSRF token, flash messages, the selected language and the OAuth2 login handshake. Use sticky sessions (or a shared session store) when running several instances, and give all instances the same `JWT_SECRET`.
7. **Health checks.** `/actuator/health` requires authentication, so unauthenticated probes will not get a plain `UP`. Outside `dev` the mail health indicator is active as well.

## Project structure

```
.
├── pom.xml                         Spring Boot 3.3.4 parent, Java 17
├── mvnw, mvnw.cmd, .mvn/           Maven wrapper (Maven 3.6.3)
├── ScriptFilesCombineIntoOne.py    helper: concatenates the repository's readable files into combined_context.md
└── src
    ├── main
    │   ├── java/com/epam/rd/autocode/assessment/appliances
    │   │   ├── ApplianceStoreSpringApplication.java
    │   │   ├── aspect/          LoggingAspect (service timings, auth attempt logging)
    │   │   ├── config/          SecurityConfig, I18nConfig, PasswordEncoderConfig, ModelMapperConfig, LoginAttemptFailureHandler
    │   │   ├── controller/      home, catalogue, auth, orders, profile, password reset
    │   │   │   ├── admin/       appliances, manufacturers, orders, users
    │   │   │   └── api/         JwtController (/api/auth)
    │   │   ├── dto/             form DTOs with validation annotations
    │   │   ├── exception/       AppException hierarchy, GlobalExceptionHandler
    │   │   ├── model/           JPA entities and enums
    │   │   ├── repository/      Spring Data JPA repositories
    │   │   ├── security/        UserDetailsService, login handlers, jwt/ (filter, util), oauth2/
    │   │   ├── service/         service interfaces, login-attempt / password-reset / refresh-token services
    │   │   │   └── impl/        appliance, manufacturer, order and user services
    │   │   ├── specification/   ApplianceSpecification (dynamic catalogue filters)
    │   │   ├── util/            PriceHelper (currency display)
    │   │   └── validation/      @UniqueEmail and its validator
    │   └── resources
    │       ├── application.yml, application-dev.yml, application-prod.yml
    │       ├── data.sql                          dev seed data
    │       ├── messages.properties, messages_uk.properties
    │       └── templates/                        Thymeleaf: layout, auth/, appliances/, orders/, profile/, admin/, error/
    └── test
        ├── java/.../appliances/{controller,model,service}
        └── resources                             test application.yml, CSV fixtures
```
