**wordmove requires lftp.** _(In order to work over FTP connections)_

`lftp` has a *lot of* dependencies and is very hard to install in OSX Yosemite.

There are several installation guides on the Internet, but many do not work in all OSX environments.

I suggest this (tested and working):

1. Install Xcode from : https://developer.apple.com/xcode/downloads/
1. Go to terminal
1. Install homebrew : 
    `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
1. Apply homebrew doctor : 
    `brew doctor`
1. Install lftp : 
    `brew install lftp`

That's all folks!!!

**P.S.** : sometimes, lftp installation will fail with the follwing error: `Fatal error: Certificate verification: subjectAltName does not match`

In this case, I suggest this:

1. Go to terminal
1. Create a lftp path : `mkdir ~/.lftp`
1. Create a configuration file for lftp : `nano ~/.lftp/rc`
1. Disable certificate verification writing : `set ssl:verify-certificate no`
1. Save ( ^o e ^x )
1. Exit terminal

