# Chapter 03 Exploring The System
> ### !! If you're already familiar with Linux or prefer a quick reference guide skip the explanations and jump straight to (TABLE)s. I also recommend you to do not skip the starred (&#11088;) sections.
# &#11088;TABLE 1
| Command | Description | Example | Result |
|---|---|---|---|
| `ls /Directory`<br> | Besides the current working directory, we can specify the directory to list | <br>```ls /usr``` | ``` bin  games    kerberos  libexec  sbin src etc  include  lib       local    share  tmp``` |
| `ls /Dir1/Dir2`<br> |  Or even specify multiple directories | ```ls /usr/bin``` | ... |
| `ls -l` | By adding “-l” to the command, we changed the output to the long format. it will reveal more details. | ```ls -l```<br> or <br>```ls -l /usr``` | ```total 56 drwxrwxr-x 2 me me 4096 2007-10-26 17:20 Desktop drwxrwxr-x 2 me me 4096 2007-10-26 17:20 Documents drwxrwxr-x 2 me me 4096 2007-10-26 17:20 Music drwxrwxr-x 2 me me 4096 2007-10-26 17:20 Pictures drwxrwxr-x 2 me me 4096 2007-10-26 17:20 Public drwxrwxr-x 2 me me 4096 2007-10-26 17:20 Templates drwxrwxr-x 2 me me 4096 2007-10-26 17:20 Videos``` |
| `ls -lt` |  the “l” option to produce long format output, and the “t” option to sort the result by the file's modification time. | ```ls -lt /usr/bin```<br> or <br>```ls -lt /Documents``` | ... |
| `ls -lt --reverse`<br> | We'll add the long option “--reverse” to reverse the order of the sort: | ```ls -l --reverse```<br> or <br>```ls -lt --reverse /Documents``` | ... |
| `ls -a` | Lists all files, even hidden files, that begin with a period | <br>```ls -la /usr``` | ... |
| `ls -A` |  Like the -a option above except it does not list . (current directory) and .. (parent directory). | ```ls /usr/bin``` | ... |
| `ls -d` | Ordinarily, if a directory is specified, ls will list the contents of the directory, not the directory itself. | ```ls -ld``` | ... |
| `ls -F` | This option will append an indicator character to the end of each listed name. For example, a “/” if the name is a directory. | ```ls -F```<br> | ... |
| `ls -h` | In long format listings, display file sizes in human readable format rather than in bytes. | ```ls -h```<br> | ... |
| `ls -r` | Display the results in reverse order. Normally, ls displays its results in ascending alphabetical order. | ```ls -lr``` | ... |
| `ls -S` | Sort results by file size. | ```ls -lS``` | ... |
| `ls -t` | Sort by modification time. | ```ls -lt``` | ... |
| `ls -lrshtd`| You can use all of them together too. | ```ls -lhd``` | ... |
| `file` | to determine a file's type. | <br>```file picture.jpg``` | ```picture.jpg: JPEG image data, JFIF standard 1.01``` |
| `less` | Viewing File Contents With less. The less command is a program to view text files. | ```less myfile.pdf``` | ```HEY Welcome to linux``` |
| `ls -S` | Sort results by file size. | ```ls -lS``` | ... |
| `ls -t` | Sort by modification time. | ```ls -lt``` | ... |
### ***Note that command options, like filenames in Linux, are case-sensitive.***
# 3.1 A Longer Look At Long Format and its meanings
```bash
-rw-r--r-- 1 root root 3576296 2007-04-03 11:05 Experience ubuntu.ogg
```
**-rw-r--r--**: Access rights to the file. The first character indicates the 
type of file. Among the different types, a leading dash 
means a regular file, while a “d” indicates a directory. 
The next three characters are the access rights for the 
file's owner, the next three are for members of the file's 
group, and the final three are for everyone else. The full 
meaning of this is discussed in Chapter 9 – Permissions.
```bash
-rw-r--r-- 1 root root 3576296 2007-04-03 11:05 Experience ubuntu.ogg
```
**1**: File's number of hard links. See the discussion of linkslater in this chapter.

**root**: The username of the file's owner.

**root**: The name of the group which owns the file.

**32059**: Size of the file in bytes.

**2007-04-03 11:05**: Date and time of the file's last modification.

**oo-cd-cover.odf**: Name of the file.

&#11088;***Remember the copy and paste trick!***: If you are using a mouse, you can double 
click on a filename to copy it and middle click to paste it into commands.

## End of chapter 03
Thanks for reading if you found these notes helpful, don't forget to start this repository! Also feel free to connect with me on Linkedin using the link in my profile.
