# library-management-system

Spring Boot 4.1, Java 17, Gradle.

## Running locally

```
./gradlew build
./gradlew spotlessApply   # auto-format before committing
./gradlew spotlessCheck   # what CI runs
```

## Dependency checksums

Gradle checks dependencies against `gradle/verification-metadata.xml`. Source and Javadoc files
are exempt, because only IDEs read them. After you add or update a dependency or plugin, record
the new checksums and commit them:

```
./gradlew --write-verification-metadata sha256 spotlessCheck build
```

Run it on JDK 17, which CI uses, and again on JDK 25. Spotless picks a different formatter
version on each.

The command records changed checksums without complaint, so review the diff of that file. A
changed checksum for an unchanged version needs investigation; do not commit it.

## A note on dependency names

This project targets Spring Boot 4.1, which renamed several starter dependencies. Most
tutorials and Stack Overflow answers still reference the old names — if you add a
dependency by copying one of those, it may not resolve. Compare against what's already in
`build.gradle` first (e.g. this project uses `spring-boot-starter-webmvc`, not the older
`spring-boot-starter-web`).
