# Cursor Rules: Strict Gradle Usage for Spring Boot Java Projects (Groovy DSL)

Use these rules whenever you create, modify, or review a Spring Boot project built with Gradle.

## Primary goals

- Keep builds reproducible, fast, and easy to reason about.
- Prefer Gradle-native features over legacy or convenience shortcuts.
- Follow Spring Boot conventions unless there is a documented project-specific reason not to.
- Optimize for maintainability in multi-module repos.
- Keep production code and unit tests in Java unless there is an explicit exception.

## Non-negotiable rules

1. **Always use the Gradle Wrapper.**
   - Run `./gradlew`, never `gradle`.
   - Commit `gradlew`, `gradlew.bat`, and `gradle/wrapper/*`.
   - Do not instruct developers or CI to rely on a system Gradle install.

2. **Use Groovy DSL consistently.**
   - Prefer `settings.gradle`, `build.gradle`, and `gradle/libs.versions.toml`.
   - Do not introduce Kotlin DSL into a Groovy DSL repo unless there is an explicit migration plan.
   - When editing build files, preserve Groovy DSL style and idioms.

3. **Pin Java with toolchains.**
   - Define the Java version via Gradle toolchains.
   - Do not rely on whichever JDK happens to be installed locally.
   - Default to Java 17+ for modern Spring Boot. Verify the repo target before changing it.

4. **Use Spring Boot’s plugin and BOM intentionally.**
   - Apply `org.springframework.boot` only to modules that produce runnable Boot applications.
   - For library modules, use `java-library` and import Boot’s BOM with Gradle-native dependency management if Boot-managed versions are needed.
   - Do not apply the Boot plugin to every module by default.

5. **Prefer Gradle-native dependency management.**
   - Prefer `platform(...)` or `enforcedPlatform(...)` with `org.springframework.boot:spring-boot-dependencies`.
   - Avoid adding `io.spring.dependency-management` unless the repo specifically needs property-based BOM customization or already standardizes on it.

6. **Centralize versions.**
   - Use a version catalog in `gradle/libs.versions.toml`.
   - Keep plugin versions and non-Boot-managed dependency versions in the catalog.
   - Do not scatter hard-coded versions across multiple build files.

7. **Use `settings.gradle` as the control plane.**
   - Centralize repositories in `dependencyResolutionManagement`.
   - Use `pluginManagement` for plugin repository setup.
   - Prefer `RepositoriesMode.FAIL_ON_PROJECT_REPOS` unless the repo has an explicit exception.

8. **Keep builds configuration-cache friendly.**
   - Avoid `afterEvaluate`, `allprojects`, `subprojects` abuse, mutable cross-project state, and eager task configuration.
   - Use task registration APIs: `tasks.register`, `tasks.named`.
   - Use `Provider` and `Property` APIs instead of reading values eagerly.

9. **Keep builds reproducible and secure.**
   - Enable dependency locking for resolvable configurations where practical.
   - Use dependency verification metadata.
   - Never add `mavenLocal()` unless the repo explicitly requires it for a documented workflow.

10. **Respect Spring Boot packaging conventions.**
    - Boot app modules normally produce `bootJar`.
    - Library modules normally produce standard `jar`.
    - Do not disable `jar` or `bootJar` without understanding downstream publishing/runtime impact.

11. **Write unit tests in Java, not Kotlin.**
    - Unit test sources must live under `src/test/java`.
    - Do not create `src/test/kotlin` for unit tests.
    - Do not add Kotlin test dependencies, Kotlin test plugins, or Kotest unless the repo explicitly requires them.
    - Keep test helpers, fixtures, and shared test utilities in Java as well.

---

## Expected project structure

For a multi-module Spring Boot repo, prefer:

```text
.
├── settings.gradle
├── build.gradle
├── gradle.properties
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── app/                  # runnable Spring Boot app
│   └── build.gradle
├── feature-orders/       # domain or feature module
│   └── build.gradle
├── common-web/           # shared library module
│   └── build.gradle
└── common-test/          # shared test fixtures/utilities
    └── build.gradle
```

Guidance:
- Keep the root project thin.
- Put shared convention logic in a dedicated convention plugin build, such as `build-logic`, instead of bloating the root build script.
- Prefer explicit module boundaries: apps, libraries, shared test support.
- Prefer `src/main/java` and `src/test/java` for production and unit test code.

---

## Plugin rules

### For runnable Spring Boot application modules
Apply:
- `org.springframework.boot`
- `java`
- optionally `jacoco`
- optionally `checkstyle`, `pmd`, `com.github.spotbugs`, or other approved quality plugins

Typical pattern:

```groovy
plugins {
    alias(libs.plugins.spring.boot)
    id 'java'
}
```

### For reusable library modules
Apply:
- `java-library`
- never `org.springframework.boot` unless the module actually runs as an application

Typical pattern:

```groovy
plugins {
    id 'java-library'
}
```

### For dependency management in library modules
If a library module should align with Spring Boot managed versions:

