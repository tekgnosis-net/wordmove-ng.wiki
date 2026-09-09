# Why?

Each `varchar`/`text` database column has a [charset](https://dev.mysql.com/doc/refman/8.0/en/charset-charsets.html) and a collation, and `mysqldump` writes the dump as UTF-8 by default. Binary columns and legacy `latin1` data can therefore produce bytes that are not valid UTF-8.

# What does wordmove-ng do about it?

Since 6.0 the dump is **never rewritten as text** for URL adaptation: it is imported as-is on the target with `--binary-mode`, and `wp search-replace` does the adaptation inside the database, where wp-cli handles bytes and serialized PHP data properly. The only text pass wordmove-ng makes over a dump is the collation/charset normalisation, which tolerates invalid byte sequences.

So the classic `invalid byte sequence in UTF-8 (ArgumentError)` from older versions should not occur anymore. If you still see encoding problems, they come from the database itself.

# What should I do?

## Use `--hex-blob` (recommended for binary data)

Thanks @360Zen ([ref](https://github.com/welaika/wordmove/issues/448)):

```yaml
database:
  mysqldump_options: "--hex-blob"
```

converts binary columns to hex, which is safe everywhere, at the cost of larger dumps.

## Fix the data

Use UTF-8 (`utf8mb4`) for all `varchar`/`text` columns and repair invalid characters; [search on stackoverflow](http://stackoverflow.com/search?q=mysql+convert+utf8). If the offending data lives in a third party plugin table you can skip it with `--ignore-table=dbname.tablename` in `mysqldump_options`.

## Locale

Make sure your shell locale is UTF-8 (`export LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8`, thanks @anhdq1801), especially inside CI containers.
