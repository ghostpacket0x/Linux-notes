# Resources

Useful places to learn, look things up, and practise. Each one is free to use.

## Interactive: try commands in your browser

- [explainshell](https://explainshell.com): paste a command and see what each part does
- [ShellCheck](https://www.shellcheck.net): finds mistakes in shell scripts
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/): guided command line levels
- [Linux Journey](https://linuxjourney.com): short lessons with examples

## Quick reference: look up a command fast

- [tldr pages](https://tldr.sh): short, practical examples for common commands
- [cheat.sh](https://cheat.sh): type `curl cheat.sh/tar` to see examples in the terminal

## Official documentation

- [Debian wiki](https://wiki.debian.org): the reference for Kali's base system
- [Kali Linux documentation](https://www.kali.org/docs/): Kali's own guides and tool pages
- [The Docker documentation](https://docs.docker.com): containers and images
- [Pro Git book](https://git-scm.com/book): a free, complete guide to Git

## Going deeper

- [The Bash Guide](https://mywiki.wooledge.org/BashGuide): a thorough introduction to scripting
- [GitHub Skills](https://skills.github.com): short hands-on courses for Git and GitHub

# Games and Challenges

Games are a fun way to practise Linux. Each one teaches commands in a safe, guided setting, so you can make mistakes without risk to your own machine.

> Check that each site still works before you start. Websites change, and some challenges may move or close.

## Beginner games

| Game | Where | What it practises | Link to notes |
|---|---|---|---|
| **Linux Journey** | linuxjourney.com | Basic commands, files, permissions, and the terminal, with short lessons | [Sections 1 and 2](../sections/01-files-and-navigation.md) |
| **cmdchallenge** | cmdchallenge.com | Short one-line challenges. Each task asks for a single command that produces a set output | [Sections 1 and 2](../sections/02-text-and-viewing.md) |
| **Vim Adventures** | vim-adventures.com | Learning the vim editor by playing a game | [Section 2](../sections/02-text-and-viewing.md) |
| **Command Line Murder Mystery** | GitHub: veltman/clmystery | Solving a crime by searching files with `grep`, `cat`, and `less` | [Section 2](../sections/02-text-and-viewing.md) |

## Wargames (security-focused)

| Game | Where | What it practises | Link to notes |
|---|---|---|---|
| **OverTheWire: Bandit** | overthewire.org/wargames/bandit | Finding files, reading hidden files, using SSH, and searching text. It starts at level 0 and gets harder | [Sections 1, 2, and 7](../sections/01-files-and-navigation.md) |

Bandit uses SSH logins, so use the connection details on the site, not any shared copy. Each level's password is for that level only, so never post it publicly.

## Platform rooms

| Platform | What it practises | Link to notes |
|---|---|---|
| **TryHackMe** (Linux modules) | ----------------------------- | [Sections 1 to 10](../sections/01-files-and-navigation.md) |
| **Hack The Box Academy** | ----------------------------- | [Section 7](../sections/07-networking.md) |

## Rules for playing

- Write down each command that solves a level, with a short note on why it worked.
- Never share passwords, flags, or answers from any game publicly, including in this repo.
- If you get stuck, reread the matching section, then try the command with `--help` or `man` before searching for the answer.

## Notes

- Use the man pages on your own machine first (see [Reading manuals and docs](sections/28-reading-manuals-and-docs.md)). The online resources are for context and examples.
- Only use lab and practice sites you're allowed to use.
