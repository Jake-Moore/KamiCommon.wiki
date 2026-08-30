# Database

## **⚠️ Usage ⚠️**
Available in `shared-jar` and its inheritors (`standalone-jar`, `spigot-jar`).
**Requires Java 11.** See [Java Versions](https://github.com/Jake-Moore/KamiCommon/wiki/v5-Java-Versions).

`Database` is a thin MySQL wrapper over a [HikariCP](https://github.com/brettwooldridge/HikariCP)
connection pool. It is the only part of KamiCommon that needs more than Java 8, because HikariCP is the
only bundled library above Java 8 and this is the only class that touches it.

## Creating one

`Database` is abstract: you supply logging.

```java
public class MyDatabase extends Database {
    public MyDatabase() {
        super("mysql.internal", 3306, "myplugin", "user", "password");
    }

    @Override public void info(String msg) { getLogger().info(msg); }
    @Override public void warn(String msg) { getLogger().warning(msg); }
}
```

The constructor connects immediately and calls `onConnected()`. On Java 8, 9 or 10 it throws
`IllegalStateException` naming your Java version.

## Using it

```java
try (Connection conn = db.getConnection();
     PreparedStatement ps = conn.prepareStatement("SELECT 1")) {
    ps.execute();
}
```

`getConnection()` is `@NotNull`. It **throws** rather than returning `null`:

- `RuntimeException` wrapping the `SQLException` if the pool cannot hand out a connection
- `IllegalStateException` if called after `shutdown()`

> ⚠️ **Migrating from v4:** `getConnection()` used to catch the `SQLException`, call
> `onExceptionCaught(...)` and return `null`. Every `if (conn == null)` branch in your code is now dead,
> and the exception escapes instead. Update those call sites.

## Shutting down

```java
db.shutdown();
```

Closes the pool and releases the datasource. v4 had no way to close it at all. After this,
`getConnection()` throws `IllegalStateException`.

## Callbacks

`onConnected()`, `onConnectionFailed()` and `onExceptionCaught(Exception)` are `final` on `Database` and
route into the `info` / `warn` methods you implement.

## The driver is detected, not assumed

`Database` tries the relocated driver first and falls back to the plain one:

```
com.kamikazejam.kamicommon.mysql.cj.jdbc.MysqlDataSource   (inside spigot-jar)
com.mysql.cj.jdbc.MysqlDataSource                          (everywhere else)
```

So it works whether or not you are running the shaded `spigot-jar`, and whether or not you relocated
`com.mysql` yourself. v4 hardcoded the relocated name, which failed for non-shaded consumers.

## TLS

**KamiCommon does not configure TLS either way.** v4 appeared to set `useSSL=false`, but that property
map was applied to the config object *after* the datasource had already been constructed, so it never
took effect. v5 removed the dead code; runtime behaviour is unchanged.

What actually applies is your driver's default. `mysql-connector-j` 26 defaults `sslMode` to `PREFERRED`.
If you need a specific mode, set it on the server or use your own datasource.