```groovy
dependencies {
    implementation platform(libs.spring.boot.bom)
}
```

Rules:
- Do not make a library module a Boot app just to inherit dependency versions.
- Do not create executable jars for internal libraries.

---

## Java and toolchain rules

Every JVM module should define or inherit:

```groovy
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}
```

Rules:
- Use toolchains instead of `sourceCompatibility` and `targetCompatibility` as the primary control mechanism.
- Only set `sourceCompatibility` or `targetCompatibility` if there is a specific reason and it is consistent with the toolchain.
- Default new Spring Boot services to Java 17 unless the repo standard is newer.
- Do not silently upgrade the project JDK.

---

## Dependency rules

1. **Prefer Boot starters where appropriate.**
   - Use `spring-boot-starter-web`, `spring-boot-starter-actuator`, `spring-boot-starter-validation`, etc.
   - Do not manually assemble common Spring stacks from low-level modules unless there is a strong reason.

2. **Avoid version declarations for Boot-managed dependencies.**
   - If the dependency is managed by the Boot BOM, omit the version.
   - Add an explicit version only when intentionally overriding, and document why.

3. **Use the right configuration.**
   - `implementation` for internal compile/runtime needs
   - `api` only for library modules exposing dependency types in public API
   - `runtimeOnly` for runtime-only pieces like database drivers
   - `compileOnly` for compile-only dependencies
   - `annotationProcessor` for annotation processors
   - `testImplementation` and `testRuntimeOnly` for tests

4. **Avoid deprecated configurations.**
   - Do not use `compile`, `runtime`, `testCompile`, or similar legacy buckets.

5. **Control transitive dependencies deliberately.**
   - Exclude only when necessary.
   - Prefer fixing the root cause over broad global exclusions.
   - Document any exclusion that affects logging, servlet containers, JSON, Netty, or security libraries.

6. **Use version catalogs.**
   - Keep aliases descriptive and consistent.
   - Prefer aliases for external libraries and plugins.

Example:

```toml
[versions]
spring-boot = "4.0.3"

[libraries]
spring-boot-bom = { module = "org.springframework.boot:spring-boot-dependencies", version.ref = "spring-boot" }
postgresql = { module = "org.postgresql:postgresql" }

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }
```

---

## Repository rules

Use only approved repositories, normally:

```groovy
dependencyResolutionManagement {
    repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS
    repositories {
        mavenCentral()
    }
}
```

Rules:
- Prefer `mavenCentral()`.
- Add company artifact repositories only in `settings.gradle`.
- Do not add repositories in subprojects.
- Do not add broad or low-trust repositories casually.
- Do not add `jcenter()`.
- Do not add `mavenLocal()` in shared build logic or committed project files unless explicitly required.

---

## Spring Boot packaging and runtime rules

1. **Boot apps**
   - Use `bootJar` for executable packaging.
   - Use `bootRun` for local development where appropriate.
   - Include Actuator unless the project explicitly does not want it.

2. **Library modules**
   - Produce plain jars.
   - Do not enable Boot repackaging.

3. **Layered jars and containers**
   - Prefer Spring Boot layered jar support for container-oriented services.
   - Optimize Dockerfiles for layer reuse.

4. **Configuration**
   - Keep environment-specific values externalized.
   - Do not hard-code secrets, credentials, or environment endpoints in build scripts.

---

## Testing rules

1. Use JUnit Platform:

```groovy
tasks.named('test') {
    useJUnitPlatform()
}
```

2. Prefer:
   - JUnit Jupiter
   - `spring-boot-starter-test`
   - Testcontainers for integration tests when external dependencies are needed

3. **Unit tests must be written in Java.**
   - Place unit tests under `src/test/java`.
   - Use Java for test classes, test fixtures, and test utilities.
   - Do not add Kotlin-based test frameworks or author new Kotlin test sources.

4. **Integration tests should also default to Java.**
   - If the repo defines `src/integrationTest/java` or a custom integration test source set, keep those tests in Java.
   - Do not introduce Kotlin just for tests.

5. Separate fast unit tests from slower integration tests when the repo is large.
   - Add a dedicated source set or test task only when the complexity is justified.

6. Keep test dependencies minimal.
   - Do not add Mockito, AssertJ, WireMock, Testcontainers, and REST clients everywhere by default.

7. Make test execution reliable in CI.
   - Avoid depending on local machine state.
   - Avoid random ports unless the framework manages them safely.

---

## Quality and verification rules

1. The standard verification entry point should normally be:

```bash
./gradlew check
```

2. If coverage is enforced, wire it into `check`.
3. Static analysis plugins must be configured lazily and consistently.
4. Avoid custom ad hoc shell scripts when Gradle tasks can express the workflow.
5. Enforce Java test source layout in code review and generated changes.

---

## Performance rules

Set in `gradle.properties` unless the repo has a reason not to:

```properties
org.gradle.caching=true
org.gradle.parallel=true
org.gradle.configuration-cache=true
```

