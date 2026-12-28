# AGENTS.md

## Build and verify

- Multi-module Maven library (Java 17, Spring Boot 3.5 / Jakarta). The aggregator is `buession-logging-parent/`; there is **no root `pom.xml`** and no Maven wrapper. Run Maven against the parent POM, e.g. `mvn -f buession-logging-parent/pom.xml install` (equivalent to the README's `cd buession-logging-parent && mvn install`).
- Focused module build: `mvn -f buession-logging-parent/pom.xml -pl :buession-logging-support-kafka -am install -DskipTests`.
- The external parent and dependencies (`com.buession:parent:5.0.2`, `com.buession:*:5.0.2`, `com.buession.springboot:*:5.0.2`) are **not on Maven Central** (Central stops at 5.0.1). If resolution fails, first `mvn install` the sibling checkouts `../buession-parent`, `../buessionframework/buession-parent`, and `../buession-springboot/buession-springboot-parent`.
- Checkstyle runs in `validate` for every module using the repo-root `checkstyle.xml` (test sources included). `checkstyle.xml` sets severity to `warning` while the plugin's failure threshold is `error`, so it reports but does not block. All 227 Java files use tabs despite the `FileTabCharacter` check — match them, do not reformat.
- There are currently **zero test files**. Surefire only matches `**/*Test.java` and `**/*Tests.java`; compile/install is the practical verification. If adding tests, run one with `mvn -f buession-logging-parent/pom.xml -pl :<module> -Dtest=Class#method test`.
- No CI workflow runs the Maven test suite, so do not rely on CI to validate a change. `.github/workflows/deployment.yaml` only builds/deploys the docs site on `master`; the other workflows are CodeQL/Veracode scans (CodeQL uses stale `@v1` actions).

## Architecture

- Request flow: `@Log` / `@AuditLog` (annotations) -> AspectJ interception (aspectj, separate servlet/reactive paths) -> `LogManager.save(LogData)` (core `mgt`) -> `LogHandler.handle(LogData)` (core `handler` SPI) -> storage adapter.
- `buession-logging-core` owns the domain model (`LogData`, `Principal`, request contexts, formatters) and SPIs. `buession-logging-spring` only wires `LogManagerFactory`/`FactoryBean`. `support-core` holds shared adapter base classes; each `support-*` module is one sink (handler + formatter/converter + Spring `FactoryBean`).
- `buession-logging-springboot` is the auto-configuration layer. Properties use prefix `spring.logging` plus per-adapter sub-prefixes (`.console`, `.elasticsearch`, `.file`, `.jdbc`, `.kafka`, `.mongo`, `.rabbit`, `.rocketmq`, `.rest`). Adapters activate via `<sub-prefix>.enabled=true` and `@ConditionalOnClass`; `@ConditionalOnMissingBean(LogHandler.class)` means only one adapter is active.
- All adapter modules are `provided` dependencies of `springboot`: consumers must add the adapter JAR they want.
- New auto-configuration classes must be added to `buession-logging-springboot/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`.
- Adapter packages mostly drop `.support`: `support-console` -> `com.buession.logging.console`, `support-file` -> `.file`, `support-jdbc` -> `.jdbc`, etc. Only `support-core` uses `com.buession.logging.support`. The annotations module uses singular `com.buession.logging.annotation`.
- `support-rocketmq/src/main/java/org/apache/rocketmq/spring/*` contains intentionally vendored classes (`RocketTemplate`, `RocketMQHeaders`, `RocketMQMessageConverter`); the module does not depend on rocketmq-spring. Do not relocate them under `com.buession`.

## Conventions

- Every Java file starts with the Apache 2.0 / Buession copyright header; copy a neighboring file when adding one.
- Match surrounding style: tabs, compact braces (`if(...){`), Chinese comments/Javadoc. Do not reformat unrelated code.
- Release version `3.0.2` is duplicated in `buession-logging-parent/pom.xml` and the `<parent>` block of all 15 modules; keep all 16 in sync when releasing.
- Module JARs set `<finalName>` to the artifactId and declare an `Automatic-Module-Name`; preserve both when adding modules.

## Documentation site

- `site/` is an independent ydoc site; it has no committed `package.json` or lockfile, so the workflow's `yarn --frozen-lockfile` steps cannot be reproduced locally. Preview with `npm install ydoc -g && cd site && ydoc serve`; build with `ydoc build` (output `site/_site`).
- Docs content is under `site/src`; navigation lives in `site/src/docs/SUMMARY.md` and `site/src/manual/SUMMARY.md`. The site build/deploy is unrelated to the Maven build.
