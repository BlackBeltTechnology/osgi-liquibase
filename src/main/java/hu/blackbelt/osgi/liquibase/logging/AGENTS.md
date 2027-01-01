# AGENTS.md — `src/main/java/hu/blackbelt/osgi/liquibase/logging`

SLF4J bridge for Liquibase logging.

| File | Purpose |
| --- | --- |
| `Slf4jLogService.java` | Liquibase `AbstractLogService` that returns a `Slf4jLogger` for each class. Default priority is 5. The system property named after the class, with suffix `.priority`, overrides it. The constructor taking `Properties` is package-private, for tests. |
| `Slf4jLogger.java` | Liquibase `AbstractLogger` that maps levels to SLF4J. `log(Level, String, Throwable)` uses `java.util.logging` thresholds. `config` is logged at info. The constructor is package-private. |
