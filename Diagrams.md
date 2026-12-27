# Diagrams

Visual guides to how Linux is organised and how a command runs. Each diagram links to the section that explains it in detail.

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
