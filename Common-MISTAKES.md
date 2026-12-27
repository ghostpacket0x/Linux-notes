# Common Mistakes

Most Linux problems come from a small number of habits. Each entry below says what goes wrong, why it happens, what to do instead, and where the notes cover it.

## Deleting the wrong thing

**`rm -rf` with the wrong path.** Typing a space in the wrong place, or using a variable that's empty, can turn `rm -rf "$DIR/"` into `rm -rf /`.
- **Instead:** run `ls` on the path first, and use `rm -ri` to confirm each file. Quote your paths.
- **See:** [Files and navigation](sections/01-files-and-navigation.md)

**Unquoted names with spaces.** `rm my file.txt` is read as two names, `my` and `file.txt`, so it deletes two files you didn't mean to touch.
- **Instead:** quote names with spaces: `rm "my file.txt"`.
- **See:** [Files and navigation](sections/01-files-and-navigation.md)

**`rm *` without checking.** The `*` expands to every visible file in the folder before `rm` runs, so it removes all of them. Hidden files (names starting with a dot) aren't matched.
- **Instead:** run `ls *` first to see exactly what matches.
- **See:** [Files and navigation](sections/01-files-and-navigation.md)

**`find ... -delete` or `-exec rm` without a preview.** Once the command runs, the matches are gone.
- **Instead:** run the `find` on its own first to check the list, then add the delete action.
- **See:** [Finding interesting files](sections/22-finding-interesting-files.md)

**`rsync --delete` without a dry run.** It removes files from the destination that aren't in the source, so a wrong source path can wipe a backup.
- **Instead:** always add `--dry-run` first and read the output.
- **See:** [Archives and rsync](sections/03-archives-and-rsync.md), [Backups and recovery](sections/24-backups-and-recovery.md)

**Formatting the wrong disk.** `mkfs` erases a partition completely, and device names such as `sdb` can change after a reboot.
- **Instead:** check the device with `lsblk -f` right before formatting, and confirm its size and label.
- **See:** [Disks and mounts](sections/27-disks-and-mounts.md)

**`dd` writing to the wrong device.** `dd if=... of=/dev/sdX` overwrites a whole disk, with no confirmation and no undo. It's one of the most damaging mistakes on Linux.
- **Instead:** run `lsblk` and confirm the target is the device you mean before you press Enter. Never use `dd` on a disk you haven't identified.
- **See:** [Disks and mounts](sections/27-disks-and-mounts.md)

## Overwriting files

**Using `>` when you meant `>>`.** `>` replaces the file's contents without asking.
- **Instead:** use `>>` to add to a file, and `ls` to check whether the file already exists.
- **See:** [Viewing and editing text](sections/02-text-and-viewing.md)

**Using `sudo` with a redirection.** `sudo echo "x" > /etc/file` fails, because the shell opens the file as your user before `sudo` runs.
- **Instead:** pipe into `sudo tee`: `echo "x" | sudo tee /etc/file`.
- **See:** [Viewing and editing text](sections/02-text-and-viewing.md)

**`cp` or `mv` replacing an existing file.** Both overwrite the destination without asking.
- **Instead:** use `cp -i` or `mv -i` when the target might already exist.
- **See:** [Files and navigation](sections/01-files-and-navigation.md)

**Extracting an archive over existing files.** `tar -xzf` overwrites files that already have the same names.
- **Instead:** extract into a new folder with `-C restore/`, then compare.
- **See:** [Archives and rsync](sections/03-archives-and-rsync.md)

## Editing files

**Getting stuck in `vim`.** In normal mode, keys edit text rather than typing it. `dd` deletes a line, and `x` deletes a character.
- **Instead:** press `Esc`, then type `:q!` to quit without saving, or `:wq` to save and quit. Press `i` only when you want to type.
- **See:** [Viewing and editing text](sections/02-text-and-viewing.md)

## Permissions

**`chmod -R 777`.** It gives everyone full access, which hides the real problem and creates a security hole.
- **Instead:** find out who needs access, and grant only that. Most problems need `644` for files and `755` for folders.
- **See:** [Permissions and ownership](sections/16-permissions-and-ownership.md)

**Creating root-owned files with `sudo`.** Running `sudo tar` or `sudo nano` in your home folder leaves files that only root can change.
- **Instead:** run the command as your user when you can, and fix ownership with `sudo chown` if it's already happened.
- **See:** [Permissions and ownership](sections/16-permissions-and-ownership.md)

## SSH and remote access

