There is an Apache-style access log at `/app/access.log`. Analyze the traffic and
save your findings as JSON to `/app/report.json`.

Success criteria — the report must be a JSON object with exactly these keys:

1. `total_requests` (integer) — the total number of request lines in the log.
2. `unique_ips` (integer) — the number of distinct client IP addresses.
3. `top_path` (string) — the request path (e.g. `/index.html`) requested most often.

Example: `{"total_requests": 6, "unique_ips": 3, "top_path": "/index.html"}`