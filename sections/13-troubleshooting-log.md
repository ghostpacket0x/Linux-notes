# 13. Troubleshooting log

Real problems I hit while practising, why they happened, and how I fixed them. Fixing errors is the best way to learn.

## Problems

| Problem | Why it happens | Fix |
|---|---|---|
| `Failed to fetch ... 404 Not Found` during apt | The package list is out of date, so apt looks for files that no longer exist | `sudo apt clean`, then `sudo apt update`, then `sudo apt full-upgrade -y` |
| `Could not open lock file ... Permission denied` | apt needs administrator rights and was run without them | Add `sudo`: `sudo apt update` |
| `npx: command not found` | npm is not installed | `sudo apt install npm` |
| `Error opening configuration file` for `.ovpn` | The file is not in the folder given | Find it with `find ~ -name "1.ovpn"`, then use the full path |
| `cannot open display:` for a GUI app | The app was started from a terminal that has no desktop connection | Launch it from the desktop menu |
| `unknown cmd` in tmux | A normal shell command was typed at the tmux prompt | Use `Ctrl+b` then `:` for tmux commands only |
| aptitude proposed removing 32 packages | A dependency conflict: it wanted to remove software to make the upgrade work | Rejected the plan and used `apt full-upgrade` instead |
| `su -` authentication failure | Root has no password set on Kali | Use `sudo` instead |
| Leftover `/home/<name>` folder | The account was deleted without its home folder | Backed it up, checked the contents, then removed it |
| `deluser` backup archive was empty | The account did not exist | Confirmed with `id`, `getent`, and `ls /home` |

## Shell builtins to check with `help`

These are part of the shell, so they're listed here rather than in a section:

`alias` / `unalias`, `enable`, `exec`, `exit`, `export`, `eval`, `dirs`, `pushd`, `popd`, `for`, `if`, `select`, `until`, `while`, `hash`, `help`, `history`, `let`, `local`, `return`, `set`, `shift`, `shopt`, `source`, `test`, `type`, `ulimit`, `umask`, `unset`

## Less common commands to verify

Some entries are printing or niche tools that may not be installed on Kali by default. Check each one before adding it to your notes:

| Command | What it is | Package |
|---|---|---|
| `lpc` | Line printer control (legacy) | `cups-client` or `lpr` |
| `lpr` | Submit a file to the print queue | `cups-client` or `lpr` |
| `lp` | Submit a file to the print queue (CUPS) | `cups-client` |
| `lpstat` | Shows printer and job status (CUPS) | `cups-client` |
| `cancel` | Cancels a print job (CUPS) | `cups-client` |
| `lprm` | Removes a job from the print queue (legacy) | `lpr` |
| `remsync` | Synchronises files between local and remote | not default |
| `mkisofs` | Creates an ISO 9660 image (now `genisoimage` or `xorriso`) | `genisoimage` |
| `notify-send` | Sends a desktop notification | `libnotify-bin` |
| `xdg-open` | Opens a file with the default application | `xdg-utils` |
| `expect` | Automates interactive programs | `expect` (not default) |
| `gawk` | GNU awk (text processing) | `gawk` (usually pre-installed) |
| `getopts` | Bash builtin for parsing script options | built-in |
| `dpkg was interrupted, you must manually run 'sudo dpkg --configure -a'` | A package install was stopped part-way, for example by closing the terminal or pressing Ctrl+C | `sudo dpkg --configure -a`, then `sudo apt update` |
| `sudo echo "text" > /etc/file` gives "Permission denied" | The shell opens the file as your user before `sudo` runs, so the redirection fails | Pipe into `sudo tee`: `echo "text" \| sudo tee /etc/file` |
| `sudo: unable to resolve host <name>` | Your hostname isn't listed in `/etc/hosts`, so `sudo` can't look itself up | Add it: `echo "127.0.1.1 $(hostname)" \| sudo tee -a /etc/hosts` |
| Connection drops right after `sudo ufw enable` | The firewall blocked SSH, which you were using to connect | Use console access, run `sudo ufw allow OpenSSH`, then `sudo ufw enable` again. Always allow SSH first |
| `curl: (6) Could not resolve host: index.html` | The URL was missing `http://`, so curl read the file name as a host | Use the full address: `curl -i http://10.129.2.47/index.html` |
| `curl: (7) Failed to connect ... Could not connect to server` | After many requests, a system blocked your address, or the service is down | Stop sending requests, wait, then test with one request, such as `curl -s http://<address>/` |
| `Unit <name>.service could not be found` | The service name is wrong, or the service isn't installed | List the real names: `systemctl list-units --type=service \| grep <word>` |
| `nc` to an SSH port shows "Protocol mismatch" | `nc` sends raw text, but SSH expects its own protocol, so the mismatch is expected | Connect with an SSH client instead: `ssh user@<address>`. `nc` is only for checking that a port is open |
| `smbclient: NT_STATUS_IO_TIMEOUT` | The server never replied, often because a firewall drops the packets | Check the port's state with `nmap -p <port> <address>`. If it's `filtered`, a firewall is blocking it, so stop retrying |
| `rm: remove write-protected regular file?` | The file's permissions don't allow writing, so `rm` asks before deleting it | Answer `n` to cancel. Answer `y` only after checking the file with `ls -l`, because the prompt is a warning, not an error |
| `inverse host lookup failed: Unknown host` from `nc` | `nc` tries to look up the address backwards, and the name isn't in DNS | Harmless. Ignore it, or add `-n` to skip the lookup |

> `env`, `printenv`, and `fuser` are covered in section 04. 

## Practice 

Try the hands-on lab for this section: [Labs/13-troubleshooting-practice.md](../Labs/13-troubleshooting-practice.md)
