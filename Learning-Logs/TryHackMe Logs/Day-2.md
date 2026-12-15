# Day 02 - Linux Fundamentals Part 1

**Date:** 15 December 2026 (Lab completed: 13 December 2026)  
**Platform:** TryHackMe  
**Room:** [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1)

## Topics Covered
- Basic Linux terminal navigation and directory hierarchy
- Locating files by filename across directories
- Reading file contents directly in the terminal
- Filtering specific text patterns inside files and logs
- Understanding strict Linux command syntax, spaces, and exit code 127

## Commands Practised
| Command | Purpose | How I Used It |
| :--- | :--- | :--- |
| `cd ..` | Move up one directory | Navigated to the directory containing `access.log` |
| `find -name` | Search for files by exact name | Located `passwords.txt` in the filesystem |
| `cat` | Print file contents to the terminal | Reviewed the contents of `access.log` |
| `grep` | Filter lines matching a keyword | Searched for `password123` inside the target directory and extracted lines containing `THM` from `access.log` |

## Practical Evidence
### Log Analysis (`grep` on `access.log`)
![Flag read from access.log using grep](../../Screenshots/Day-02/d2.1.PNG)

### Targeted File Search (`find` and `grep`)
![Password located with find and grep](../../Screenshots/Day-02/d2.2.PNG)

### Areas for Improvement
![Improvement feedback on cd syntax](../../Screenshots/Day-02/d2.3.PNG)

### Action Points
![Action point on combining find and grep](../../Screenshots/Day-02/d2.4.PNG)

## Challenges & Mistakes
- Typed `cd..` without a space instead of `cd ..`.
- Mistyped `grep` as `frep`.
- Both errors caused Linux to return **exit code 127** (command not found). Reviewing the debrief reinforced that Linux separates commands from arguments using spaces and requires exact spelling.

## Key Takeaways
- `find` locates where a file sits in the directory tree, while `grep` searches inside a file's contents for specific strings.
- Checking command spelling and spacing before executing avoids unnecessary syntax errors.
