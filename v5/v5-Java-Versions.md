# Java Versions

**KamiCommon runs on Java 8.** Every module compiles to class-file major 52, so it loads on any server
from 1.8.x upward. That is not a claim about what is bundled; it is what the bytecode targets, and it is
checked on every build rather than assumed.

There is one exception.

| what you use | Java it needs | why |
|---|---|---|
| everything else | **8** | matches the oldest server version this library supports |
| `com.kamikazejam.kamicommon.database` | **11** | HikariCP, the connection pool, is Java 11 |

Nothing else in the jar is above Java 8. HikariCP is the only bundled library that is, and `Database` is
the only class that touches it, so the split is confined to that one package.

## The database exception

Call `Database` on Java 8, 9 or 10 and you get an `IllegalStateException` naming your Java version,
rather than an `UnsupportedClassVersionError` naming a relocated class you cannot search for.

**This requirement is not new in v5.** HikariCP has been Java 11 since before KamiCommon 4.0.0 — the
version v4 shipped is already class-file major 55. What v5 adds is a readable error instead of a
confusing one. If your plugin uses `Database`, it required Java 11 in v4 too; you may simply not have
found out yet.

`Database` lives in `shared-jar`, which is also what pulls HikariCP in. If you depend on `shared-utils`,
`standalone-utils` or `spigot-utils`, you do not have HikariCP at all.

## There is no per-Java or per-Minecraft artifact

All six modules publish `org.gradle.jvm.version = 8` and all six compile with `options.release = 8`.
There is no Java-version choice to make and no Minecraft-version choice either. You pick a module by
what you are building, never by which JVM or which server version you are on.

Cross-version support is handled at runtime instead. `spigot-nms` ships an implementation for every
supported Minecraft version, each targeting the JVM that version required — Java 8 through 1.16.5, 16
for 1.17, 17 through 1.20.4, 21 from 1.20.5, and 25 for 26.x. They are loaded by name at runtime, so a
1.8.8 server never loads the class built for 26.x and never needs a JVM that could read it.

Run `/kc nmsversion` on a server to see what it detected, and `/kc nmsproviders` to see which
implementations resolved.

## ⚠️ Broken metadata in alpha.37 through alpha.39

Three published versions of `spigot-jar` declare `org.gradle.jvm.version = 25` in their Gradle module
metadata while their bytecode is Java 21. **No Gradle consumer running a JDK below 25 can resolve them.**

| version | declares |
|---|---|
| `5.0.0-alpha.36` | 21 |
| `5.0.0-alpha.37` | **25** |
| `5.0.0-alpha.38` | **25** |
| `5.0.0-alpha.39` | **25** |
| `5.0.0-alpha.40` and later | 8 |

`alpha.40` is also where the Java 8 lowering landed, so it is the first version that is both resolvable
below JDK 25 and loadable on a 1.8.x server.

Maven consumers are unaffected, because `jvm.version` is a Gradle-only attribute. Use `alpha.40` or
later.

## Building KamiCommon itself

Contributors need **JDK 25** installed, plus 17 and 21. javac has to *run* on 25 to read the class files
`paper-api` 26.x ships, even though it *emits* Java 8. Those are different settings and neither
substitutes for the other.

Source is written to Java 8 language level: no `var`, no records, no pattern-matching `instanceof`, no
sealed types, no `String.repeat` or `String.strip`. Use `Jdk8.repeat` and `Jdk8.strip` for the last two.
