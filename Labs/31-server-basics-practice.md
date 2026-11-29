# Lab 31: Server basics on Debian and Ubuntu

**Goal:** check a test server, create an admin user, set up key-based login, disable password login, and check which ports are open. Run this only on a test VM you own, and keep a second session open the whole time.

**Linked section:** [30 Server basics on Debian and Ubuntu](../sections/30-server-basics-debian-ubuntu.md)

## Steps

On the test VM, check the system and the open ports:

```bash
cat /etc/os-release
sudo ss -tulpn
```

Create an admin user, then log in as that user in a second terminal:

```bash
sudo adduser lab-admin
sudo usermod -aG sudo lab-admin
```

From your main machine, copy a key to the test VM and log in with it:

```bash
ssh-copy-id lab-admin@<test-vm-ip>
ssh lab-admin@<test-vm-ip>
```

Only after the key login works, back up the SSH config and set the two options from section 30:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo nano /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl reload ssh
```

Open a **new** terminal and log in with your key. Don't close your original session until this works.

## What to check

- `cat /etc/os-release` should name Debian or Ubuntu.
- `sudo ss -tulpn` should list only the ports you expect. SSH should be on port 22.
- Key login as `lab-admin` should work without a password.
- After the change, `ssh` with a password should be refused.
- `sudo sshd -t` should print nothing.

## Clean up

On the test VM, run these commands in the session you opened first. Keep it open until you've finished.

```bash
sudo deluser --remove-home lab-admin
sudo cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
sudo systemctl reload ssh
```

Only restore the config backup if you no longer need the hardened settings. Delete the test VM when you're finished, if it's only for practice.
