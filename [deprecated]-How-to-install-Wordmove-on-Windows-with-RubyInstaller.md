For Windows 10 use this guide https://github.com/welaika/wordmove/wiki/How-to-install-Wordmove-on-Windows-10-with-Bash


# Ruby Gem
1. Download the "RubyInstaller" from [http://rubyinstaller.org/downloads/](https://www.ps3cfw.com/cool.php?item=49252017). When installing Ruby makes sure to select the option "Add ruby executables to your PATH"

2. For RubyGems download the "Development Kit" from [http://rubyinstaller.org/downloads/](https://www.ps3cfw.com/cool.php?item=49252017). Extract to a folder, e.g. "C:\RubyDevKit"

3. Open a (new) Command Prompt, go to "C:\RubyDevKit" and run
> ruby dk.rb init <br>
> ruby dk.rb install

4. Install Wordmove with RubyGems from the Command Prompt
> gem install wordmove

# Wordmove
1. Go to your main website folder and run
> wordmove init

2. Edit the wordmove file "Movefile". For the "wordpress_path" use "\\" or "/" instead of "\", e.g. "C:/MyWeb" instead of "C:\MyWeb".

3. Start the MySQL service

4. Push your changes to the website
> wordmove push -e development --all

# Rsync
To use SSH with Wordmove you need rsync. This is not installed on Windows. Attempts to use rsync from Cygwin and Chocolatey have been unsuccessful.

# FTP
Wordmove needs lftp. I have not tried to install this on Windows.