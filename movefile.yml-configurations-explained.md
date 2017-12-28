First of all: **movefile.yml** is a YAML file. If you really have no idea take a look at [this cookbook](http://yaml.org/YAML_for_ruby.html). It is abused in the ruby world, but YAML is used as well in the PHP frameworks world.

Just some notes before the rude doc

#### 2 space indentation delines the data structure!
**It's not optional nor coincidental!**

Wordmove's configuration file naming is valid in different flavours:

* `movefile.yml` (default)
* `movefile.yaml`
* `movefile` (backward compatibility)
* `Movefile` (backward compatibility [ref](https://github.com/welaika/wordmove/issues/46))

If this is clear, let's go.

#### Doctor

The `doctor` [command](https://github.com/welaika/wordmove/wiki/Usage-and-flags-explained) will harldy try to do formal validation on your `movefile.yml`. Please, use it when something blows up, at least as source of information to report an issue on the tracker.

### First level keys: the environments

```yaml
global:
  ...
local:
  ...
production:
  ...
```

These are the default first level keys and denotes your environments. `global ` ad `local` are **mandatory**. `global` is not really an environment, but is the place where we put options which change global behaviours. `production` is a convention for naming the remote env, but you can rename it as you like:

```yaml
global:
  ...
local:
  ...
mycoolremotehost:
  ...
```

You can add as many new environments as you need:

```yaml
global:
  ...
local:
  ...
test:
  ...
production:
  ...
```

More about environments can be found in the wiki article [Multiple environments explained](https://github.com/welaika/wordmove/wiki/Multiple-environments-explained)

### Global options

```yaml
global:
  sql_adapter: "default"
```

> mandatory
>
> @since 2.1.0

`sql_adapter` introduces support to wp-cli's `search-replace` command as DB adapter. In order to enable wp-cli as adapter you must have wp-cli correctly installed (thus in your $PATH) and change the value to `"wpcli"`.

No futher options could be passed to `wp` command through Wordmove. We use `wp` as per https://codex.wordpress.org/Changing_The_Site_URL#wp-cli, adding the `—all-tables` option.

You'll see the exact executed command in STDOUT

### Per environment options: local

```yaml
local:
  vhost: "http://localhost:8080"
```

> mandatory

`vhost` is the url you use to get to your site. If you work using `wp server` - as I wish - the vhost will be the one in the above snippet. Keep in mind that if you install wordpress in subdirectories, the subdirectory should be part of the vhost. Possibly you should also configure accordingly the `wp-config.php` file

```php
define( 'WP_HOME', 'http://myproject.local' );
define( 'WP_SITEURL', 'http://myproject.local/wp' );
```

but it's up to you knowing how to configure your WP ;)

____



```yaml
local:
  wordpress_path: "/home/me/dev/site"
```

> mandatory

Is simply the **absolute** path of you installation. With or without heading slash should work the same.

____


```yaml
local:
  database:
    name: "mydatabase"
    user: "root"
    password: "toor"
    host: "localhost"
    port: 3306
    charset: "utf8"
    mysqldump_options: "--max_allowed_packet=50MB" # Only available if using SSH
```

> mandatory keys: name, user, password, host

Here we point to our local database; I think it self-explaining. In other situations you can alter `port` and `charset` to suite your needs, otherwise we'll use the default as per the above snippet.
Lastly, you can pass as a string any `mysqldump` accepted option inside the `mysqldump_options` key, e.g.:

```
mysqldump_options: "--max_allowed_packet=50MB --ignore-table=dbname.wp_cf7dbplugin_submits --ignore-table=dbname.wp_cf7dbplugin_st"
```

### Per environment options: remotes

As stated before you can have any number of remote configured and named as you need. Each of the remotes accepts the same set of configurations.

```
production:
  vhost:
  wordpress_path:
  database:
    ...
```

These work exactly as per the `local` environment. Read the previous section, but the following exceptions:

1. If you use FTP as transfer protocol, the `wordpress_path` **will be the relative path** as you'll see inside your user's FTP jail. Usually it's something like `/html` or `/htdocs`. It's up to you to know how your hosting works ;)

2. A note: you have always to configure the database credential based on how you configured `wp-config.php`; when working on a remote, `Wordmove` will firstly connect to it and within there it will connect to the database. So **do not imagine to connect from your laptop to the database**, but think from the WP install perspective. We think it's even easier to simply copy credential from the `wp-config.php`, isn't it?
____


```yaml
production:
  exclude:
    - ".git/"
    - ".gitignore"
    - ".sass-cache/"
    - "node_modules/"
    - "bin/"
    - "tmp/*"
    - "Gemfile*"
    - "Movefile"
    - "movefile"
    - "movefile.yml"
    - "movefile.yaml"
    - "wp-config.php"
    - "wp-content/*.sql"
```

> optional

The list of files listed under the `exclude` key will be ignored during `push` and `pull` operations. This let you do not push some files or folders or let you do not delete files which exist on the remote only.
In the snippet above are listed the default options.

___


```yaml
paths:
  wp_content: "wp-content-custom"
  wp_config: "wp-config-custom.php"
  uploads: "wp-content-custom/uploads"
  plugins: "wp-content-custom/plugins"
  mu_plugins: "wp-content-custom/plugins"
  themes: "wp-content-custom/themes"
  languages: "wp-content-custom/languages"
```

> optional

With this option you can customize Wordpress internal paths if you put/name them in non standard ways. This must be displayed in the Wordmove file for both local and external environments; for example, staging and production.

____


```yaml
production:
  ssh:
  # ftp:
```

> mutual and mandatory

These two keys configure Wordmove with the desired protocol. We wish and recommend you use SSH over FTP. You can't have both the protocols present inside a single remote, but you can have multiple remotes with different protocols.

____


```yaml
production:
  ssh:
    host: "host"
    user: "user"
    password: "password" # password is optional, will use public keys if available.
    port: 22 # Port is optional
    rsync_options: "--verbose" # Additional rsync options, optional
    gateway: # Gateway is optional
      host: "host"
      user: "user"
      password: "password" # password is optional, will use public keys if available.
```

> mandatory key: host

* `user` the user on the remote host
* `port` is self-explanatory
* `password` is a deprecated option which lets you hardcode your ssh password inside the `movefile.yml`. Read [here](https://github.com/welaika/wordmove/wiki/%5Bdeprecated%5D-SSH-password-inside-Movefile) for more informations.
* `rsync_options` lets you pass any rsync valid option to the underlying rsync (you bet). This is just a proxy/command builder, so keep in mind that options are accepted based on the rsync version installed on your machine
* `gateway` lets you use another ssh server as a proxy to your final destination. Also here `password` is depracated.

Please note that the only mandatory key is `host`, because you can configure SSH connections in `~/.ssh/config`, thus using the specified host will call in all the options expressed there. For example, having a `~/.ssh/config` with

```conf
Host client_X_staging
  Hostname 79.99.8.94
  User welaika
  Port 1337
  ProxyCommand ssh code -W %h:%p
```

you can fill `movefile.yml` just like this

```yml
staging:
  ssh:
    host: client_X_staging
```

____


```yaml
production:
  ftp:
    user: "user"
    password: "password"
    host: "host"
    passive: true
    scheme: "ftps" # default "ftp"
```

> mandatory keys: user, password, host

The only note about these options is about `scheme`: it defaults to `ftp` and the only alternative option is `ftps`. `passive` can be `true` or `false` based on your hosting.

Please note that having `password` as mandatory key, makes this configuration security sensitive, thus risky to be put on a Git repository.

***



```yaml
production:
  hooks: # Remote hooks won't work with FTP
    push:
      before:
        local:
          - 'echo "Do something locally before push"'
        remote:
          - 'echo "Do something remotely before push"'
      after:
        local:
          - 'echo "Do something locally after push"'
        remote:
          - 'echo "Do something remotely after push"'
    pull:
      before:
        local:
          - 'echo "Do something locally before pull"'
        remote:
          - 'echo "Do something remotely before pull"'
      after:
        local:
          - 'echo "Do something locally after pull"'
        remote:
          - 'echo "Do something remotely after pull"'
```

> Entire `hooks` section in optional
>
> @since 2.4

`hooks` are separated in 2 groups: `push` and `pull`. Each group of commands will be evaluated while performing the matching action (`wordmove push`/`wordmove pull`).

Hooks will ignore what you will push or pull: they will be evaluated if you do `wordmove push --all` as much as you'd have done `wordmove push --themes`. I think making this more configurable would ends in an unusable mess of configurations.

Each group of hooks split itself in two subgroups: `before` and `after`. Commands brought by these groups will be executes at the matching timing: before pushing/pulling or after have pushed/pulled.

The deeper and last split is between `local` and `remote`. This the environment where the commands will run. `remote` environment will obviously be the one where the configuration is contained.

Remote hooks can't run over FTP; you will be warned if you'll try to do that.

It's redundant to say, but: `hooks` cannot be configured in the `local` environment.

You can read more about hooks on the dedicated [wiki page](https://github.com/welaika/wordmove/wiki/Hooks).

## YAML tips

### Aliases

Since Wordmove 2.2.0, you can take advantage of some YAML features such as aliases to avoid some config blocks duplication. See the example above:

```yaml
default: &default # Default environment anchor for future reference
  vhost: "http://example.com"
  wordpress_path: "/var/www/your_site"
  paths: &paths # Paths anchor
    wp_content: "../app"
    plugins: "../app/plugins"
    mu_plugins: "../app/mu-plugins"
    uploads: "../app/uploads"
    languages: "../app/languages"
    themes: "../app/themes"
  database: &db # Database anchor
    host: localhost
    user: username
    password: password
    name: database
  ssh: &ssh # SSH anchor
    host: server
    user: foo

staging:
  <<: *default # Reference to the default environment hash, will be merged with sub keys
  vhost: http://staging.foo.com
  database:
    <<: *db # Reference the database hash
    name: db_staging
  ssh:
    <<: *ssh # Reference the ssh hash
    user: foobar

production:
  <<: *default
  vhost: http://www.foo.com
  database:
    <<: *db
    user: bar
    name: db_production
```

### Code interpolation

`movefile.yml` is a YAML file, but it is parsed as an ERB template before being cruched and transformed into an object. This means that you can add dynamic and programmatic behaviours to your config. The language beneath is Ruby, but there are some scenarios where Ruby could be transparent or very easy to use at least.

I'm leaving as example one of the conventions we use in weLaika, in order to easily move a project between different developers.

Everyone in our team has an export in his own shell config:

```fish
set --export --global WORDPRESS_WORKS_PATH "$HOME/dev" # Wordmove automagic dev path
```

This is in `fish`, but in `bash` should be something similar to

```bash
export WORDPRESS_WORKS_PATH="$HOME/dev"
```

if I still remember 😉 

Now take a look to our `movefile.yml`:

```yml
global:
  sql_adapter: "wpcli"

local:
  vhost: "http://localhost:8080"
  wordpress_path: "<%= ENV['WORDPRESS_WORKS_PATH'] %>/project_name"
```

Guess what? My `wordpress_path` will end to be "/Users/fuzzy/dev/project_name".

`<% %>` are ERB's opening and closing tags.
`<%=` opens a printing tag, so the output will be `echo`ed into the file.
`ENV` is a Ruby Class which acts like a hash-like accessor for environment variables, just like it was an Array.

Easy and convenient, isn't it? Read more about ERB [here](https://puppet.com/docs/puppet/5.3/lang_template_erb.html) and more about `ENV` [here](http://ruby-doc.org/core-2.4.2/ENV.html)