**Locking yourself out by editing `sshd_config`.** A wrong option, or disabling passwords before key login works, can end your access.
- **Instead:** keep a session open, test with `sudo sshd -t`, and log in with a key in a second terminal before you close the first.
- **See:** [Server basics on Debian and Ubuntu](sections/30-server-basics-debian-ubuntu.md), [SSH keys and configuration](sections/18-ssh-keys-and-config.md)

**Enabling the firewall without allowing SSH first.** This can cut off your own remote session.
- **Instead:** run `sudo ufw allow OpenSSH` before `sudo ufw enable`.
- **See:** [Firewall basics](sections/20-firewall-basics.md)

**Taking a network interface down remotely.** `ip link set <interface> down` can cut your connection immediately.
- **Instead:** do it only with console access, or on a VM you can reach another way.
- **See:** [Interfaces, routing, and DNS](sections/31-interfaces-routing-and-dns.md)

## Services and scripts

**Forgetting `daemon-reload` after editing a unit file.** systemd keeps running the old version until it reloads.
- **Instead:** run `sudo systemctl daemon-reload` after every change to a `.service` file.
- **See:** [Services and logs](sections/10-services-and-logs.md)

**Relying on aliases in scripts.** Scripts don't read your aliases, so a command that works in your terminal can fail in a script.
- **Instead:** use the full command or a function inside the script.
- **See:** [Environment variables and PATH](sections/23-environment-variables-and-path.md)

**Putting `.` in PATH.** It lets a program in the current folder run instead of a system command with the same name.
- **Instead:** keep `.` out of PATH, and check it with `echo $PATH`.
- **See:** [Environment variables and PATH](sections/23-environment-variables-and-path.md)

**Cron jobs that work in the terminal but not in cron.** Cron has a smaller environment, so commands can't be found.
- **Instead:** use full paths in cron entries, and send output to a log file.
- **See:** [Cron and scheduled tasks](sections/19-cron-and-scheduled-tasks.md)

## Packages and updates

**Running `apt upgrade` without `apt update`.** The package list is out of date, so the upgrade may do nothing or fail.
- **Instead:** run `sudo apt update` first, then the upgrade.
- **See:** [Packages](sections/09-packages.md)

**Interrupting `apt` or `dpkg`.** Closing a terminal or pressing `Ctrl+C` mid-install can leave packages half-configured.
- **Instead:** run `sudo dpkg --configure -a` to finish the job, then `sudo apt update`.
- **See:** [Packages](sections/09-packages.md)

## Git and secrets

**Committing a password or key.** Once pushed, it stays in the history even if you delete the file later.
- **Instead:** add secret files to `.gitignore` before you create them, and treat any leaked secret as compromised. Change it.
- **See:** [Git basics](sections/25-git-basics.md)

**Using `git reset --hard` without checking.** It discards uncommitted changes for good.
- **Instead:** run `git status` and `git diff` first, and save anything important before you reset.
- **See:** [Git basics](sections/25-git-basics.md)

## Containers and groups

**Adding yourself to the `docker` group without understanding it.** That group is effectively root access on the host.
- **Instead:** add only accounts you trust, and understand the risk first.
- **See:** [Docker basics](sections/26-docker-basics.md)

## Processes and output

**Killing the wrong PID.** A PID from an old `ps` output can belong to another process now.
- **Instead:** check with `ps -p <PID>` right before you run `kill`.
- **See:** [Processes and system information](sections/04-processes-and-system.md)

**Killing a process too early.** `kill -9` gives the process no time to save its work or clean up.
- **Instead:** try `kill <PID>` first, wait a few seconds, and use `kill -9` only when it doesn't stop.
- **See:** [Processes and system information](sections/04-processes-and-system.md)

**Mistaking "Permission denied" for a broken command.** Usually it means you need `sudo`, or the file's permissions are wrong.
- **Instead:** read the full error, then check with `ls -l` and `id`.
- **See:** [Troubleshooting log](sections/13-troubleshooting-log.md)

## Running untrusted things

**Running a script or `.deb` file you don't understand.** Both run with the permissions you give them, and `sudo` makes that more dangerous.
- **Instead:** read the script first with `cat`, and download packages only from sources you trust.
- **See:** [Bash scripting basics](sections/21-bash-scripting.md), [Packages](sections/09-packages.md)

**Trusting a command copied from the internet.** Some commands pipe a download straight into a shell, so you can't read it first.
- **Instead:** download the file, read it, then run it.
- **See:** [Reading manuals and docs](sections/28-reading-manuals-and-docs.md)

## Notes

- If you make one of these mistakes, write it in the [Troubleshooting log](sections/13-troubleshooting-log.md) so you remember it.
- Test risky commands in a practice folder or on a test VM first.
