# AGENTS.md — `src/main/java/hu/blackbelt/osgi/liquibase/impl`

Default implementation of `LiquibaseExecutor` as an OSGi component.

| File | Purpose |
| --- | --- |
| `DefaultLiquibaseExecutor.java` | Component implementing `LiquibaseExecutor`. `activate` enters a Liquibase `Scope` with `Slf4jLogService`, and `deactivate` exits it. Each run uses `BundleResourceAccessor` and calls `liquibase.update`. A catch-all `catch (Exception e)` silently swallows every `Exception` that is not a `LiquibaseException`. The `bundleContext` field is stored and never read. |
