**Table of Contents**

  - [Doctor](#doctor)
  - [First level keys: the environments](#first-level-keys-the-environments)
  - [Global options](#global-options)
    - [maintenance_mode](#maintenance_mode)
    - [collation_fallbacks and charset_fallbacks](#collation_fallbacks-and-charset_fallbacks)
    - [Removed: sql_adapter](#removed-sql_adapter)
    - [Note about the `--path` flag](#note-about-the---path-flag)
  - [Per environment options: local](#per-environment-options-local)
    - [vhost](#vhost)
    - [wordpress_path](#wordpress_path)
    - [paths](#paths)
    - [database](#database)
  - [Per environment options: remotes](#per-environment-options-remotes)
    - [exclude](#exclude)
    - [paths](#paths-1)
    - [ssh](#ssh)
    - [Removed: ftp](#removed-ftp)
    - [hooks](#hooks)
    - [forbid](#forbid)
- [YAML tips](#yaml-tips)

First of all: **movefile.yml** is a YAML file. If you really have no idea take a look at [this cookbook](http://yaml.org/YAML_for_ruby.html).

Just some notes before the rude doc

1. **space indentation defines the data structure! It's not optional nor coincidental!**

2. The configuration file name is valid in different flavours:

    * `movefile.yml` (default)
    * `movefile.yaml`
    * `movefile` (backward compatibility)
    * `Movefile` (backward compatibility)

3. `movefile.yml` is evaluated as an ERB template first, so you can read environment variables (see [[Environment variables]] and [[YAML tips]]).

If this is clear, let's go.

### Doctor

The `doctor` [command](https://github.com/tekgnosis-net/wordmove-ng/wiki/Usage-and-flags-explained) validates your `movefile.yml` against the schemas and then checks tools and connections. Use it when something blows up, and always before reporting an issue.

### First level keys: the environments

```yaml
global:
  ...
local:
  ...
production:
  ...
```

`local` is **mandatory**. `global` is optional; it is not an environment but the place for options that change global behaviour. `production` is just a convention for naming the remote: rename it as you like and add as many remotes as you need:

```yaml
local:
  ...
test:
  ...
production:
  ...
```

More in [[Multiple environments explained]].

### Global options

```yaml
global:
  maintenance_mode: false
  collation_fallbacks:
    utf8mb3_uca1400_ai_ci: utf8mb4_unicode_ci
  charset_fallbacks:
    utf8mb3: utf8mb4
```

> all optional

#### maintenance_mode

> @since 6.0.0, default `false`

When `true`, the target's database import and `wp search-replace` run between `wp maintenance-mode activate` and `deactivate`, so visitors see the WordPress maintenance page instead of a site pointing at the other environment's URLs for a few seconds. Deactivation runs even if the adaptation fails. `WORDMOVE_MAINTENANCE_MODE=1` in the environment forces it on for a single run.

#### collation_fallbacks and charset_fallbacks

Before a dump is imported, collations and charsets that older servers do not understand are rewritten. The defaults map `utf8mb3_uca1400_*` and `utf8mb3_unicode_520_ci` to `utf8mb4_unicode_ci` and `utf8mb3` to `utf8mb4`. Setting either key replaces the corresponding default table.

#### Removed: sql_adapter

`global.sql_adapter` selected between wp-cli and a built-in regex based rewriter. Since 6.0.0 URL and path adaptation always uses `wp search-replace` **on the target**, and the built-in rewriter is gone. The key is still accepted (with a warning) so old movefiles validate; remove it when convenient.

`wp` is invoked as per https://developer.wordpress.org/advanced-administration/upgrade/migrating/#changing-your-domain-name-and-urls with `--all-tables --skip-columns=guid --allow-root --quiet` and the `--path` flag below. You will see the exact command in the log.

#### Note about the `--path` flag

**Locally** (after a `pull`) wordmove-ng picks the `--path` to pass to `wp` like this:

1. If there is a `wp-cli.yml` beside `movefile.yml` with a `path` key, use it.
2. Else if a `wp-cli.yml` reachable by WP-CLI's own search logic defines `path`, use it (`wp cli param-dump`).
3. Otherwise use `local.wordpress_path`.

**On the remote** (after a `push`) the remote environment's `wordpress_path` is always used.

### Per environment options: local

#### vhost

```yaml
local:
  vhost: "http://localhost:8080"
```

> mandatory

`vhost` is the URL you use to reach your site. If WordPress is installed in a subdirectory, the subdirectory is part of the vhost. Most of the time this matches

```bash
wp option get home
```

Omit the trailing slash unless you are sure you need it. `wordmove-ng init` pre-fills it from `WP_HOME`/`WP_SITEURL` in `wp-config.php` or from `wp option get home`.

____

#### wordpress_path

```yaml
local:
  wordpress_path: "/home/me/dev/site"
```

> mandatory

The **absolute** path of your installation. Spaces and other shell characters are handled; no manual escaping is needed.

____

#### paths

```yaml
paths:
  wp_content: "wp-content-custom"
  wp_config: "wp-config-custom.php"
  uploads: "wp-content-custom/uploads"
  plugins: "wp-content-custom/plugins"
  mu_plugins: "wp-content-custom/mu-plugins"
  themes: "wp-content-custom/themes"
  languages: "wp-content-custom/languages"
```

> optional

Customise WordPress internal paths if you put or name them in non standard ways. Configure it in both `local` and each remote as needed. Paths are relative to `wordpress_path`.

____

#### database

```yaml
local:
  database:
    name: "mydatabase"
    user: "root"
    password: "toor"
    host: "localhost"
    port: 3306
    socket: "/path/to/mysqld.sock"
    mysqldump_options: "--max_allowed_packet=50MB"
    mysql_options: "--protocol=TCP"
```

> mandatory keys: name, user, password, host

Credentials as in `wp-config.php`. `port` and `socket` are optional; `wordmove-ng init` splits a `DB_HOST` like `localhost:3307` or `localhost:/path/mysqld.sock` into `host` plus `port`/`socket` for you.

`mysqldump_options` and `mysql_options` are passed **as they are** to `mysqldump`/`mariadb-dump` and `mysql`/`mariadb`, so provide adequate quoting just as you would on the command line:

```yaml
mysqldump_options: "--max_allowed_packet=50MB --ignore-table=dbname.wp_cf7dbplugin_submits"
```

`mariadb`/`mariadb-dump` are preferred when installed, falling back to `mysql`/`mysqldump`. Imports run with `--binary-mode` (unless your `mysql_options` already set it), `SET FOREIGN_KEY_CHECKS=0`, and a trailing `COMMIT;`; a MariaDB sandbox header is stripped.

### Per environment options: remotes

You can have any number of remotes, named as you need. Each accepts the same set of configurations.

```yaml
production:
  vhost: 'https://example.com'
  wordpress_path: '/var/www/html'
  database:
    [...]
  ssh:
    [...]
```

> mandatory keys: vhost, wordpress_path, database, ssh

These work exactly as for `local`. Database credentials are the ones **as seen from the remote host**: wordmove-ng connects over SSH first and runs `mysqldump`/`mysql`/`wp` there, so copy them from the remote `wp-config.php`. `wordpress_absolute_path` was an FTP-only option and is ignored.

____

#### exclude

```yaml
production:
  exclude:
    - ".git/"
    - ".gitignore"
    - ".env"
    - "node_modules/"
    - "bin/"
    - "tmp/*"
    - "Gemfile*"
    - "movefile.yml"
    - "wp-config.php"
    - "wp-content/*.sql.gz"
```

> optional

Files and folders listed under `exclude` are ignored during `push` and `pull`, which also means they are **not deleted** on the destination when missing at the source. Each entry becomes an `--exclude` rsync directive, relative to `wordpress_path`, so all of rsync's pattern syntax applies (see [[Work only on specific plugins or themes]]).

___

#### paths

Same as for `local`, for the remote layout.

____

#### ssh

```yaml
production:
  ssh:
    host: "host"
    user: "user"
    port: 22                    # optional
    password: "password"        # optional; needs sshpass, prefer keys
    rsync_options: "--verbose"  # optional, appended to rsync
    gateway:                    # optional jump host, becomes `ssh -J`
      host: "bastion"
      user: "jump"
      port: 22
```

> mandatory key: host

Every operation uses the **system `ssh` client**: rsync for directories, `ssh` for remote commands and hooks, `scp` for the dump files. So everything that works for `ssh` on your command line works here: ssh-agent, `~/.ssh/config`, `ProxyJump`, hardware keys, modern key types.

* `user`, `port`: self-explanatory. Only `host` is mandatory because the rest can live in `~/.ssh/config`:

  ```conf
  Host client_X_staging
    Hostname 79.99.8.94
    User welaika
    Port 1337
    ProxyJump bastion
  ```

  ```yml
  staging:
    ssh:
      host: client_X_staging
  ```

* `password`: passed through `sshpass -p` to `ssh`, `scp` and `rsync`. Requires `sshpass` installed locally and exposes the password in the process list. Without a password, connections run with `BatchMode=yes`: a failing key authentication is an error naming the failed command, never an interactive prompt.
* `rsync_options`: any valid option for your local rsync version, appended to the defaults (`-rlpt --compress --omit-dir-times --delete`). See [[Rsync options in Continuous Delivery context]].
* `gateway`: a jump host, passed as `ssh -J [user@]host[:port]`. A `gateway.password` cannot be honoured with `-J` and is ignored; `doctor` warns about it.

Remote commands are always executed through `sh -c`, so the remote login shell can be bash, zsh, fish or csh. Programs only need to be in the `$PATH` of a non interactive login.

____

#### Removed: ftp

FTP, FTPS and SFTP transports were removed in 6.0.0. They only existed for shell-less shared hosts, where the database had to be handled by uploading temporary PHP scripts. A remote with an `ftp` block fails validation and `push`/`pull` with a clear message. Keep the legacy `wordmove` 5.x gem for such hosts, or move them to SSH.

***

#### hooks

```yaml
production:
  hooks:
    push:
      before:
        - command: 'echo "do something"'
          where: local
          raise: false # raise is true by default
      after:
        - command: 'echo "do something"'
          where: remote
    pull:
      before:
        - command: 'echo "do something"'
          where: local
          raise: false
      after:
        - command: 'echo "do something"'
          where: remote
```

> Entire `hooks` section is optional

`hooks` are separated in 2 groups, `push` and `pull`, evaluated while performing the matching action regardless of which components you selected. Each group has `before` and `after`, each a sequence of objects with 3 keys:

* `command`: the command to run as a string (single-quote it to be safe)
* `where`: `local` or `remote`
* `raise`: default `true`; `false` lets wordmove-ng continue even if the command fails

Both local and remote hooks run inside the respective `wordpress_path`. Remote hooks run over the same `ssh` connection settings as everything else, inside `sh -c`. `hooks` cannot be configured in the `local` environment. Read more on the dedicated [[Hooks]] page.

***

#### forbid

```yaml
production:
  forbid:
    push:
      db: false
      plugins: false
      themes: false
      languages: false
      uploads: false
      mu_plugins: false
    pull:
      db: false
      plugins: false
      themes: false
      languages: false
      uploads: false
      mu_plugins: false
```

> Entire `forbid` section is optional

`forbid` blocks actions by config. Forbidden tasks ignore command line flags: with `forbid.push.db: true`, `wordmove-ng push -d` logs a warning and skips the database. Task names are the long forms of the command line flags. Values **must be booleans**, not strings; `wordmove-ng doctor` detects such errors.

## YAML tips

Moved to a dedicated page: [[YAML tips]].