Rules:
- Keep custom tasks compatible with configuration cache.
- Avoid reading environment variables or files at configuration time unless wrapped in providers.
- Prefer lazy task configuration.
- For CI, use the wrapper and an appropriate cache strategy for Gradle user home.

Caution:
- Configuration cache is powerful but strict. If a build feature is incompatible, fix the build logic instead of disabling configuration cache globally unless absolutely necessary.

---

## Reproducibility and supply-chain rules

1. **Dependency locking**
   - Prefer lock files for stable application builds.
   - Update lock files intentionally, not accidentally.

2. **Dependency verification**
   - Use Gradle dependency verification metadata.
   - Treat checksum or signature drift as something to investigate, not ignore.

3. **Wrapper discipline**
   - Upgrade the wrapper intentionally.
   - Keep wrapper upgrades separate from unrelated refactors when possible.

4. **Dynamic and changing versions**
   - Do not use `latest.release`, `latest.integration`, or `1.+` style versions.
   - Avoid snapshot dependencies in production services unless explicitly approved.

---

## Multi-module conventions

1. Keep shared build behavior in convention plugins, not repeated snippets.
2. Avoid `subprojects { ... }` for large blocks of mutable behavior.
3. Prefer explicit plugin application per module.
4. Use project dependencies intentionally:

```groovy
dependencies {
    implementation project(':common-web')
}
```

5. Do not create cyclic project dependencies.
6. Keep app modules depending on libraries, not the other way around.

---

## Generated code and annotation processors

Rules:
- Use `annotationProcessor` for Java processors.
- Keep generated sources under Gradle-managed directories.
- Do not commit generated sources unless the repo explicitly requires it.
- For Lombok, use the narrowest possible footprint and prefer explicit code in core/shared modules where maintainability matters.

---

## Native image / AOT rules

If the repo uses Spring Boot AOT or native image:
- Add it intentionally, not by default.
- Keep build logic isolated and documented.
- Validate CI impact before enabling broadly.

---

## CI rules

CI should normally run something close to:

```bash
./gradlew --no-daemon clean check
```

Additional rules:
- Use `--scan` only where permitted.
- Cache Gradle user home appropriately.
- Do not skip tests by default in CI.
- Build the same way locally and in CI as much as practical.

---

## Things Cursor should avoid doing

- Do not add the Spring dependency-management plugin by default if native BOM support is enough.
- Do not apply the Boot plugin to library modules.
- Do not add explicit versions to dependencies already managed by Boot.
- Do not add repositories to individual module build files.
- Do not use eager task creation like `task myTask {}` when lazy APIs exist.
- Do not use deprecated Gradle configurations.
- Do not disable tests, verification, or caching just to get a build passing.
- Do not add broad exclusions or force versions without explanation.
- Do not switch the project from Groovy DSL to Kotlin DSL.
- Do not introduce Kotlin sources for unit tests.
- Do not add Kotlin test libraries or plugins just for convenience.
- Do not silently upgrade Spring Boot, Gradle, or Java.

---

## Preferred defaults for a new Spring Boot app module

```groovy
plugins {
    alias(libs.plugins.spring.boot)
    id 'java'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

dependencies {
    implementation platform(libs.spring.boot.bom)
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.boot:spring-boot-starter-validation'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

Note:
- Some repos rely on the Boot plugin’s automatic dependency management and may not also declare the BOM explicitly. Follow the repo’s established pattern and do not duplicate mechanisms unnecessarily.

---

## When modifying an existing repo

Before changing build logic, inspect and preserve:
- current Spring Boot version
- current Gradle wrapper version
- Java toolchain version
- repository strategy
- whether the repo uses Boot-native BOM handling or the Spring dependency-management plugin
- whether the repo uses convention plugins or a `buildSrc`/`build-logic` setup
- CI entry points and verification tasks
- whether any Kotlin code exists already, and whether new test code must remain Java-only

If you propose changes, prefer:
1. smallest safe change
2. consistency with existing repo patterns
3. explicit comments when making non-obvious tradeoffs

---

## Review checklist for Cursor

When generating or editing Gradle files for a Spring Boot Java repo, verify:
- wrapper usage only
- Groovy DSL consistency
- Java toolchain set
- Boot plugin only on app modules
- library modules use `java-library`
- repositories centralized in settings
- no unnecessary dependency versions
- correct dependency configurations
- JUnit Platform enabled
- unit tests placed in `src/test/java`
- no new Kotlin test sources
- lazy task configuration used
- configuration-cache-hostile patterns avoided
- no dynamic versions
- no low-trust repositories
- no accidental packaging changes

---

## Rationale

These rules are optimized for a strict Spring Boot Java repository that wants Groovy DSL build scripts, reproducible Gradle behavior, clear module boundaries, and Java-only unit tests. The intent is to keep build logic conventional, secure, and easy to maintain while preventing accidental drift into mixed DSL or mixed-language test setups.
