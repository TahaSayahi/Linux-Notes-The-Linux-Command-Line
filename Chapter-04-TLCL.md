# Chapter 04 Manipulating Files And Directories
> ### !! If you're already familiar with Linux or prefer a quick reference guide skip the explanations and jump straight to (TABLE)s. I also recommend you to do not skip the starred (&#11088;) sections.
# &#11088; Wildcards TABLE 1
***Using wildcards (which is also known as globbing) allow you to select filenames based on patterns of characters. The table below lists the wildcards and what they select:***
| Wildcard | Meaning |
|---|---|
| `*` |  Matches any character that is a member of the specified class. |
| `?` | Matches any single character. |
| `[characters]` |  Matches any character that is a member of the set characters. |
| `[!characters]` | Matches any character that is not a member of the set characters. |
| `[[:class:]]` | Matches any character that is a member of the specified class. |
| `[:alnum:]` |  Matches any alphanumeric character. |
| `[:alpha:]` | Matches any single character. |
| `[:digit:]` |  Matches any character that is a member of the set characters. |
| `[:lower:]` | Matches any character that is not a member of the set characters. |
| `[:upper:]` | Matches any character that is a member of the specified class. |
# &#11088; Wildcard Examples TABLE 2
***Using wildcards makes it possible to construct very sophisticated selection criteria for 
filenames. Here are some examples of patterns and what they match:***
| Pattern | Matches |
|---|---|
| `*` | All files. |
| `g*` | Any file beginning with “g”. |
| `b*.txt` |  Any file beginning with “b” followed by any characters and ending with “.txt”. |
| `Data???` | Any file beginning with “Data” followed by exactly three characters. |
| `[abc]*` | Any file beginning with either an “a”, a “b”, or a “c”. |
| `BACKUP.[0-9][0-9][0-9]` |  Any file beginning with “BACKUP.” followed by exactly three numerals. |
| `[[:upper:]]*` | Any file beginning with an uppercase letter. |
| `[![:digit:]]*` |  Any file not beginning with a numeral. |
| `*[[:lower:]123]` | Any file ending with a lowercase letter or the numerals “1”, “2”, or “3” |
### Wildcards Work In The GUI Too
***Wildcards are especially valuable not only because they are used so frequently on the command line, but are also supported by some graphical file managers.
● In Nautilus (the file manager for GNOME), you can select files using the Edit/Select Pattern menu item. Just enter a file selection pattern with wild cards and the files in the currently viewed directory will be highlighted for selection.
● In some versions of Dolphin and Konqueror (the file managers for KDE), you can enter wildcards directly on the location bar. For example, if you want to see all the files starting with a lowercase “u” in the /usr/bin directory, enter “/usr/bin/u*” in the location bar and it will display the result.***
# &#11088; cp, mkdir, mv, rm & ln Commands TABLE 3
| Command | Description | Example | Result |
|---|---|---|---|
| `mkdir` | The mkdir command is used to create directories. | <br>```mkdir dir1```or<br>```mkdir dir1 dir2 dir3``` | ... |
| `cp` | The cp command copies files or directories. | <br>```cp item1 item2``` | ... |
| `cp` | To copy multiple items (either files or directories) into a directory. | <br>```cp item1 dir1```or<br>```cp dir1 dir2``` | ... |
| `mv` | The mv command performs both file moving and file renaming,<br> depending on how it is used. In either case, the original filename<br> no longer exists after the operation. mv is used in much the same way as cp. | <br>```mv item1 item2```or<br>```mv item1 dir4``` | ... |
| `rm` | The rm command is used to remove (delete) files and directories | <br>```rm file1 file2``` | ... |
| `ln` | The ln command is used to create either hard or symbolic links. | <br>```ln file link``` | HardLink |
| `ln -s` | to create a symbolic link | <br>```ln -s file link``` | SymboLicLink |
# &#11088; cp Useful Options TABLE 4
| Command | Description | Example | Result |
|---|---|---|---|
| `cp -a` | Copy the files and directories and all of their attributes,<br>including ownerships and permissions. | ```cp -a dir1 dir2```<br> | ... |
| `cp -i` | Before overwriting an existing file, prompt the user for confirmation.<br> If this option is not specified, cp will silently overwrite files. | ```cp -i file1 file2```<br> | ... |
| `cp -r` | Recursively copy directories and their contents.<br> This option (or the -a option) is required when copying directories. | ```cp -r dir1 dir2``` | ... |
| `cp -u` | When copying files from one directory to another, only copy files that either don't exist,<br> or are newer than the existing corresponding files, in the destination directory | ```cp -u file1 dir3``` | ... |
| `cp -v` | Display informative messages as the copy is performed. | ```cp -v file1 dir1``` | ... |
| `cp`| More examples | ```cp file1 file2 dir1``` | ... |
| `cp` | Using a wildcard, all the files in dir1 are copied into dir2. dir2 must already exist. | ```cp dir1/* dir2``` | ... |
# &#11088; mv Useful Options TABLE 5
| Command | Description | Example | Result |
|---|---|---|---|
| `mv -i` | Before overwriting an existing file, prompt the user for confirmation.<br> If this option is not specified, mv will silently overwrite files.  | ```mv -i file1 file2``` | ... |
| `mv -r` | Recursively copy directories and their contents.<br> This option (or the -a option) is required when copying directories. | ```mv -r dir1 dir2``` | ... |
| `mv -u` | When copying files from one directory to another, only copy files that either don't exist,<br> or are newer than the existing corresponding files, in the destination directory | ```mv -u file1 dir3``` | ... |
| `mv -v` | Display informative messages as the move is performed. | ```mv -v file1 dir1``` | ... |
| `mv`| More examples | ```mv file1 file2 dir1``` | ... |
# &#11088; rm Useful Options TABLE 6
| Command | Description | Example | Result |
|---|---|---|---|
| `rm -i` | Before overwriting an existing file, prompt the user for confirmation.<br> If this option is not specified, rm will silently delete files  | ```rm -i file1 file2``` | ... |
| `rm -r` | Recursively delete directories. This means that if a directory<br> being deleted has subdirectories, delete them too.<br> To delete a directory, this option must be specified. | ```rm -r dir1 dir2``` | ... |
| `rm -f` | Ignore nonexistent files and do not prompt. This overrides the -i option. | ```rm -rf file1 dir3``` | ... |
| `rm -v` | Display informative messages as the deletion is performed. | ```rm -v file1 file2``` | ... |
### Be Careful With rm
Unix-like operating systems such as Linux do not have an undelete command. Once you delete something with rm, it's gone. Linux assumes you're smart and you know what you're doing.
**A useful tip.**:Whenever you use wildcards with rm (besides carefully checking your typing!), test the wildcard first with ls. This will let you see the files that will be deleted. Then press the up arrow key to recall the command and replace the ls with rm.
# Hard Link
Hard links are the original Unix way of creating links, compared to symbolic links, which are more modern. By default, every file has a single hard link thatgives the file its name. When we create a hard link, we create an additional directory entry for a file.  Hard links have two important limitations:
<br>**1.** A hard link cannot reference a file outside its own file system. This means a link cannot reference a file that is not on the same disk partition as the link itself.
<br>**2.** A hard link may not reference a directory.A hard link is indistinguishable from the file itself. Unlike a symbolic link, when you list a directory containing a hard link you will see no special indication of the link. When a hard link is deleted, the link is removed but the contents of the file itself continue to exist (that is, its space is not deallocated) until all links to the file are deleted.
# Symbolic Link
Symbolic links were created to overcome the limitations of hard links. Symbolic links work by creating a special type of file that contains a text pointer to the referenced file or directory. In this regard, they operate in much the same way as a Windows shortcut though of course, they predate the Windows feature by many years A file pointed to by a symbolic link, and the symbolic link itself are largely indistinguishable from one another. For example, if you write something to the symbolic link, the referenced file is written to. However when you delete a symbolic link, only the link is deleted, not the file itself. If the file is deleted before the symbolic link, the link will continue to exist, but will point to nothing. In this case, the link is said to be broken. In many implementations, the ls command will display broken links in a distinguishing color, such as red, to reveal their presence.
# &#11088; Let's Build A Playground
```bash
[me@linuxbox ~]$ mkdir playground
[me@linuxbox ~]$ cd playground
[me@linuxbox playground]$ mkdir dir1 dir2
[me@linuxbox playground]$ cp /etc/passwd .
[me@linuxbox playground]$ ls -l
[me@linuxbox playground]$ cp -v /etc/passwd .
[me@linuxbox playground]$ cp -i /etc/passwd .
[me@linuxbox playground]$ mv passwd fun
[me@linuxbox playground]$ mv fun dir1
[me@linuxbox playground]$ mv dir1/fun dir2
[me@linuxbox playground]$ mv dir2/fun .
[me@linuxbox playground]$ mv fun dir1
[me@linuxbox playground]$ mv dir1 dir2
[me@linuxbox playground]$ ls -l dir2
[me@linuxbox playground]$ ls -l dir2/dir1
[me@linuxbox playground]$ mv dir2/dir1 .
[me@linuxbox playground]$ mv dir1/fun .
[me@linuxbox playground]$ ln fun fun-hard
[me@linuxbox playground]$ ln fun dir1/fun-hard
[me@linuxbox playground]$ ln fun dir2/fun-hard
[me@linuxbox playground]$ ls -l
[me@linuxbox playground]$ ls -li
[me@linuxbox playground]$ ln -s fun fun-sym
[me@linuxbox playground]$ ln -s ../fun dir1/fun-sym
[me@linuxbox playground]$ ln -s ../fun dir2/fun-sym
[me@linuxbox playground]$ ls -l dir1
[me@linuxbox playground]$ ln -s dir1 dir1-sym
[me@linuxbox playground]$ ls -l
[me@linuxbox playground]$ rm fun-hard
[me@linuxbox playground]$ ls -l
[me@linuxbox playground]$ rm -i fun
[me@linuxbox playground]$ ls -l
[me@linuxbox playground]$ less fun-sym
[me@linuxbox playground]$ rm fun-sym dir1-sym
[me@linuxbox playground]$ ls -l
[me@linuxbox playground]$ cd
[me@linuxbox ~]$ rm -r playground
```
