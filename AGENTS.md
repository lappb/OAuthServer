# AGENTS.md

## Cursor Cloud specific instructions

### What this project is
Single Spring Boot app (`AuthServer`) that bundles an OAuth2 **authorization server**, a **resource server**, and a **Thymeleaf web UI** into one process. It is a demo for the blog linked in `README.md`. There is no database or external service — users, OAuth clients, and tokens are all in-memory.

### Runtime requirement (non-obvious)
This targets **Java 8** (`<java.version>1.8</java.version>`) with Spring Boot 2.0.5 / Spring Cloud Finchley. It does **not** build/run on the VM's default Java 21. Temurin JDK 8 is installed at `/usr/lib/jvm/temurin-8-jdk-amd64`, set as the default `java`/`javac` via `update-alternatives`, and `JAVA_HOME` is exported in `~/.bashrc`. If a shell reports Java 21, run `export JAVA_HOME=/usr/lib/jvm/temurin-8-jdk-amd64` before using Maven.

### Build / test / run (all from repo root)
- Build + test: `./mvnw clean package`
- Tests only: `./mvnw test` (single test: `WebSecurityConfigurationTests.contextLoads`)
- Run (dev): `./mvnw spring-boot:run` — serves on **port 8080** (no `server.port` override; `application.properties` is empty). `application1.yml` is not loaded (wrong filename).

### In-memory credentials (from source, for end-to-end testing)
- OAuth client: `cliente` / `password` (grant types: password, authorization_code, refresh_token, implicit; scopes read/write).
- Users: `user` / `secret` (ROLE_USER), `admin` / `secret` (ROLE_ADMIN).
- REST: `/publica` (public), `/privada` (ROLE_USER), `/admin` (ROLE_ADMIN). Web: `/`, `/login`, `/webpublico`, `/webprivado`, `/webadmin`.
- Get a token: `curl -u cliente:password -X POST localhost:8080/oauth/token -d "grant_type=password&username=user&password=secret"` then call `/privada` with `Authorization: Bearer <token>`.
