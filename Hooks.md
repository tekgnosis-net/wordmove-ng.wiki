Wordmove has 8 hooks which will be called if populated with commands. This is how they are represented in the `movefile.yml`:

```yml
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

Hooks are optional. You can remove the entire `hooks` key from `movefile.yml` or you can configure just the hooks you need, erasing the others.

Each hook want a sequence - which is the YAML representation of and array - of commands.

Commands **must be quoted**. Prefer single quote, since double quotes are often used inside the command self. If you won't quote commands, they will easily break our toy :)

Hooks are under the vigilance of the `doctor` command, so you can `wordmove doctor` to check their formal validation.

## Why hooks, by examples

Feel free to populate this section with yours.

```yml
hooks:
  push:
    before:
      local:
        - 'npx webpack' # run webpack to build frontend
        - 'rm -rf ./tmp/*' # blank local temp directory
    after:
      remote:
        - 'wp rewrite flush' # you know that :)
        - 'wp option set blog_public 0' # hide WP from search engine on staging
        - 'bash ./scripts/slack_notify.sh' # notify colleagues/customers on Slack/Ryver chat
```

## Credits

All started a long time ago in the feature request [#143](https://github.com/welaika/wordmove/issues/142), opened by @joeguilmette :) Open source not always follows our expectations or timing needs, but participating and make proposals is always inspirational. Thank you Joe!
