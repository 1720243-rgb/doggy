# Scoreboard API

REST API for `ScoreboardPix` — manages entries with **name**, **color**, and **weight** fields.

## Run

```bash
mvn spring-boot:run
```

Server starts at `http://localhost:8080`.  
Swagger UI: `http://localhost:8080/swagger-ui.html`

---

## Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/api/scoreboard` | List all entries |
| GET | `/api/scoreboard/{id}` | Get one entry |
| POST | `/api/scoreboard` | Create entry |
| PUT | `/api/scoreboard/{id}` | Full update (mirrors `update()`) |
| PATCH | `/api/scoreboard/{id}` | Partial update |
| DELETE | `/api/scoreboard/{id}` | Delete entry |

---

## Weight Values

`LIGHT` · `MEDIUM` · `HEAVY` · `EXTRA_HEAVY`

---

## curl Examples

### Create an entry
```bash
curl -X POST http://localhost:8080/api/scoreboard \
  -H "Content-Type: application/json" \
  -d '{"name":"Bob","color":"Blue","weight":"MEDIUM"}'
```

### List all entries
```bash
curl http://localhost:8080/api/scoreboard
```

### Full update (mirrors ScoreboardPix.update)
```bash
curl -X PUT http://localhost:8080/api/scoreboard/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","color":"Green","weight":"HEAVY"}'
```

### Partial update (change only color)
```bash
curl -X PATCH http://localhost:8080/api/scoreboard/1 \
  -H "Content-Type: application/json" \
  -d '{"color":"Purple"}'
```

### Delete
```bash
curl -X DELETE http://localhost:8080/api/scoreboard/1
```

---

## To add a real database

1. Add `spring-boot-starter-data-jpa` + a DB driver to `pom.xml`
2. Annotate `ScoreboardEntry` with `@Entity`, `@Id`, `@GeneratedValue`
3. Create a `ScoreboardRepository extends JpaRepository<ScoreboardEntry, Long>`
4. Inject it into `ScoreboardService` and replace the in-memory map
