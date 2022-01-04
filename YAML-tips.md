# Tips and tricks for the most demanding

## Aliases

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

## Code interpolation

`movefile.yml` is a YAML file, but it is parsed as an ERB template before being crunched and transformed into an object. This means that you can add dynamic and programmatic behaviors to your config. The language beneath is Ruby, but there are some scenarios where Ruby could be transparent or very easy to use at least.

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

> Read more about environment variables and how to conveniently set them within the `.env` at https://github.com/welaika/wordmove/wiki/Environment-variables

### Using local variables with interpolations

You can declare and assign values to arbitrary variables anywhere. In the following example we declare the `prod_wp_path` at the very beginning of `production` section in `movefile.yml` in order to use it both in `production.wordpress_path` and `hooks.pull.after.remote` command. Notice that in order to use `wp core version` command we have to move inside the WordPress root before; this way we DRY up our config.

```yml
global:
  sql_adapter: 'wpcli'

local:
  vhost: "http://localhost:8080"
  wordpress_path: "<%= ENV['WORDPRESS_WORKS_PATH'] %>/sshwordmove" # use an absolute path here

  database:
    [...]

production:
  <% prod_wp_path = "/home/sshwordmove/sshwordmove.welaika.com" %>
  vhost: "http://sshwordmove.welaika.com"
  wordpress_path: <%= prod_wp_path %> # use an absolute path here

  database:
    [...]

  exclude:
    [...]

  ssh:
    [...]

  hooks:
    pull:
      after:
        remote:
          - 'cd <%= prod_wp_path %> && wp core version'
```