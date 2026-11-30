# 32. Journalctl and log analysis

Section 17 covers the basics of reading logs with `journalctl`. This section goes further: filtering by fields, choosing an output format, searching with patterns, and counting events so you can spot what matters.

The journal stores every entry with **fields**, such as the service that wrote it, its process ID, and its priority. Filtering on fields is more precise than searching the message text.

## Filtering by field

| Command | What it does | Example |
|---|---|---|
| `journalctl -t <tag>` | Shows entries with a given syslog identifier | `journalctl -t sudo` |
| `journalctl _SYSTEMD_UNIT=<unit>` | Shows entries from one unit, the same as `-u` | `journalctl _SYSTEMD_UNIT=ssh.service` |
| `journalctl _PID=<pid>` | Shows entries from one process ID | `journalctl _PID=1234` |
| `journalctl _UID=<uid>` | Shows entries from one user ID | `journalctl _UID=1000` |
| `journalctl -p warning` | Shows warnings and anything more serious | `journalctl -p warning` |
| `journalctl -k` | Shows kernel messages only | `journalctl -k` |
| `journalctl -F _SYSTEMD_UNIT` | Lists every value of one field, such as all units that logged | `journalctl -F _SYSTEMD_UNIT` |

Priority levels from most to least serious: `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, `debug`.

## Filtering by time and boot

| Command | What it does | Example |
|---|---|---|
| `journalctl --since "2026-11-29 08:00"` | Entries from a set time onward | `journalctl --since "2026-11-29 08:00"` |
| `journalctl --since "2026-11-29 08:00" --until "2026-11-29 09:00"` | Entries within a window | `journalctl --since "08:00" --until "09:00"` |
| `journalctl -b -1` | Entries from the previous boot | `journalctl -b -1` |
| `journalctl --list-boots` | Lists the boots the journal knows about | `journalctl --list-boots` |
| `journalctl -n 20 -r` | The last 20 entries, newest first | `journalctl -n 20 -r` |

## Searching the message text

| Command | What it does | Example |
|---|---|---|
| `journalctl -g "<regex>"` | Keeps only entries whose message matches a pattern | `journalctl -g "Failed password"` |
| `journalctl -u ssh -g "Accepted"` | Combines a unit filter with a pattern | `journalctl -u ssh -g "Accepted"` |
| `journalctl ... \| grep -c "<word>"` | Counts matching lines | `journalctl -u ssh \| grep -c "Failed"` |

`-g` needs the journal to support pattern matching, which is standard on Debian and Kali.

## Choosing the output format

| Option | What it shows | Example |
|---|---|---|
| `-o short-iso` | Each line with a full timestamp | `journalctl -o short-iso -n 5` |
| `-o cat` | The message only, without timestamps or tags | `journalctl -o cat -n 5` |
| `-o json-pretty` | Every field of one entry, as readable JSON | `journalctl -o json-pretty -n 1` |

`-o json-pretty` is the fastest way to find which fields an entry has. Use those field names in your filters.

## Counting events

Turn a filter into a summary with the tools from section 2:

```bash
journalctl -u ssh --since "1 hour ago" -o cat | sort | uniq -c | sort -rn | head
```

This counts each distinct message, with the most common first. It shows at a glance whether one kind of event dominates.

## Disk use and cleanup

The journal grows over time. Check its size first:

```bash
journalctl --disk-usage
```

To keep only the last seven days, run `sudo journalctl --vacuum-time=7d`. This deletes entries permanently, so check what you're removing first.

## Notes

- If `journalctl --list-boots` shows only the current boot, the journal isn't kept between restarts. Check `Storage=` in `/etc/systemd/journald.conf`.
- Reading system logs usually needs `sudo`. Your user can read them without it only if it's in the `systemd-journal` or `adm` group.
- Logs can hold IP addresses and usernames. Remove anything private before you paste output into your notes or the repo.

## Practice

Try the hands-on lab for this section: [Labs/33-journalctl-practice.md](../Labs/33-journalctl-practice.md)
