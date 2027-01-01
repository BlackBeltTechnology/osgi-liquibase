# AGENTS.md — `src/main/java/hu/blackbelt/osgi/liquibase`

Liquibase integration for OSGi: the executor interface, and resource accessors that read change logs from a bundle or from memory.

| File | Purpose |
| --- | --- |
| `BundleResourceAccessor.java` | Liquibase `ClassLoaderResourceAccessor` that falls back to `bundle.getEntry(streamPath)` when the class loader finds nothing. A `URISyntaxException` is swallowed without a log, and the empty list is returned. |
| `LiquibaseExecutor.java` | Interface `executeLiquibaseScript(Connection, String, Bundle)`, with an overload that takes a `Map<String, Object>` of change-log parameters. |
| `StreamResourceAccessor.java` | Liquibase resource accessor over an in-memory `Map<String, InputStream>`. Names go through `escape`, which turns characters other than letters, digits, `-`, `_` and `.` into `_`. `list` ignores its path and recursion arguments. |
