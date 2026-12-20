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



