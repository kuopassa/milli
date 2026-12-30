# milli

Fetches Millilotto draw results from Veikkaus and prints the PHP array with `var_dump()`.

Run `php index.php` to query yesterday at midnight through today at midnight (Europe/Helsinki).

To specify a date range, serve the directory with `php -S 127.0.0.1:8000` and open:

```text
http://127.0.0.1:8000/index.php?startDate=2025-01-01&endDate=2025-01-08
```

Supply both dates. If either is missing, the script uses the default range.

Requires 64-bit PHP with `allow_url_fopen` enabled.
