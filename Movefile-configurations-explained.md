First of all: **Movefile** is a YAML file. If you really have no idea take a look at [this cookbook](http://yaml.org/YAML_for_ruby.html). It is abused in the ruby world, but YAML is used as well in the PHP frameworks world.

Just one recommendation before the rude doc

## 2 space indentation delines the data structure!
## It's not optional nor coincidental! 

If this is clear, let's go.

### First level keys: the environments

```yaml
local:
  ...
production:
  ...
```

These are the default first level keys and denotes your environments. `local` is mandatory. `production` is a convention for naming the remote env, but you can rename it as you like:

```yaml
local:
  ...
mycoolremotehost:
  ...
```

You can add as many new environments as you need:

```yaml
local:
  ...
test:
  ...
production:
  ...
```

More about environments can be found in the wiki article [Multiple environments explained](https://github.com/welaika/wordmove/wiki/Multiple-environments-explained)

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
````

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
    port: "3306"
    charset: "utf8"
```

> mandatory keys are: name, user, password, host

Here we point to our local database; I think it self-explaining. In exotic situations you can alter `port` and `charset` to suite your needs, otherwise we'll use the default as per the above snippet