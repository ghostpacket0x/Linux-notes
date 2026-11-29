# Lab 30: Text processing with awk and sed

**Goal:** pull columns from a log, filter it, count entries, and make a safe copy with `sed`.

**Linked section:** [29 Text processing with awk and sed](../sections/29-text-processing-awk-and-sed.md)

## Steps

Create a small sample log, with the IP address first, the status code second, and the path third:

```bash
mkdir -p text-lab && cd text-lab
cat > access.log <<'LOG'
10.0.0.5 200 /index.html
10.0.0.9 404 /missing.html
10.0.0.5 200 /about.html
10.0.0.7 500 /api/data
10.0.0.9 404 /old-page.html
LOG
```

Extract and filter with `awk`:

```bash
awk '{ print $1 }' access.log
awk '$2 != 200 { print NR, $0 }' access.log
awk '{ count[$1]++ } END { for (ip in count) print count[ip], ip }' access.log
```

Replace text with `sed`, on a copy:

```bash
cp access.log access-copy.log
sed 's/404/not-found/g' access-copy.log
diff access.log access-copy.log
```

## What to check

- The first command should print the five IP addresses, one per line.
- The second should print only the lines that aren't `200`, with their line numbers (2, 4, and 5).
- The third should count `10.0.0.5` as 2 and `10.0.0.9` as 2.
- `sed` should replace `404` with `not-found` in the copy, while `access.log` stays unchanged. The `diff` shows only the changed lines.

## Clean up

```bash
cd ~ && rm -r text-lab
```
