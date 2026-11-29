# 30. Server basics on Debian and Ubuntu

A server is a machine that runs services for other machines, such as a web server or an SSH host. Most Linux servers run Debian or Ubuntu, and Kali is built on Debian too. This section covers setting up a minimal server and making it harder to break into.

Do all of this on a **test VM you own**, not on your main machine. Keep a second terminal session open while you change SSH settings, so you can fix a mistake before you lose access.

## Checking the system

| Command | What it does | Example |
|---|---|---|
| `cat /etc/os-release` | Shows the distribution and version | `cat /etc/os-release` |
| `uname -r` | Shows the kernel version | `uname -r` |
| `hostnamectl` | Shows the host name, OS, and kernel together | `hostnamectl` |
| `timedatectl status` | Shows the time, time zone, and whether the clock is synced | `timedatectl status` |
| `df -h` and `free -h` | Shows disk and memory use (section 5 and section 4) | `df -h` |

Set the host name with `sudo hostnamectl set-hostname <name>`.

## Updating

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install unattended-upgrades
```

`unattended-upgrades` installs security updates automatically. Turn it on with `sudo dpkg-reconfigure -plow unattended-upgrades`.

## Creating an admin user

Don't use root for daily work. Create a user and give it `sudo` rights:

```bash
sudo adduser alex
sudo usermod -aG sudo alex
```

Log in as that user and confirm it works with `sudo -v` before you go further.

## Key-based SSH login

Passwords can be guessed, so use a key (section 18). From your own machine:

```bash
ssh-copy-id alex@<server-ip>
ssh alex@<server-ip>
```

Log in with the key before you change anything else. If it doesn't work, fix that first.

## Hardening SSH

Edit the SSH server config with care:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo nano /etc/ssh/sshd_config
```

Set these lines:

```
PermitRootLogin no
PasswordAuthentication no
```

Check the file for mistakes before you restart the service:

```bash
sudo sshd -t
sudo systemctl reload ssh
```

`sshd -t` prints nothing when the config is valid. If it reports an error, fix it before reloading. Keep your existing session open until you've logged in again in a new terminal.

## Checking what's listening

Every open port is a way in, so check what's running:

| Command | What it does | Example |
|---|---|---|
| `sudo ss -tulpn` | Lists listening ports and their programs | `sudo ss -tulpn` |
| `systemctl list-units --type=service --state=running` | Lists running services | `systemctl list-units --type=service --state=running` |
| `sudo systemctl disable --now <service>` | Stops and disables a service you don't need | `sudo systemctl disable --now avahi-daemon` |

Turn off anything you don't use, and check again after each change.

## Firewall

Allow SSH before you turn the firewall on, or you may lock yourself out:

```bash
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

For the full firewall commands, see section 20.

## Logs

| Command | What it does | Example |
|---|---|---|
| `sudo journalctl -u ssh --since "1 hour ago"` | Shows recent SSH activity | `sudo journalctl -u ssh --since "1 hour ago"` |
| `sudo grep "Failed password" /var/log/auth.log` | Finds failed logins, on systems that write `auth.log` | `sudo grep "Failed password" /var/log/auth.log` |

See section 17 for more on reading logs.

## Notes

- Test every change on a test VM first, then repeat it on a server you care about.
- Keep backups of config files before you edit them (section 24).
- Don't expose a test VM to the internet. Use it only on your local network or inside your lab.

## Practice

Try the hands-on lab for this section: [Labs/31-server-basics-practice.md](../Labs/31   -server-basics-practice.md)
