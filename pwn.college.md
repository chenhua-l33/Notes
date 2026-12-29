
# Pwn.college

## Linux essentials
### Link files
soft links: A hard link is an alternate address that indexes that data --- accesses to the hard link and accesses to the original file are completely identical, in that they immediately yield the necessary data.
hard links: A soft/symbolic link, instead, contains the original file name. When you access the symbolic link, Linux will realize that it is a symbolic link, read the original file name, and then (typically) automatically access that file.

Create symbolic link with `ln -s TARGET LINK_NAME. TARGET`

e.g.:
```
hacker@dojo:~$ cat /tmp/myfile 
This is my file! 
hacker@dojo:~$ ln -s /tmp/myfile /home/hacker/ourfile 
hacker@dojo:~$ cat ~/ourfile 
This is my file! 
hacker@dojo:~$
```

file command can take a file name and tell the type of file, can recognize symbolic links

### File globbing
Wildcard
- \* (multi chars) 
- ? (single char)
-  [] is a wildcard for some subset of potential characters, specified within the brackets. e.g. [pwn] will match the character p, w, or n.
  
filter out in a glob: a `!` or (in newer versions of bash) a `^`, the glob inverts, and that bracket instance matches characters that aren't listed

### File descriptors and stderr redirection
FDs:
- FD 0: Standard Input
- FD 1: Standard Output
- FD 2: Standard Error

`>` implies `1>`:
```
echo hi > asdf    ==    echo hi 1> asdf
```
Redirect stderr:
```
/challenge/run 2> errors.log
```
Redirect both separately:
```
some_command > output.log 2> errors.log
```

### Append redirection `>>`
`>` truncates/creates; `>>` appends:
```
hacker@dojo:~$ echo pwn > outfile
hacker@dojo:~$ echo college >> outfile
hacker@dojo:~$ cat outfile
pwn
college
```

### Redirect stderr into a pipe
`|` only redirects stdout (FD 1); there is no `2|`. Use `>&` to redirect one FD to another:
```
command 2>&1 | grep pattern
```
This merges stderr into stdout, then pipes the combined stream.

### tee
Duplicates stdin to stdout and to any number of files:
```
hacker@dojo:~$ echo hi | tee pwn college
hi
hacker@dojo:~$ cat pwn
hi
hacker@dojo:~$ cat college
hi
```
Useful for debugging a pipeline: `command_1 | tee cmd1_output | command_2`, then inspect `cmd1_output`.

### sed substitution
`sed "s/oldword/newword/g"`
- `s/` — substitute
- `oldword` — pattern to replace
- `newword` — replacement
- `/g` — global (all occurrences)

Use to filter garbage mixed into a line, e.g. remove `FAKEFLAG` between flag characters:
```
/challenge/run | sed "s/FAKEFLAG//g"
```

### Process substitution
Linux follows "everything is a file": the shell can hook program input/output to file-like arguments.

**Input process substitution** `<（command）` — run command, hook its stdout to a temporary named pipe (e.g. `/dev/fd/63`):
```
hacker@dojo:~$ cat <(echo hi)
hi
hacker@dojo:~$ diff <(command1) <(command2)
```
Useful for diffing command outputs instead of saving files first.

**Output process substitution** `>（command）` — run command, hook its stdin to a temporary named pipe; writing to the file feeds the command:
```
hacker@dojo:~$ echo HACK | tee >(rev)
HACK
KCAH
```
`tee` never sees `>(rev)`; the shell substitutes the pipe path before launching tee.

Equivalences:
```
echo hi | rev          ==  echo hi > >(rev)
echo hi | rev | rev    ==  echo hi > >(rev | rev)
```
Process substitution is specialized; don't overuse it.

### FIFOs (Named Pipes)
FIFO = First (byte) In, First (byte) Out. A persistent named pipe on the filesystem.

Create with `mkfifo`:
```
hacker@dojo:~$ mkfifo my_pipe
hacker@dojo:~$ ls -l my_pipe
prw-r--r-- 1 hacker hacker 0 Jan 1 12:00 my_pipe
```
The `p` at the start of permissions indicates a pipe (vs `-` for normal files).

Differences from regular files:
- No disk storage: data passes directly between processes in memory
- Ephemeral data: once read, it's gone
- Automatic synchronization: writers block until readers are ready, and vice-versa
- Supports multiple readers and writers

FIFOs **block** operations until both read and write sides are ready:
```
hacker@dojo:~$ mkfifo myfifo
hacker@dojo:~$ echo pwn > myfifo    # hangs until a reader opens it
```
In another terminal:
```
hacker@dojo:~$ cat myfifo
pwn
```

