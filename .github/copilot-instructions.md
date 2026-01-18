# Micronaut Hello World - AI Agent Instructions

## Project Overview

This is a **Micronaut 4.10.7** application using:
- **Java 21** (see [build.gradle.kts](../build.gradle.kts#L29-L32))
- **Gradle Kotlin DSL** for build configuration
- **Netty** as the runtime server
- **JUnit 5** for testing with `@MicronautTest` annotation
- **Jackson** for JSON serialization (via micronaut-serde)
- **AOT (Ahead of Time) compilation** with optimizations enabled
- **GraalVM Native Image** support configured

## Build & Run Commands

```bash
# Run application (Netty starts on default port 8080)
./gradlew run

# Run tests
./gradlew test

# Build shadow JAR (executable fat JAR)
./gradlew shadowJar

# Build native image (requires GraalVM)
./gradlew nativeCompile
```

## Project Structure

- `src/main/java/hello/world/` - Main application code
  - `Application.java` - Entry point using `Micronaut.run()`
- `src/main/resources/` - Configuration files
  - `application.properties` - Runtime configuration (app name: `hello-world`)
  - `logback.xml` - Logging configuration
- `micronaut-cli.yml` - Micronaut CLI metadata (features, source language, build tool)

## Micronaut-Specific Patterns

### Dependency Injection
- Use `@Inject` on fields/constructors for DI (see [HelloWorldTest.java](../src/test/java/hello/world/HelloWorldTest.java#L10))
- No Spring annotations - use Micronaut's `jakarta.inject.*` annotations

### Testing
- Always annotate test classes with `@MicronautTest` to bootstrap the application context
- Inject `EmbeddedApplication<?>` to verify application startup (standard pattern)
- HTTP client testing uses `io.micronaut:micronaut-http-client` (already in dependencies)

### Configuration
- Properties file is `application.properties` (not `application.yml`)
- Application name defined by `micronaut.application.name=hello-world`

### AOT Optimizations
The build is configured with aggressive AOT optimizations ([build.gradle.kts](../build.gradle.kts#L37-L47)):
- Precomputed operations, cached environment, optimized class loading
- Netty optimization and Logback XML replacement enabled
- When adding features, ensure they're AOT-compatible

## Adding New Features

### Controllers/Endpoints
```java
@Controller("/api")
public class ExampleController {
    @Get("/hello")
    public String hello() { return "Hello World"; }
}
```

### HTTP Clients
Use `@Client` annotation for declarative HTTP clients (compile-time dependency already included)

### New Dependencies
Add to [build.gradle.kts](../build.gradle.kts) dependencies block:
- Use `annotationProcessor(...)` for compile-time processors (e.g., validation, serde)
- Use `implementation(...)` for runtime dependencies

## Key References

- Micronaut docs: https://docs.micronaut.io/4.10.7/guide/
- Update `micronaut-cli.yml` features list when adding Micronaut modules
- Shadow plugin creates fat JAR at `build/libs/hello-world-0.1-all.jar`
