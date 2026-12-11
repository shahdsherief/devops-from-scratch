# File Management, Searching, Redirection and Pipes

## 1. Files and Directories

- `touch file.txt`: create an empty file or update its timestamps
- `mkdir -p a/b/c`: create nested directories in one step
- `cp file.txt backup.txt`: copy a file
- `cp -r src dst`: copy a directory recursively
- `cp -i file.txt backup.txt`: ask before overwriting
- `mv old.txt new.txt`: move or rename
- `rm file.txt`: remove a file
- `rm -r dir`: remove a directory and its contents
- `rmdir empty_dir`: remove an empty directory

**Important:** `rm` does not move files to a Trash. Always check the path before deleting.

## 2. Viewing Files

- `cat file.txt`: print the whole file (`cat -n` adds line numbers)
- `less file.txt`: browse a large file. Use `/pattern` to search, `n` for the next match, `q` to quit
- `head -n 5 file.txt`: first five lines
- `tail -n 5 file.txt`: last five lines
- `tail -f file.log`: follow new lines as they are written (stop with `Ctrl + C`)
- `tail -F file.log`: same, but keeps following after log rotation

## 3. Getting Help and Editing Files

```bash
man ls          # manual page (q to quit, /word to search)
ls --help       # short help
```

**nano** (simple editor):

- `nano file.txt` to open
- `Ctrl + O` then `Enter` to save
- `Ctrl + X` to exit

**vim** (minimum to survive):

- `vim file.txt` to open
- `i` to start typing
- `Esc` to stop typing
- `:wq` to save and quit
- `:q!` to quit without saving

## 4. Searching: find vs grep

### find: search for files and directories

```bash
find [start_path] [conditions] [actions]
```

```bash
# Files with a .log extension
find . -type f -name "*.log"

# Directories named backups
find . -type d -name "backups"

# Case-insensitive name
find . -iname "*.TXT"

# Files larger than 10 MB
find /var/log -type f -size +10M

# Files modified in the last 7 days
find . -type f -mtime -7

# Run a command on every match
find . -type f -name "*.log" -exec ls -lh {} \;
```

### grep: search for text inside files

```bash
grep [options] "pattern" file
```

```bash
grep "ERROR" app.log          # lines containing ERROR
grep -n "ERROR" app.log       # with line numbers
grep -i "error" app.log       # ignore case
grep -v "INFO" app.log        # lines that do NOT contain INFO
grep -E "ERROR|WARNING" app.log   # multiple patterns
grep -r "ERROR" ./logs/       # search recursively
grep -c "ERROR" app.log       # count matching lines
grep -o "ERROR" app.log       # print only the matched text
```

### find vs grep

| Command | Searches for | Example |
|---|---|---|
| `find` | Files and directories (by name, type, size, time) | `find . -name "*.log"` |
| `grep` | Text inside files | `grep "ERROR" app.log` |

## 5. Streams, Redirection and Pipes

### Standard streams

| Stream | Descriptor | Purpose |
|---|---|---|
| stdin | 0 | Input to a command |
| stdout | 1 | Normal output |
| stderr | 2 | Error messages |

### Redirection

| Operator | Purpose |
|---|---|
| `>` | Send stdout to a file (overwrite) |
| `>>` | Send stdout to a file (append) |
| `<` | Read input from a file |
| `2>` | Send stderr to a file |
| `2>&1` | Send stderr to the same place as stdout |
| `&>` | Send stdout and stderr to one file (Bash) |
| `/dev/null` | Discard output |

```bash
echo "Hello Linux" > output.txt          # overwrite
echo "Second line" >> output.txt         # append
wc -l < output.txt                       # read input from a file
ls /nonexistent_dir 2> errors.txt        # save errors only
ls /etc /nonexistent_dir > out.txt 2>&1  # save both in one file
ls /nonexistent_dir 2> /dev/null         # hide errors
```

**Order matters:** `command > output.txt 2>&1` sends both streams to the file.

### Pipes

A pipe sends the stdout of one command to the stdin of the next.

```bash
grep "ERROR" app.log | wc -l                                  # count errors
grep -oE "INFO|WARNING|ERROR" app.log | sort | uniq -c       # count each level
grep "ERROR" app.log | tee errors.txt | wc -l                 # save and count
grep "ERROR" app.log | head -n 5                              # first 5 matches
```

### Text processing commands

| Command | Purpose |
|---|---|
| `wc` | Count lines, words, bytes |
| `sort` | Sort lines |
| `uniq` | Remove or count adjacent duplicates |
| `cut` | Extract fields or columns |
| `tr` | Translate or delete characters |
| `tee` | Write to a file and to stdout |
| `xargs` | Build command arguments from stdin |

```bash
sort names.txt | uniq -c                                  # count repeated lines
cut -d: -f1 /etc/passwd                                   # first field of each line
echo "linux devops" | tr 'a-z' 'A-Z'                      # to uppercase
ls -la | tee directory-list.txt                           # show and save
find . -type f -name "*.log" -print0 | xargs -0 ls -lh    # safe with spaces in names
```

**Notes:**

- `uniq` only detects **adjacent** duplicates, so use `sort` first.
- `grep -c` counts matching **lines**, not every occurrence.
- A pipe passes stdout only, not stderr.

## 6. Labs

### Lab A: files and directories

