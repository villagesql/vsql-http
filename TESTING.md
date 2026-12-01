# Testing vsql_http

## Run the test suite

Tests use MTR (MySQL Test Runner). Run from the server's `mysql-test/` directory:

```bash
cd /path/to/villagesql/build/mysql-test

perl mysql-test-run.pl --suite=/path/to/vsql_http/mysql-test
```

These tests should pass offline:
- `vsql_http_encode` — urlencode/urldecode correctness and NULL handling
- `vsql_http_requests` — all HTTP methods against a local Python HTTP server
- `vsql_http_large` — responses larger than the result buffer come back whole, and each call sends one request

A fourth test requires network access:
- `vsql_http_live` — GET `https://villagesql.com/robots.txt`, verifies real HTTPS works end-to-end

Skip it when offline:
```bash
perl mysql-test-run.pl --suite=/path/to/vsql_http/mysql-test --skip-test=vsql_http_live
```

## Regenerate result files

If you change the extension and the expected output changes:

```bash
perl mysql-test-run.pl --suite=/path/to/vsql_http/mysql-test --record
```

## What the tests cover

**vsql_http_encode.test**
- `urlencode('hello world')` → `hello%20world`
- `urlencode('a=1&b=2')` → `a%3D1%26b%3D2`
- Empty string, no-encoding-needed string, full URL with spaces
- `urldecode` inverses
- Round-trip: `urldecode(urlencode(s)) = s`
- NULL input → NULL return
- Output longer than the 8192-byte buffer comes back in full via the
  server's grow-and-retry, not truncated to buffer_size
- `CREATE TABLE ... AS SELECT url_encode(...)` sizes the materialized column
  from `max_result_length` (`VEF_MAX_RESULT_LENGTH`), not from a short argument's
  own width
- `CREATE TABLE ... AS SELECT url_decode(...)` sizes the materialized column
  from the argument width, because the decoded output is never longer

**vsql_http_requests.test**
- Starts an embedded Python HTTP helper on a port the OS assigns
- `http_get` → status 200, content_type present
- `http()` generic GET → status 200
- `http()` with custom header → status 200
- `http_post`, `http_delete`, `http_put`, `http_patch` → each returns a status code
- `CREATE TABLE ... AS SELECT http_get(...)` sizes the materialized column
  from `max_result_length` (`VEF_MAX_RESULT_LENGTH`), not from the short literal URL argument
  -- the echoed response (headers included) comes back as valid, untruncated
  JSON
- NULL URL → NULL return
- Connection refused → NULL return with curl's error as Warning 3200
- Stops the helper with its `stop_echo.sh` script after the test

## Notes

**Binary charset on 0.0.6 and earlier**: there, VEF STRING return type
produces binary charset. All test queries wrap function output in
`CONVERT(... USING utf8mb4)` before passing to `JSON_VALUE`, which also
works unchanged on VillageSQL 0.0.7 and later, where the fix makes the wrap
unnecessary but harmless.

**`JSON_VALUE` size limit**: MySQL's `JSON_VALUE` returns NULL for extracted values
larger than its internal limit (~512 chars). The `content` field of a real HTTP
response is often larger. Tests check `content_type IS NOT NULL` and `status`
rather than the raw body content to avoid this. Use `JSON_EXTRACT` for body content.
