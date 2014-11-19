**Word move require lftp.**

lftp have a *lot of* dependencies and is very hard install all in mac osX yosemite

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