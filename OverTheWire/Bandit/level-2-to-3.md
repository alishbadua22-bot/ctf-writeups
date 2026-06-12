# Level 2 - 3

## What was the goal?
Find the passwored stored in a file with spaces in its name

## Command I used
ssh bandit2@bandit.labs.overthewire.org -p 2220
cat "spaces in the filename"

##  What I learned?
- Filenames with spaces must be quoted or escaped
- The shell treats spaces as separators
