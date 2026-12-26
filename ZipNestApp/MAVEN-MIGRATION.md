# ZipNest — Maven Migration Progress

Status: **COMPLETE** ✅  (build verified locally with `mvn clean package` → `BUILD SUCCESS`)

---

## 1. Why we converted to Maven

The project started as a plain Eclipse project. Its build was defined only by IDE files
(`.classpath`, `.project`) and a manually bundled jar (`lib/postgresql.jar`) — nothing a CI
server like Jenkins can use.

Maven replaces that with a single, tool-agnostic `pom.xml`:
- one command (`mvn clean package`) builds the project anywhere,
- dependencies are declared by name (auto-downloaded),
- output is a standard, deployable artifact.

---

## 2. What changed

| Area | Before | After |
|------|--------|-------|
| Build definition | `.classpath` / `.project` (Eclipse-only) | `pom.xml` |
| Sources | `src/com/tcs/zipnest/...` | `src/main/java/com/tcs/zipnest/...` |
| SQL script | `src/zipnestDB.sql` | `src/main/resources/zipnestDB.sql` |
| Dependency | `lib/postgresql.jar` (manual) | `org.postgresql:postgresql:42.7.3` in `pom.xml` |
| Output | `bin/*.class` | `target/zipnest.jar` (runnable fat-jar) |
| Tests | manual `main()` methods | JUnit 5 wired via `maven-surefire-plugin` |
| CI | not possible | `Jenkinsfile` + `mvn clean package` |

### Files added
- `pom.xml` — project build/dependency definition
- `Jenkinsfile` — Jenkins pipeline (checkout → build → test → archive)
- `.gitignore` — excludes `target/`, IDE files, build byproducts

### Files removed
- `bin/` — old compiled classes
- `lib/postgresql.jar` — replaced by the Maven dependency
- `.classpath`, `.project` — Eclipse-only, no longer needed

### Code change (the only one)
- `RunScript.java` — SQL is now loaded from the classpath and the filename was corrected to
  match the actual resource `zipnestDB.sql` (it previously read `zipnestDB.sql`, a case mismatch).

---

## 3. New project layout

```
ZipNestApp/
├── pom.xml
├── Jenkinsfile
├── .gitignore
├── README.md
├── MAVEN-MIGRATION.md            (this file)
└── src/
    ├── main/
    │   ├── java/com/tcs/zipnest/ (bo, config, dao, entity, enums, exception, test)
    │   └── resources/zipnestDB.sql
    └── test/java/                (empty — ready for JUnit tests)
```

---

## 4. Progress checklist

- [x] Restructure into Maven standard directories
- [x] Create `pom.xml` (compiler, postgresql, JUnit, shade)
- [x] Move SQL into `src/main/resources/` and fix its classpath reference
- [x] Remove Eclipse-only files and the manual jar
- [x] Build verified: `mvn clean package` → **BUILD SUCCESS**
- [x] Add `.gitignore` and `Jenkinsfile`
- [ ] (Optional) Add real JUnit `@Test` classes for the Test stage to report on
- [ ] (Optional) Point `Jenkinsfile` at the real Git repo and configure the `zipnest-db-password` credential

---

## 5. Common commands

```bash
# build (compile + test + package the runnable jar)
mvn clean package

# compile only
mvn clean compile

# run the default entry point (ShowUsers)
java -jar target/zipnest.jar

# run a specific entry point
java -cp target/zipnest.jar com.tcs.zipnest.test.RunScript   # load schema + demo data
java -cp target/zipnest.jar com.tcs.zipnest.test.CrudTest    # full CRUD smoke test (rolls back)
```

> Database connection is read from env vars by `config/DBConnection.java`
> (`DB_URL`, `DB_USER`, `DB_PASSWORD`); the fallback is `jdbc:postgresql://localhost:5432/zipnestDB`.

---

## 6. Jenkins readiness

`Jenkinsfile` stages: **Checkout → Build (`mvn -B clean package`) → Test (`mvn -B test`, publishes JUnit report) → Archive (`target/*.jar`)**.

Before the first run:
1. Configure tools in Jenkins: *Manage Jenkins → Tools* → add Maven (name `M3`) and JDK (name `jdk17`).
2. Add a credential `zipnest-db-password` (used for `DB_PASSWORD`).
3. Replace `REPLACE_WITH_YOUR_REPO_URL` in the Checkout stage (or delete that stage if the job pulls SCM itself).
4. Ensure the build agent can reach a PostgreSQL server with the `zipnestdb` database.

---

## 7. Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `No suitable driver found` | Ensure the run uses the shaded `target/zipnest.jar` (driver is bundled). |
| `relation "users" does not exist` | DB not initialised — run `RunScript` or `psql -f src/main/resources/ZipnestDB.sql`. |
| `multiple commands not allowed` on load | Run the script with `psql -f` instead of via JDBC. |
| Build fails offline | Maven needs Central the first time to download dependencies/plugins. |
