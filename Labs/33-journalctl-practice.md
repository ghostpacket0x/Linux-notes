# Lab 33: Journalctl and log analysis

**Goal:** write test messages with your own tag and priority, then filter, format, and count them with `journalctl`.

**Linked section:** [32 Journalctl and log analysis](../sections/32-journalctl-log-analysis.md)

## Steps

Write five test messages with the tag `lab34`:

```bash
logger -t lab34 -p user.info "started batch 1"
logger -t lab34 -p user.info "processed 100 files"
logger -t lab34 -p user.warning "disk almost full"
logger -t lab34 -p user.err "backup failed"
logger -t lab34 -p user.err "backup failed"
```

Filter them:

```bash
sudo journalctl -t lab34 --no-pager
sudo journalctl -t lab34 -p warning --no-pager
sudo journalctl -t lab34 -g "backup" --no-pager
```

Look at the fields of one entry, then count the messages:

```bash
sudo journalctl -t lab34 -o json-pretty -n 1 | grep -E '"MESSAGE"|"PRIORITY"'
sudo journalctl -t lab34 -o cat --no-pager | sort | uniq -c
```

Check how much space the journal uses:

```bash
journalctl --disk-usage
```

## What to check

- `-t lab34` should show all five messages.
- `-p warning` should show the warning and both errors, but not the two info messages.
- `-g "backup"` should show the two `backup failed` lines.
- The `json-pretty` output should include `MESSAGE` and `PRIORITY` fields.
- `uniq -c` should count `backup failed` as 2 and each other message as 1.

## If something doesn't work

- **No output with `sudo`:** check the time window, since the messages are recent. Try `sudo journalctl -t lab34 -n 10 --no-pager`.
- **`-g` says it isn't supported:** skip it and use `| grep "backup"` instead.

## Clean up

Nothing to delete. The test messages age out of the journal on their own. Don't run `--vacuum-time` for this lab, because it removes all older entries too.
