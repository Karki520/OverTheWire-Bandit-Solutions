Bandit Level 6-10 Notes 

Level 6 to 7
File wasn't in home folder. Had to search entire server.
cmd: find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
password: HWasnPhtq9AVKe0dmk45nxy20cvUa6EG


Level 7 to 8
Password was in data.txt next to the word millionth
cmd: grep millionth data.txt
password: morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj
imp: I is capital, l is small L. O is letter not zero

Level 8 to 9
data.txt had 1000s of lines. Only one line was unique
cmd: sort data.txt | uniq -u
password: 4CKMh1JI91bUIZZPXDqGanal4xv0UE0s
remember: sort first otherwise uniq won't work

Level 9 to 10
File had lot of binary junk. Used strings to get text
cmd: strings data.txt | grep "=="
password: FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey
password was after == signs

Level 10 to 11
File was base64 encoded. Just decoded it
cmd: base64 -d data.txt
password: dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr

Important commands I learned:
find, grep, sort, uniq, strings, base64 -d

