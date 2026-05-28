# My OverTheWire Bandit Journey 

Learning Linux for SOC roles by solving Bandit. I'm documenting everything I try and learn here.

**Current Level:** 5/34 ✅  
**Target:** Level 20+ for L1 SOC Analyst interviews

---

## What I've Learned So Far

### Level 0 → 1
I logged into the Bandit server using SSH. 
Command I used: `ssh bandit0@bandit.labs.overthewire.org -p 2220`
Got my first password from the `readme` file using `cat readme`. 
This is exactly how we connect to remote log servers in real jobs.

### Level 1 → 2
Faced a file named `-`. Normally `cat -` doesn't work because Linux thinks `-` is an option. 
I figured out that `./-` tells Linux it's a file path. 
Command: `cat ./-` 
Got the password. Hackers use these tricks to hide files.

### Level 2 → 3
The file had spaces: `spaces in this filename`. 
Learned two ways to handle it: 
1. `cat "spaces in this filename"` 
2. `cat spaces\ in\ this\ filename` 
In SOC, log files often come with spaces from Windows systems.

### Level 3 → 4
Had to go into `inhere` directory using `cd inhere`. 
Then `ls -la` to see hidden files. Found `...Hiding-From-You`. 
Command: `cat ...Hiding-From-You` 
Attackers hide malware as dot files all the time. `ls -la` is now muscle memory for me.

### Level 4 → 5
10 files from `-file00` to `-file09`. Only one was readable. 
I used `file ./-*` to check types. Only `-file07` showed `ASCII text`. 
Command: `cat ./-file07` 
In real malware analysis, I’ll use `file` to check if `photo.jpg` is actually an exe.

### Level 5 → 6
This was tough. 20 folders with hundreds of files. Had to find one file that’s 1033 bytes, readable, and not executable. 
Googled a bit and used: `find . -type f -size 1033c ! -executable` 
It gave me the exact path instantly. This `find` command is gold for SOC. If I need to hunt a 4KB malware dropped yesterday, I know what to do now.

---

## Why I'm Doing This
I want to become a SOC Analyst. Everyone says "Linux aana chahiye" but just watching tutorials doesn't help. Bandit is making me actually use the commands in problem-solving situations. 

I'll keep updating this after every 5 levels.

**If you're a recruiter:** I can do basic Linux forensics and file investigation. Still learning, but I learn by doing.
