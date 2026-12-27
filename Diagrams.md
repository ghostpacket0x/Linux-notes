# Diagrams

Visual guides to the notes. Each diagram links to the section or page that explains it in detail.

## Where things live

Linux keeps related files in fixed folders. Knowing where to look is half the battle when something breaks.

```mermaid
flowchart TD
    root["/ (the top of the system)"]
    root --> bin["/bin: essential commands like ls and cp"]
    root --> etc["/etc: configuration files"]
    root --> home["/home: your personal folders"]
    root --> var["/var: logs and changing data"]
    root --> tmp["/tmp: temporary files, cleared on reboot"]
    root --> usr["/usr: installed programs and docs"]
    etc --> sshd["/etc/ssh/sshd_config: SSH settings (section 18)"]
    var --> log["/var/log: system logs (section 17)"]
    home --> rc["~/.zshrc: your shell settings (section 23)"]
    tmp --> scratch["scratch files for practice labs"]
```

Read it as a tree: each arrow means "is inside". The paths in quotes are the ones you'll type most often.

## What happens when you type a command

When you press Enter, the shell decides which program to run, in a fixed order.

```mermaid
flowchart TD
    A["You type: ls"] --> B{"Is it an alias or a builtin?"}
    B -- Yes --> C["The shell runs it directly"]
    B -- No --> D["Search each folder in PATH, left to right"]
    D --> E{"Found a matching file?"}
    E -- Yes --> F["Run the first match"]
    E -- No --> G["command not found"]
```

This explains two common surprises. An alias with the same name as a program wins over it, and the first match in PATH wins over later ones. See [Environment variables and PATH](sections/23-environment-variables-and-path.md) and [Viewing and editing text](sections/02-text-and-viewing.md) for more.

## Learning map

The five learning paths share several topics. This map shows which topics each path uses, so you can see where your progress carries over. Paths are in the [learning paths guide](LEARNING-PATHS.md).

```mermaid
flowchart LR
    beginner["Complete beginner"]
    help["Help desk"]
    sysadmin["System administration"]
    security["Defensive security"]
    dev["Developer"]

    files["Files and navigation"]
    text["Viewing and editing text"]
    manuals["Reading manuals and docs"]
    users["Users and groups"]
    packages["Packages"]
    processes["Processes and system"]
    network["Networking"]
    logs["Logs and monitoring"]
    disks["Disks and mounts"]
    backups["Backups and recovery"]
    perms["Permissions and ownership"]
    services["Services and logs"]
    cron["Cron"]
    ssh["SSH keys"]
    firewall["Firewall"]
    scripting["Bash scripting"]
    git["Git"]
    docker["Docker"]
    env["Environment and PATH"]

    beginner --> files
    beginner --> text
    beginner --> manuals
    beginner --> users
    beginner --> packages
    beginner --> processes
    beginner --> env

    help --> files
    help --> text
    help --> users
    help --> packages
    help --> processes
    help --> network
    help --> logs
    help --> disks
    help --> backups

    sysadmin --> files
    sysadmin --> text
    sysadmin --> users
    sysadmin --> perms
    sysadmin --> packages
    sysadmin --> services
    sysadmin --> disks
    sysadmin --> cron
    sysadmin --> ssh
    sysadmin --> firewall
    sysadmin --> backups
    sysadmin --> scripting

    security --> files
    security --> text
    security --> processes
    security --> network
    security --> logs
    security --> perms
    security --> ssh
    security --> firewall
    security --> scripting
    security --> docker

    dev --> text
    dev --> env
    dev --> scripting
    dev --> git
    dev --> docker
    dev --> manuals
```

Topics with several arrows into them, such as files, text, and scripting, are the ones worth learning first, because they carry across every route.

## Troubleshooting flowchart

Start at the top when something isn't working, and follow the branch that matches what you see. Each step names the section with the full details.

```mermaid
flowchart TD
    start["Something is not working"] --> what{"What does the error say?"}

    what -- "command not found" --> cnf{"Is the program installed?"}
    cnf -- No --> install["Install it with apt (section 9)"]
    cnf -- Yes --> path["Check PATH with echo $PATH (section 23)"]

    what -- "Permission denied" --> perm{"Do you need root?"}
    perm -- Yes --> sudo["Run it with sudo, or check the file with ls -l (section 16)"]
    perm -- No --> own["Check the owner and permissions with ls -l and id (section 16)"]

    what -- "service failed or won't start" --> svc["Check status and logs (sections 10 and 17)"]
    svc --> reload["If you edited a unit file, run daemon-reload (section 10)"]

    what -- "no network or no name lookup" --> net{"Is there an IP address?"}
    net -- No --> addr["Check with ip -br addr and ip route (section 31)"]
    net -- Yes --> dns["Check DNS with getent hosts and dig (section 31)"]

    what -- "something else" --> log["Read the full message, then check the Troubleshooting log (section 13)"]
```

Every branch ends at a section, so you can always go back to the explanation. If none of the branches match, the [troubleshooting log](sections/13-troubleshooting-log.md) lists the errors others have hit.
