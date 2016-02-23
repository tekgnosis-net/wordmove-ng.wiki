Welcome to the contributor guide. If you can't find important information you're welcome to edit this page or open a discussion issue to talk with maintainers.

In this guide you'll find informations about:
* [Development](#development)
* [Bug reporting](#bug-reporting)
* [Maintainer tasks](#maintainer-tasks)

### Development

#### Get Wordmove

* fork wordmove
* clone your own repo
* be sure to check-out the right branch, usually `master`

##### Installing Ruby

(_OSX to paragraph's bottom_)

To install ruby, please, use [rbenv](https://github.com/rbenv/rbenv) 

```fish
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
cd ~/.rbenv && src/configure && make -C src
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
~/.rbenv/bin/rbenv init
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
```

Restart your shell.

> Note: `cd ~/.rbenv && src/configure && make -C src` could fail, but it wouldn't be a problem. Refer to the `rbenv`'s [installation guide](https://github.com/rbenv/rbenv#basic-github-checkout) for in depth explanations.

```fish
cat .ruby-version | rbenv install
cat .ruby-version | rbenv global
gem install bundler
rbenv rehash
```

> Please note that `2.3.0` is the latest stable version at the time of writing. Please edit as you need.

You've done it!

If you're on **OSX** the story is even shorter:

```fish
brew update
brew install rbenv
rbenv init 
cat .ruby-version | rbenv install
cat .ruby-version | rbenv global
eval "$(rbenv init -)"  # or restart your shell afer having added this line to your ~/.(bash|zsh|fish)rc file
gem install bundler
rbenv rehash
```


___

##### Contribute

* run `bundle install` to install gem dependencies
* `rbenv rehash` in order to have new executables from installed gems
* `git checkout -b my_feature_or_fix_name`
* code, commit, push and send a pull request on GitHub

> Version bump is considered to be a maintainer's task, so please let them do it or ping them if you think it should be important to introduce a version bump.

___

##### Test Wordmove

Wordmove is a bit tested. We _require_ that pull requests does not break tests launched by the CI.
In order to launch tests on you dev machine

```fish
rake
```

The command will launch the test suite - written with RSpec - and the rubocop linter.

> At the moment the CI ins't launching the linter, but it will soon, so please listen to its reproves :)

In order to use the gem locally

```fish
gem build wordmove.gemspec
gem uninstall wordmove    # just in case
gem install wordmove*.gem
rbenv rehash
```

Now you should have it installed. Try it out with `wordmove --version`

### Bug reporting

Wordmove is an hard piece of software to debug and it is used by many users with many different environments - Windows also, even if it isn't officially supported by the dev team.

So *please*, help all the community writing some crucial informations and posting well formatted code. Inspirational pseudo-rules:

* OS
* Ruby version
* Wordmove version
* Are you using system Ruby, rbenv or RVM?
* Describe at your best the action you required to Wordmove: push/pull, ftp/ssh
* Past your full or partial `Movefile` if you think it could be useful
* If you paste code or the STDOUT log/trace **format them**. If it sound as a joke I swear I'm serious: use GitHub's Markdown syntax to keep things readable if you'd to discuss your problem with the community.
* Label the issue if you can

As a general advise: we tend to not support Wordmove's versions older than the latest stable. We'd appreciate your help opening an in depth report if you'd find that older version are working better for you. The _downgrade_ path is risky in the mid-term.

Thank you all for your support and for the love <3

### Maintainer tasks

...