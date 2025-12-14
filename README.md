# Linux & Bash Scripting – Learning Summary

This README documents everything I have learned so far while practicing Linux and Bash scripting. It serves as a personal reference and an interview‑ready revision guide.

---

## 1. Linux Basics & Terminal Usage

* Navigating directories: `cd`, `pwd`, `ls`
* Difference between Linux filesystem and Windows filesystem in WSL
* Understanding `/home/user` vs `/mnt/c`
* Running commands in Ubuntu vs PowerShell

---

## 2. Files & Directories

* Creating files: `touch`, editors (`vi`, `nano`)
* Creating directories: `mkdir`
* Renaming files and directories using `mv`
* Deleting files and directories: `rm`, `rm -r`

---

## 3. File Permissions

### Permission types

* `r` – read
* `w` – write
* `x` – execute

### Numeric permissions

* `755` – executable script
* `644` – read/write for owner, read-only for others
* `444` – read-only for everyone
* `400` – read-only for owner only

### Commands

```bash
chmod +x script.sh
chmod u=r file
chmod 755 file
```

### Key concepts

* Execute permission is required to run scripts
* Directories require `x` permission to access
* `ls -l` vs `ls -ld`

---

## 4. umask

* Controls **default permissions for new files only**
* Does NOT change existing files

Example:

```bash
umask 022
```

Results:

* New files → `644`
* New directories → `755`

---

## 5. Bash Script Basics

### Shebang

```bash
#!/bin/bash
```

### Running scripts

```bash
./script.sh
bash script.sh
```

### Variables

```bash
name="chocolate"
echo "$name"
```

(No spaces around `=`)

---

## 6. Loops

### for loop

```bash
for i in {1..10}; do
  echo "$i"
done
```

### while loop

```bash
while true; do
  sleep 1
done
```

---

## 7. Reading Files Safely

### Best practice: while read

```bash
while IFS= read -r line; do
  echo "$line"
done < file.txt
```

* Preserves spaces
* Preserves backslashes
* Avoids subshell issues

---

## 8. Pipes & STDIN Detection

* Pipes pass output of one command to another

```bash
cat file | script.sh
```

* Detect piped input

```bash
[[ -p /dev/stdin ]]
```

---

## 9. STDOUT, STDERR & Redirection

### File descriptors

* `0` – stdin
* `1` – stdout
* `2` – stderr

### Redirection

```bash
command > out.txt
command 2> err.txt
command > all.txt 2>&1
```

### Sending output to stderr

```bash
echo "Error" >&2
```

---

## 10. Debugging Bash Scripts

```bash
set -x   # enable debug
set +x   # disable debug
```

* Shows command execution trace

---

## 11. Positional Arguments

* `$0` – script name
* `$1`, `$2` – arguments
* `$@` – all arguments (preferred)
* `$*` – all arguments as one string
* `$#` – number of arguments

Example:

```bash
./script.sh arg1 arg2
```

---

## 12. getopts (Command-Line Options)

Used to parse flags like `-a`.

```bash
while getopts ":a" opt; do
  case $opt in
    a) echo "-a passed" ;;
    \?) echo "Invalid option" >&2 ;;
  esac
done
```

Key points:

* `getopts` (not `getops`)
* `>&2` for errors
* `$OPTARG` stores invalid option in silent mode

---

## 13. Arrays & mapfile

```bash
mapfile -t arr < file.txt
echo "${arr[@]}"
```

* Reads entire file into an array
* Faster than loops for small/medium files

---

## 14. File Locking with flock

Used to ensure **only one instance** of a script runs.

```bash
exec 200>/tmp/script.lock
flock -n 200 || exit 1
```

* Prevents duplicate cron/script runs
* Used in production automation

---

## 15. System Files Awareness

### `/etc/passwd`

* Stores user account information
* Fields: username, UID, GID, home, shell
* Passwords are stored in `/etc/shadow`

---

## 16. Editors (vi / nano)

### Vim

* Insert mode: `i`
* Save & quit: `:wq`, `:x`
* Quit without saving: `:q!`
* Undo: `u`

### Nano

* Save: `Ctrl + O`
* Exit: `Ctrl + X`
* Undo: `Alt + U`

---

## 17. Comparisons

### Numeric comparison

```bash
if (( a > b )); then
  echo "a is greater"
fi
```

### Important

* `(( ))` → numeric
* `[[ ]]` → string comparison

---

## Key Takeaway

I have learned **practical, production‑relevant Linux and Bash scripting skills**, including:

* Safe file handling
* Script debugging
* Input/output redirection
* CLI argument parsing
* Locking and automation safety

This foundation is directly applicable to **DevOps, SRE, Cloud, and Automation roles**.

---

## Next Topics (Planned)

* awk & sed for log processing
* cron jobs with locking
* error handling & exit codes
* production‑ready Bash templates
* CI/CD shell scripting patterns
