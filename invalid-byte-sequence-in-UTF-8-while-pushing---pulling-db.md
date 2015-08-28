# invalid byte sequence in UTF-8 (ArgumentError) while pushing / pulling database

## Why?

As you know, each `varchar`/`text` database column has a [charset](https://dev.mysql.com/doc/refman/5.0/en/charset-charsets.html) (encoding) and a collation. For example you can choose `utf8` for one column and `latin1` for another.

However `mysqldump` [uses only UTF-8 as default character set](https://dev.mysql.com/doc/refman/5.0/en/mysqldump.html) when dumping your database. Because of this your dump file could have invalid UTF-8 chars.

When `wordmove` tries to open this dump file, it raises `invalid byte sequence in UTF-8`. `wordmove` cannot guess what's your dump encoding and, anyway, it will never try to convert your data in UTF-8 automatically: doing that will delete all UTF-8 invalid characters.

## What should I do?

You should use UTF-8 for all of your `varchar`/`text` database columns, taking care of invalid characters (if any). Please, [search on stackoverflow](http://stackoverflow.com/search?q=mysql+convert+utf8). You are not alone :)

## I have a better idea

If you think this problem could be managed automagically in `wordmove` without losing data, please submit a PR!
