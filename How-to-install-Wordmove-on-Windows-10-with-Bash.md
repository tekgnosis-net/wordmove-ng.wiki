# Install WSL (Windows Subsystem for Linux)

Open PowerShell as administrator and run

```
wsl --install
```

then reboot, open the Ubuntu app from the Start menu and create a Linux user. Everything below happens inside that shell.

# Install the tools and wordmove-ng

```bash
sudo apt update
sudo apt install -y ruby-full build-essential rsync gzip openssh-client mariadb-client
sudo gem install wordmove-ng
```

Ruby 3.0 or newer is required; Ubuntu 22.04 and later ship a suitable one. Install WP-CLI as per https://wp-cli.org/#installing.

# SSH keys

```bash
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub
```

Add the public key to your host's SSH settings (for example in the hosting control panel). Keys live inside the Linux filesystem; from Windows Explorer it is reachable as `\\wsl$\Ubuntu\home\LINUX_USERNAME\.ssh`.

# movefile.yml

Two things to consider:

- Paths must be Linux paths: `C:\` becomes `/mnt/c/` and backslashes become forward slashes.
- To connect to a MySQL server running on Windows use `127.0.0.1` as host, not `localhost`.

```yaml
local:
  wordpress_path: "/mnt/c/PATH_TO_WORDPRESS/"
  database:
    host: "127.0.0.1"
```

Files under `/mnt/c` all appear with permissions `777`. To get sane permissions on the server (755 for folders, 644 for files) use:

```yaml
ssh:
  rsync_options: "--chmod=Du=rwx,Dgo=rx,Fu=rw,Fgo=r"
```

# Use wordmove-ng

```bash
cd /mnt/c/PATH_TO_WORDPRESS/
wordmove-ng doctor
wordmove-ng push -e production --all
```
