# Why?

As you know, each `varchar`/`text` database column has a [charset](https://dev.mysql.com/doc/refman/5.0/en/charset-charsets.html) (encoding) and a collation. For example you can choose `utf8` for one column and `latin1` for another.

However `mysqldump` [uses only UTF-8 as default character set](https://dev.mysql.com/doc/refman/5.0/en/mysqldump.html) when dumping your database. Because of this your dump file could have invalid UTF-8 chars.

When `wordmove` tries to open this dump file, it raises `invalid byte sequence in UTF-8`. `wordmove` cannot guess what's your dump encoding and, anyway, __it will never try to convert your data in UTF-8 automatically: doing that will delete all UTF-8 invalid characters__.


# Solution
1) Modified/created a '.profile' 

``nano ~/.profile``

2) added these two lines to .profile:


``export LC_ALL=en_US.UTF-8``

``export LANG=en_US.UTF-8``


