# continuum-feature-template v0.0.2

Built against `continuumPlatformVersion=0.0.23`.

Moves the template to Java 25, Gradle 9.9.4 and platform 0.0.23, and fixes the Java example node for the new `NodeData` constructor.

## Highlights

- CONTNM-203: **`HelloJavaNodeModel` passes the full 18-argument `NodeData` constructor.** Platform 0.0.23 added `iterationCount` and `maxIterations` (after `nodeProgress`) and `collapsed` (last, after `retryOptions`), so the old 15-argument call no longer compiled. The three new values are `null`.

## Build and runtime

- CONTNM-203: Gradle wrapper 9.9.4, JDK 25 required; Kotlin 2.4 and Spring Boot 4.2.0 come from the platform Gradle plugin.
- CONTNM-203: The three CI workflows (`ci.yml`, `generic-module-builder.yml`, `on-release.yml`) set up JDK 25.
- CONTNM-203: `settings.gradle.kts` reads `continuumPlatformVersion` with `providers.gradleProperty(...)`, which removes a Gradle 10 deprecation warning.
- CONTNM-203: The worker image is built on `eclipse-temurin:25-jre`.

## Local stack (`docker/docker-compose.yml`)

- CONTNM-203: Image tags: platform services `0.0.23`, workbench `0.0.16`, feature-base `0.0.10`, feature-cheminformatics `0.0.8`. These images must be published before the quickstart stack starts.
- CONTNM-203: The api-server and credentials-server healthchecks no longer use `curl` (the Java 25 JRE image has none). They call `/actuator/health` through a bash `/dev/tcp` probe.

## Upgrade notes

- Build with JDK 25.
- **Java nodes copied from this template:** a positional `new ContinuumWorkflowModel.NodeData(...)` call must now pass 18 arguments (see `HelloJavaNodeModel.java`). Kotlin nodes that use named or default arguments are unaffected.
- A javac warning `unknown enum constant RequiredMode.NOT_REQUIRED` appears when compiling the Java module. It is harmless; silencing it needs a pinned `swagger-annotations` dependency, which the template does not add.
