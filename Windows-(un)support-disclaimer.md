### Windows

wordmove-ng needs `ssh`, `scp`, `rsync`, `gzip`, `mysql`, `mysqldump` and `wp` on the machine it runs on, and it drives them through a POSIX shell. On Windows the supported way is **WSL** (Windows Subsystem for Linux): install Ruby 3 and the tools inside the Linux distribution and run wordmove-ng from there. See [[How to install Wordmove on Windows 10 with Bash]].

Native Windows (RubyInstaller, PowerShell) is not supported and not tested. Issues that only reproduce on native Windows will be labelled accordingly and depend on community help.