```bash
mkdir -p ~/linux-labs/lab1/{logs,backups}
touch ~/linux-labs/lab1/logs/{app.log,sys.log}
echo "First line" > ~/linux-labs/lab1/logs/app.log
echo "Second line" >> ~/linux-labs/lab1/logs/app.log
cp ~/linux-labs/lab1/logs/app.log ~/linux-labs/lab1/backups/
ls -la ~/linux-labs/lab1/logs
cat ~/linux-labs/lab1/backups/app.log
```

**Expected:** two directories, two files, `app.log` has two lines, and a copy sits in `backups`.

**Mini challenge:** create `archive`, copy `sys.log` into it and rename the copy to `system-backup.log`.

### Lab B: searching, streams and redirection

```bash
cat > ~/linux-labs/lab1/logs/app.log <<'EOF'
INFO Service started
ERROR DB timeout
WARNING High RAM
ERROR Auth failed
INFO Request ok
EOF

grep -n "ERROR" ~/linux-labs/lab1/logs/app.log
grep -i "error" ~/linux-labs/lab1/logs/app.log
grep -c "ERROR" ~/linux-labs/lab1/logs/app.log
find ~/linux-labs/lab1 -type f -name "*.log"
ls /nonexistent_dir 2> ~/linux-labs/lab1/backups/err.txt
cat ~/linux-labs/lab1/backups/err.txt
```

**Expected:** two ERROR lines, and the `ls` error message saved in `err.txt`.

**Mini challenge:** save all WARNING lines to `backups/warnings.txt`.

### Lab C: pipes and text processing

```bash
cd ~/linux-labs/lab1

cat logs/app.log | wc -l
grep "ERROR" logs/app.log | wc -l
grep -oE "INFO|WARNING|ERROR" logs/app.log | sort | uniq -c
grep "ERROR" logs/app.log | tee backups/errors.txt | wc -l
grep "ERROR" logs/app.log | head -n 1
```

**Expected:** 5 lines in total, and counts of INFO 2, WARNING 1, ERROR 2. `errors.txt` holds the two ERROR lines.

**Mini challenge:** build a pipeline that extracts WARNING lines, sorts them and saves them to `backups/warnings.txt`.

## 7. Mini Project: Application Log Analyzer

```bash
mkdir -p ~/linux-labs/log-analyzer/{logs,reports}
cd ~/linux-labs/log-analyzer

cat > logs/application.log <<'EOF'
INFO Application started
INFO Database connected
WARNING High memory usage
ERROR Database timeout
INFO User authenticated
ERROR Request failed
WARNING Disk usage above threshold
INFO Background job completed
ERROR Authentication failure
INFO Application running
EOF

# Count each log level
grep -oE "INFO|WARNING|ERROR" logs/application.log | sort | uniq -c

# Save errors and warnings with line numbers
grep -n "ERROR" logs/application.log > reports/errors.txt
grep -n "WARNING" logs/application.log > reports/warnings.txt

# Build a summary report
{
  echo "Application Log Analysis"
  echo "========================"
  echo "Total entries: $(wc -l < logs/application.log)"
  echo "INFO entries: $(grep -c 'INFO' logs/application.log)"
  echo "WARNING entries: $(grep -c 'WARNING' logs/application.log)"
  echo "ERROR entries: $(grep -c 'ERROR' logs/application.log)"
} > reports/summary.txt

cat reports/summary.txt
```

**Expected summary:**

```text
Application Log Analysis
========================
Total entries: 10
INFO entries: 5
WARNING entries: 2
ERROR entries: 3
```

## 8. Troubleshooting and Common Mistakes

| Problem | Possible cause | Solution |
|---|---|---|
| Permission denied | Not enough permissions | Check with `ls -l` |
| No such file or directory | Wrong path or filename | Use `pwd` and `ls` |
| File content replaced unexpectedly | Used `>` instead of `>>` | Use `>>` to append |
| `uniq` misses duplicates | Duplicates are not adjacent | Use `sort` before `uniq` |
| `grep` returns nothing | Pattern doesn't match | Check spelling, try `-i` |
| `find` returns too much | Starting directory too broad | Use a more specific path |
| `tail -f` shows no old lines | It follows new lines only | Use `tail -n 20 -f file.log` |

## 9. Interview Questions

**Q1. What is the difference between `find` and `grep`?**
`find` searches for files and directories by their properties. `grep` searches for text patterns inside files.

**Q2. What is the difference between `>` and `>>`?**
`>` overwrites the destination file. `>>` appends to the end of it.

**Q3. What are stdin, stdout and stderr?**
The three standard streams: input, normal output and error output.

**Q4. What is a pipe?**
It sends the stdout of one command to the stdin of another.

**Q5. What does `tee` do?**
It reads from stdin, writes the data to a file, and also passes it to stdout.

**Q6. Why use `sort` before `uniq`?**
`uniq` only detects adjacent duplicates, and sorting groups identical lines together.

**Q7. What is `/dev/null`?**
A special device that discards everything written to it, used to hide unwanted output.

**Q8. How would you investigate an application error from the command line?**
Read the logs with `tail` or `less`, filter them with `grep`, and use pipes and redirection to narrow down and save the results.

## 10. Completion Checklist

- [x] I can create, copy, move, rename and remove files and directories
- [x] I can view files with `cat`, `less`, `head` and `tail`
- [x] I can use `man`, nano and vim at a basic level
- [x] I understand the difference between `find` and `grep`
- [x] I understand stdin, stdout and stderr
- [x] I can redirect output and errors
- [x] I can chain commands with pipes
- [x] I can use `sort`, `uniq`, `wc`, `tee` and `xargs`
- [x] I completed the three labs
- [x] I completed the Log Analyzer project
- [x] I can explain the commands without copying the examples
