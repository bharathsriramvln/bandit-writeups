# Bandit Levels 0-15
cat << 'EOF' > ~/projects/bandit-writeups/levels-0-15.md
# OverTheWire Bandit: Levels 0–15 Walkthroughs

## Level 0 → 1
- **Objective:** Read the `readme` file located in the home directory.
- **Command:** `cat readme`
- **Takeaway:** `cat` outputs the contents of a standard text file directly to the terminal.

## Level 1 → 2
- **Objective:** Read a file named `-` in the home directory.
- **Command:** `cat ./-`
- **Takeaway:** A standalone `-` instructs Linux commands to read from standard input (`stdin`). Prefixing with `./` forces the shell to interpret `-` as a relative file path.

## Level 2 → 3
- **Objective:** Read a file with spaces in its filename.
- **Command:** `cat "spaces in this filename"`
- **Takeaway:** Wrapping filenames in quotes (or escaping spaces with `\`) prevents the shell from splitting the name into separate arguments.

## Level 3 → 4
- **Objective:** Locate and read a hidden file inside the `inhere` directory.
- **Command:** `cd inhere && ls -la && cat .hidden`
- **Takeaway:** Files prefixed with `.` are hidden by default; `ls -la` reveals all dotfiles along with permissions and ownership.

## Level 4 → 5
- **Objective:** Identify and read the only human-readable file among binary files inside `inhere`.
- **Command:** `file ./inhere/*` followed by `cat ./inhere/-file07`
- **Takeaway:** The `file` utility inspects magic bytes and headers to identify ASCII text versus raw binary data.

## Level 5 → 6
- **Objective:** Find a human-readable, non-executable file of exactly 1033 bytes inside `inhere`.
- **Command:** `find ./inhere -type f -size 1033c ! -executable`
- **Takeaway:** `find` filters files by exact byte size (`c`) and negates permission attributes using `!`.

## Level 6 → 7
- **Objective:** Locate a 33-byte file anywhere on the filesystem owned by user `bandit7` and group `bandit6`.
- **Command:** `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`
- **Takeaway:** Searching from root `/` produces `Permission denied` errors on restricted directories; redirecting file descriptor `2` (`stderr`) to `/dev/null` suppresses noise.
EOF

cd ~/projects/bandit-writeups && git add levels-0-15.md && git commit -m "Add Bandit levels 0-7 walkthroughs" && git push