### Redirect stdout and stderr to different programs
`|` only links stdout to the next command's stdin. To keep stdout and stderr unmixed while sending each to a different program, combine `>()`, `2>`, and `|`:
```
/challenge/hack > >( /challenge/planet ) 2> >( /challenge/the )
```
- `> >(planet)` sends stdout to planet
- `2> >(the)` sends stderr to the

### Processes
[flow control in terminal](https://catern.com/posts/terminal_quirks.html)

List processes: `ps`:
- `a` list processes for all users
- `x` list processes that aren't running in a terminal
- `u` user-readable output

`kill` to terminate process, passing process identifier `PID` from `ps`

Ctrl
- Ctrl + C : interrupt application waiting on input from the terminal
- Ctrl + Z : suspend processes to the background -- resume with `fg` command, resume in background with `bg` command
  
Suspended process will appear `T` in `STAT` in `ps`
  
Starting a process from background: append a `&` to the command

Fetch process exit code:
```sh
#access the exit code of most recently terminated command using the ? variable
touch test
echo $?
```
### User

[John the Ripper](https://www.openwall.com/john/) to crack password

`su` to become root user, launch a shell as a specified user

`su user-name` to become user

`sudo` defaults to running a command as `root`

[How to `sudo` safely](https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file)

### Access Control

Subject - Things in the system that can act
Object - Assets or objects in the system
Rights - What can the subject do to the object

Access Control lists
i.e. object g has two processes p, and q, p has read right, and q has read and own right
Per-Object basis: File a: User: rights ... File b: User: rights...
Each col of the access matrix is stored with the object, row of access matrix is stored with the object
Per-Subject basis: user: Rights: File a, Rights: File b

Least Privilege

`chown [user] [filename]` change file ownership
`chgrp [group] [filename]`change file group ownership
 
 `chmod [OPTIONS] MODE FILE` 
Specify MODE in two ways: as a modification of the existing permissions mode, as a completely new mode to overwrite the old one.
MODE FORMAT `WHO+/-WHAT` WHO is user/group/other, WHAT is read/write/execute
e.g.:
- `u+r` adds read access to the user's permissions
- `g+wx`adds write and execute access to the group's permissions
- `o-w` removes write access for other users
- `a-rwx`removes all permissions for user, group and others

Setting permissions explicitly with `chmod u=..,g=..,o=.. [FILE]`, i.e.`u=-` means user has no right with the file

"Set User ID" (SUID) permission allows user to run a program as the owner of that program's file
```console
hacker@dojo:~$ ls -l /usr/bin/sudo
-rwsr-xr-x 1 root root 232416 Dec 1 11:45 /usr/bin/sudo
hacker@dojo:~$
```
`s` means the program is executable with SUID, as owner of a file, you can set a file's SUID bit by using:
`chmod u+s [program]`

## Computing
### x86 programs
moving its syscall number into the `rax` register and invoking the `syscall` instruction to invoke the system call
e.g: on x86, the code to exit a program is 60
```
mov rax, 60
syscall
```
use `syscall` to exit a program
- `rax` system call number: what to do
- `rdi` ... code, how to do
Building an executable binary
`as -o program.o program.s`
`ld -o program program.o`
`ELF` - executable and linkable format - which is the program in the end

`Instruction`: `operation` and `operand`

Computers handle `data`:
- data directly given as part of instruction
- data close at hand
- data in storage

Dereference an address:
`mov rdi, [rdi]`
Derederence rid with 8 bytes offset:
`mov rdi [rdi + 8]`
when a program starts, `rsp` points to data that represents the number of command-line arguments passed to the program (including the program name itself).

> Written with [StackEdit](https://stackedit.io/).
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTQ2NzcwNjkxOCwyOTI0NTU5OSw0Nzk3Mz
Q1MzIsLTE3NDMxNTk0NiwtMTgwMDY4MzQ1OSwtMTcxNzk1MjI4
OSwtMjEyOTYzMjUxOCwtMTU1MTE1ODg4NCwtOTk0OTc4MzA5LD
EwMzYyMDg2NzEsLTE0NjE5NzI5ODgsLTEzNzAzMDY1NzQsLTU3
MDY1NTczMCwxNjk2ODk1OTE0LC0xMzkzNjc1OTY4LDUxMjExMT
c2Niw0ODg5ODc3NDYsMjM4MzEwOTUwLDI1MTIxMTk4MywxNDA2
NzY0MTNdfQ==
-->