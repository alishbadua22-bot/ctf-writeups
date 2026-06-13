# Linux Commands I've Learned

## SSH & Navigation

- "ssh bandit0@bandit.labs.overthewire.org -p 2220" → connect to a remote server using SSH
- "pwd" → show current directory
- "cd directory" → move into a directory
- "cd .." → move to the parent directory

## Listing Files

- "ls" → list files and directories
- "ls -a" → show hidden files
- "ls -la" → show detailed information including hidden files

## File Reading

- "cat filename" → display file contents
- "cat ./-" → read a file named "-"
- "cat "file with spaces"" → read a file with spaces in its name

## File Information

- "file filename" → identify the file type

## Finding Files

- "find . -type f" → find files in the current directory
- "find . -size 1033c" → find files by size
- "find / -user bandit7 -group bandit6 -size 33c" → find files by owner, group, and size

## Text Processing

- "grep "millionth" data.txt" → search for specific text in a file
- "sort data.txt" → sort lines alphabetically
- "uniq -u" → show only unique lines
- "sort data.txt | uniq -u" → find the line that appears only once

## Output Redirection

- "2>/dev/null" → hide error messages

## Helpful Concepts

- "." → current directory
- ".." → parent directory
- Hidden files start with "."
- Quotes ("" "") are used for filenames containing spaces
- Pipes ("|") pass output from one command to another