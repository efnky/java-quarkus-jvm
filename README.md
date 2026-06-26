# java-quarkus-jvm 🔴

Quarkus (JVM mode) REST app, built with **Maven**. Port set via `quarkus.http.port=8080`.

## Expected on deploy
`pom.xml` içinde `quarkus` → **Framework=Quarkus** ✓. ANCAK port regex'i yalnız `server.port=N` yakalar; **`quarkus.http.port` regex'e UYMAZ** → AI fallback'e düşer. Doğrula: AI doğru portu (8080) verebiliyor mu yoksa EXPOSE zorunlu mu? Buildpack `target/quarkus-app/quarkus-run.jar` (fast-jar) çalıştırır.

## Run
```bash
mvn package
java -jar target/quarkus-app/quarkus-run.jar   # serves on :8080
```

Pinned: Quarkus 3.15.1, Java release 21.
