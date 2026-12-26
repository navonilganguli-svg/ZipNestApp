# ZipNest (Java 17, JDBC, PostgreSQL, Maven)

Flow: test (main) -> bo -> dao -> dao.jdbc -> database; entity objects carry the data.

## Build & run
Requires JDK 17+ and Maven.

```bash
mvn clean package                                   # builds target/zipnest.jar
java -jar target/zipnest.jar                        # default entry point (ShowUsers)
```

## Database setup
1. Create the database: `createdb -U postgres zipnestdb`.
2. Load schema + demo data (once):
   `psql -U postgres -d zipnestdb -f src/main/resources/ZipnestDB.sql`.
   (Alternatively, run `java -cp target/zipnest.jar com.tcs.zipnest.test.RunScript`.)
3. Connection settings come from env vars `DB_URL` / `DB_USER` / `DB_PASSWORD`
   (see `config/DBConnection.java`); the fallback is `jdbc:postgresql://localhost:5432/zipnestDB`.

## Other entry points
- `com.tcs.zipnest.test.RunScript` — loads `ZipnestDB.sql` (safe to re-run).
- `com.tcs.zipnest.test.CrudTest` — CRUD smoke test across all DAOs (rolls back).
- `com.tcs.zipnest.test.ShowUsers` — prints all users.

See `MAVEN-MIGRATION.md` for the Maven migration details and Jenkins setup.
