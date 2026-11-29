# 29. Text processing with awk and sed

Section 2 covers the one-line commands. This section explains how `awk` and `sed` work, so you can write your own, and then shows practical reports you can build from them.

## How awk works

`awk` reads a file one line at a time. Each line is a **record**, and each word in it is a **field**, split on spaces by default.

```bash
awk '{ print $1 }' access.log
```

| Name | Meaning |
|---|---|
| `$0` | The whole line |
| `$1`, `$2`, ... | The first, second, and later fields |
| `$NF` | The last field |
| `NF` | The number of fields in the line |
| `NR` | The record (line) number |

Use `-F` to choose a different separator:

```bash
awk -F: '{ print $1, $7 }' /etc/passwd
```

A rule is a **pattern** followed by an **action**. Without a pattern, the action runs on every line:

```bash
awk '$3 > 100 { print $0 }' data.txt
awk '/error/ { print NR, $0 }' log.txt
```

`BEGIN` runs before the first line, and `END` runs after the last:

```bash
awk 'BEGIN { total = 0 } { total += $2 } END { print "total:", total }' data.txt
```

Counting and grouping use arrays:

```bash
awk '{ count[$1]++ } END { for (ip in count) print count[ip], ip }' access.log
```

## How sed works

`sed` reads a file (or input) line by line, changes each line, and prints the result. It doesn't change the original file unless you ask it to.

The most used form is **substitute**: `s/old/new/`.

```bash
sed 's/cat/dog/' pets.txt        # first match on each line
sed 's/cat/dog/g' pets.txt       # every match on each line
```

| Part | Meaning |
|---|---|
| `s` | Substitute |
| `old` | The pattern to find (a regular expression) |
| `new` | What to replace it with |
| `g` | Replace every match on the line, not just the first |

Change the separator when the text contains `/`, such as a path:

```bash
sed 's|/usr/bin|/usr/local/bin|g' script.sh
```

Other common actions:

| Command | What it does | Example |
|---|---|---|
| `sed -n '3p' file` | Prints only line 3 | `sed -n '3p' notes.txt` |
| `sed '2d' file` | Deletes line 2 | `sed '2d' notes.txt` |
| `sed '/^#/d' file` | Deletes comment lines that start with `#` | `sed '/^#/d' config.txt` |
| `sed -E 's/[0-9]+/N/g' file` | Uses extended regular expressions (`-E`) | `sed -E 's/[0-9]+/N/g' log.txt` |

Common regular expression parts:

- `^` matches the start of a line and `$` matches the end.
- `.` matches any single character, and `*` means "zero or more of the previous character".
- `[0-9]` matches one digit, and `[a-z]` matches one lowercase letter.

## Editing a file in place

`sed -i` changes the file itself. Make a backup first:

```bash
cp config.txt config.txt.bak
sed -i 's/old/new/g' config.txt
```

On some systems `-i` needs a suffix, but on Kali it works without one. Always check the result with `diff config.txt.bak config.txt`.

## Building a small report

Combine the two. For example, count the most common words in a file:

```bash
tr -s ' ' '\n' < notes.txt | sort | uniq -c | sort -rn | head -5
```

Here `tr` splits words onto separate lines (section 2), `sort | uniq -c` counts them, and `sort -rn | head` shows the top five.

## Notes

- Test a `sed` expression without `-i` first, so you can see the output before any file changes.
- `awk` and `sed` are powerful and easy to get wrong. Quote your programs with single quotes so the shell doesn't change them.
- For more detail, read `man awk` and `man sed`, and see section 28 on reading manuals.

## Practice

Try the hands-on lab for this section: [Labs/30-text-processing-practice.md](../Labs/30-text-processing-practice.md)
