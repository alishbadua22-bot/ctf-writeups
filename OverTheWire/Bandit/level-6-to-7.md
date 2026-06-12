# Level 6 - 7

## What was the goal?
Find the file owned by a specific user and group

## Command I used
ssh bandit6@bandit.labs.overthewire.org -p 2220
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null

##  What I learned?
- Find can search by owner, group, and size
- 2>/dev/null hides error messages
