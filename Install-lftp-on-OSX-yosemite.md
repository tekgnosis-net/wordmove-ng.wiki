**wordmove require lftp.** _(In order to work over FTP connections)_

lftp have a *lot of* dependencies and is very hard install it in mac osX yosemite

In internet can find several ways to install, but many do not work in all osX installation.

I suggest this (tested and working)

1. install Xcode from : https://developer.apple.com/xcode/downloads/
1. go to terminal
1. install homebrew : 
    `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
1. apply homebrew doctor : 
    `brew doctor`
1. install lftp : 
    `brew install lftp`

that's all folks!!!

**P.S.** : sometime lftp do `Fatal error: Certificate verification: subjectAltName does not match`

I suggest this : 

1. go to terminal
1. create a lftp path : `mkdir ~/.lftp`
1. create a configuration file for lftp : `nano ~/.lftp/rc`
1. disable certificate verification writing : `set ssl:verify-certificate no`
1. save ( ^o e ^x )
1. exit from terminal

