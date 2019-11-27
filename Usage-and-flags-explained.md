These are the CLI's integrated help. Go to bottom of page to read flags explanation.

```
> wordmove help
Commands:
  wordmove --version, -v   # Print the version
  wordmove doctor          # Do some local configuration and environment checks
  wordmove help [TASK]     # Describe available tasks or one specific task
  wordmove init            # Generates a brand new Movefile
  wordmove list            # List all environments and vhosts
  wordmove pull            # Pulls WP data from remote host to the local machine
  wordmove push            # Pushes WP data from local machine to remote host
```

***


```
> wordmove help doctor
Usage:
  wordmove doctor

Do some configuration and environment checks
```

The `doctor` will check peer dependencies in your local environment, including connection to the local database using credentials from `movefile.yml`.

The most important task it execute is a formal validation of your `movefile.yml` using schemas defined [here](https://github.com/welaika/wordmove/tree/master/lib/wordmove/assets). We will keep a close eye on schemas definition, in order to be sure they cover all the expected use cases.

This command is useful to debug environmental problems and it should always be used before opening an issue. If the `doctor` reports you an error, be sure to report it in your issue too.

***

```
> wordmove list
```

Prints a list of all environments configured in `movefile.yml` with their respective URL (`vhost` key).

***

```
⟩ wordmove help push
Usage:
  wordmove push

Options:
  -w, [--wordpress], [--no-wordpress]
  -u, [--uploads], [--no-uploads]
  -t, [--themes], [--no-themes]
  -p, [--plugins], [--no-plugins]
  -m, [--mu-plugins], [--no-mu-plugins]
  -l, [--languages], [--no-languages]
  -d, [--db], [--no-db]
  -v, [--verbose], [--no-verbose]
  -s, [--simulate], [--no-simulate]
  -e, [--environment=ENVIRONMENT]
  -c, [--config=CONFIG]
      [--debug], [--no-debug]
      [--no-adapt], [--no-no-adapt]
      [--all], [--no-all]

Pushes WP data from local machine to remote host
```

***

```
⟩ wordmove help pull
Usage:
  wordmove pull

Options:
  -w, [--wordpress], [--no-wordpress]
  -u, [--uploads], [--no-uploads]
  -t, [--themes], [--no-themes]
  -p, [--plugins], [--no-plugins]
  -m, [--mu-plugins], [--no-mu-plugins]
  -l, [--languages], [--no-languages]
  -d, [--db], [--no-db]
  -v, [--verbose], [--no-verbose]
  -s, [--simulate], [--no-simulate]
  -e, [--environment=ENVIRONMENT]
  -c, [--config=CONFIG]
      [--debug], [--no-debug]
      [--no-adapt], [--no-no-adapt]
      [--all], [--no-all]

Pulls WP data from remote host to the local machine
```

***

### Push/Pull flags explanation
Flags gives you the control on which folders/components will be pushed/pulled

##### -w, [--wordpress]
Consider the Wordpress core. Ignore `wp-content` folder

##### -u, [--uploads]
Consider `wp-content/upload`

##### -t, [--themes]
Consider `wp-content/themes`

##### -p, [--plugins]
Consider `wp-content/plugins`

##### -m, [--mu-plugins]
Consider `wp-content/mu-plugins`

##### -l, [--languages]
Consider `wp-content/languages`

##### -d, [--db]
Consider the database

##### -v, [--verbose]
Print more info on screen

##### -s, [--simulate]
Do not execute transfers

##### -e, [--environment=ENVIRONMENT]
Set the remote environment when multiple are defined inside the `movefile.yml`
E.g.: `wordmove push -e production -d`

##### -c, [--config=CONFIG]
Declare an alternate config name. The path/filename will be treated as relative to the directory from where the command was invoked and anyway inside the project's root. Is not possible to declare a path outside the project root at the moment.

##### [--no-adapt]
_add description_

##### [--all]
Consider all the folders and the DB (do a full copy)

##### [--no-*]
Negation flags negate the operation on a specific component fo the CMS. They are used in combination with `--all` flag in order to operate on all components, but the negated ones.
You can use multiple negation flags in a single command.

E.g.:

```
wordmove push --all --no-db -e production
```

Will mirror all your site, but will not push the database.

```
wordmove push --all --no-db --no-wordpress -e production
```

Will mirror all your site, but the database and `wp-content/plugins` and so on.

##### [--debug]
When you use `--debug` with `pull` or `push` command with FTP,
wordmove will not delete the output file and will print the path of it.
In this way you can open it and inspect is there was any error with the
PHP libraries we use to import/export the database via FTP