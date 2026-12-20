# School App — Session 13 complete implementation

This project preserves the Session 12 school-app structure and adds the Session 13 JSON API and security hardening.

## Requirements
- Go 1.22 or newer
- MySQL/MariaDB with the existing `db_school` database and Session 12 tables
- The Session 12 admin account (`admin` / `admin123`) or your own seeded account

## Run

```sh
go mod tidy
go run .
```

Open http://localhost:8080 and sign in. The database DSN remains in `db.go` (`root:@tcp(127.0.0.1:3306)/db_school`). Adjust it there if your local MySQL credentials differ.

For HTTPS deployment, set `SECURE_COOKIES=1`. Do not set it for plain HTTP localhost or the browser will not send the session cookie.

## Session 13 coverage
- JSON endpoints: login, me, majors, student list/detail/create/update/delete
- Strict JSON decoding and meaningful HTTP status codes
- Shared password authentication for HTML and API login
- CSRF tokens for authenticated HTML/API write requests
- POST-only HTML student deletion
- Five-failures-per-minute IP login limiter for both login endpoints
- 30-minute sliding idle session expiry and periodic cleanup
- Security response headers, 1 MiB request-body cap, and HTTP server timeouts
- API Demo uses `textContent` and sends the CSRF header for write requests

The intentionally insecure `cmd/evil` demonstration site is not included: the PDF instructs students to delete it at the end of the session.
