# Chapter 02 Navigation
> ### !! If you're already familiar with Linux or prefer a quick reference guide skip the explanations and jump straight to (TABLE)s. I also recommend you to do not skip the starred (&#11088;) sections. 
The first thing we need to learn (besides just typing) is how to navigate the file system on 
our Linux system. In this chapter we will introduce the following commands:
`pwd`: Print name of current working directory.
`cd`: Change directory.
`ls`: List directory contents.
## 2.1 Understanding The File System Tree
Like Windows, a Unix-like operating system such as Linux organizes its files in what is 
called a hierarchical directory structure. This means that they are organized in a tree-like 
pattern of directories (sometimes called folders in other systems), which may contain 
files and other directories. The first directory in the file system is called the root directory.
The root directory contains files and subdirectories, which contain more files and 
subdirectories and so on and so on.
Note that unlike Windows, which has a separate file system tree for each storage device, 
Unix-like systems such as Linux always have a single file system tree, regardless of how 
many drives or storage devices are attached to the computer. Storage devices are attached 
(or more correctly, mounted) at various points on the tree according to the whims of the 
system administrator, the person (or persons) responsible for the maintenance of the system.
## 2.2 The Current Working Directory
The directory we are standing in is 
called the current working directory. To display the current working directory, we use the 
**pwd** (print working directory) command. When we first log in to our system (or start a terminal emulator session) our current 
working directory is set to our home directory.
## 2.3 Listing The Contents Of A Directory
To list the files and directories in the current working directory, we use the ls command. We can use the ls command to list the contents of any directory, not just the 
current working directory, and there are many other fun things it can do as well. We'll 
spend more time with ls in the next chapter.
## 2.4 Changing The Current Working Directory
To change your working directory (where we are standing in our tree-shaped maze) we 
use the cd command. To do this, type cd followed by the pathname of the desired working
directory. A pathname is the route we take along the branches of the tree to get to the 
directory we want. Pathnames can be specified in one of two different ways; as absolute 
pathnames or as relative pathnames. Let's deal with absolute pathnames first.
**Absolute Pathnames** An absolute pathname begins with the root directory and follows the tree branch by 
branch until the path to the desired directory or file is completed. For example, there is a 
directory on your system in which most of your system's programs are installed. The 
pathname of the directory is /usr/bin. This means from the root directory (represented 
by the leading slash in the pathname) there is a directory called "usr" which contains a di
rectory called "bin".
```bash
[me@linuxbox ~]$ cd /usr/bin
[me@linuxbox bin]$ pwd
/usr/bin
[me@linuxbox bin]$ ls
...Listing of many, many files ...
```
Now we can see that we have changed the current working directory to /usr/bin and 
that it is full of files. Notice how the shell prompt has changed? As a convenience, it is 
usually set up to automatically display the name of the working directory.
**Relative Pathnames** Where an absolute pathname starts from the root directory and leads to its destination, a 
relative pathname starts from the working directory. To do this, it uses a couple of special 
symbols to represent relative positions in the file system tree. These special symbols are 
"." (dot) and ".." (dot dot).
The "." symbol refers to the working directory and the ".." symbol refers to the working 
directory's parent directory. Here is how it works. Let's change the working directory to /usr/bin again:
```bash
[me@linuxbox ~]$ cd /usr/bin
[me@linuxbox bin]$ pwd
/usr/bin
```
Okay, now let's say that we wanted to change the working directory to the parent of 
/usr/bin which is /usr. We could do that two different ways. Either with an absolute 
pathname:
```bash
[me@linuxbox bin]$ cd /usr
[me@linuxbox usr]$ pwd
/usr
```
Or, with a relative pathname:
```bash
[me@linuxbox bin]$ cd ..
[me@linuxbox usr]$ pwd
/usr
```
**Two different methods with identical results. Which one should we use? The one that 
requires the least typing!**
Likewise, we can change the working directory from /usr to /usr/bin in two 
different ways. Either using an absolute pathname:
```bash
[me@linuxbox usr]$ cd /usr/bin
[me@linuxbox bin]$ pwd
/usr/bin
```
Or, with a relative pathname:
```bash
[me@linuxbox usr]$ cd ./bin
[me@linuxbox bin]$ pwd
/usr/bin
```
Now, there is something important that I must point out here. In almost all cases, you can omit the "./". It is implied. Typing:
```bash
[me@linuxbox usr]$ cd bin
```
# &#11088;TABLE 1
| Commands | Result | Description | Example |
|---|---|---|---|
| `pwd` | /home/me | displays the current working directory. | ... |
| `ls` | Desktop  Documents  Music  Pictures  Public  Templates  Videos |  Lists directory contents. | ... |
| `cd /Documents ` | ... | Changes directory. | cd /usr/bin |
| `cd` | ... | Changes the working directory to your home directory.. | ... |
| `cd .` | ... | The "." symbol refers to working directory |  cd ./bin |
| `cd ..` | /home/me | Changes the working directory to the previous working directory. | ... |
| `cd -` | ... |  Changes the working directory to the previous working directory. | ... |

## End of chapter 02
Thanks for reading if you found these notes helpful, don't forget to start this repository! Also feel free to connect with me on Linkedin using the link in my profile.




