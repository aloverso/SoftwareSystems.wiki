For my deep dive, I created a [presentation](http://prezi.com/uew9khbhg3sq/?utm_campaign=share&utm_medium=copy&rc=ex0share) to teach the basics of Regular Expressions, Grep, Sed, and Awk. I also created a short [puzzle](https://github.com/aloverso/SoftwareSystems/tree/master/deep_dives/haley_deep_dive) exercise to be solved using these tools.

The information covered in the presentation is summarized below.

[**Regular Expressions**](#regular-expressions) | [**Grep**](#grep) | [**Sed**](#sed) | [**Awk**](#awk)

---------------------
## Regular Expressions
[Back to Top](#)

A **regular expression** is a sequence of characters that define a search pattern.
* **Regular characters** have literal meanings.
* **Metacharacters** have special meanings.
* We use them together to create **patterns**.

Some examples of metacharacters:

![http://2.bp.blogspot.com/--t860ysZGE8/UVrWA6nO3LI/AAAAAAAAAvg/9oaDmYmD4Fo/s1600/regular-expressions-cheat-sheet.png](http://2.bp.blogspot.com/--t860ysZGE8/UVrWA6nO3LI/AAAAAAAAAvg/9oaDmYmD4Fo/s1600/regular-expressions-cheat-sheet.png)

Some examples of regular expressions and what they translate to:
* `pattern` = `pattern`
* `gr(a|e)y` = `gray`, `grey`
* `colou?r` = `color`, `colour`
* `ab*c` = `ac`, `abc`, `abbc`, `abbbc`, ...
* `ab+c` = `abc`, `abbc`, `abbbc`, ...

## Grep
[Back to Top](#)

A Unix command-line utility for searching file(s) for lines that contain a regular expression pattern.

Stands for: **G**lobally search a **R**egular **E**xpression and **P**rint

##### How to Use:
`grep [options] pattern [files]`
* Searches input file(s) if specified, defaults to Standard Input otherwise.
* Reports results on Standard Output.

##### Some Options:
* `-c`: Displays the number of matched lines.
* `-i`: Ignores case sensitivity.
* `-n`: Displays the matched lines and their line numbers.
* `-v`: Displays all lines that DO NOT match.
* `-w`: Matches the whole word.

##### Examples:
`grep apple *.txt`

* Searches all _.txt_ files for the pattern `apple`.

`grep -n patterns? file1`

* Searches _file1_ for the regular expression `patterns?` and displays line numbers in the results.

## Sed
[Back to Top](#)

A Unix utility that parses and transforms text using a simple, compact programming language.  Evolved as a successor to Grep.

Stands for: **S**tream **Ed**itor

##### How to Use:
`sed  's/pattern/replace/g'  inputFile  >  outputFile`
* Most commonly used for substitutions (find and replace).
* Can also be used for deleting, appending, inserting, etc.
* Uses specified input and output files, otherwise defaults to Standard Input and Output.

##### Some Options:
* `s/` at the beginning of a command means "substitute".
* `/g` at the end of a command means "global" and tells Sed to perform an operation on every match on a line, not just the first match.
* Multiple commands can be used together if written in a _.sed_ file and excecuted with the `-f` option.
* In-place file editing can be done with the `-i` option.

##### Examples:
`sed  -i  's/password/REDACTED/g'  login-info`
* Replaces all instances of the regular expression `password` with `REDACTED` in the _login-info_ file (in place).  (There are single quotes around the program so the shell won't try to interpret it.)

`sed  -f  transform.sed  before.txt  >  after.txt`
* Performs the Sed operations written in the _transform.sed_ file on the _before.txt_ file and writes the output to the _after.txt_ file.

## Awk
[Back to Top](#)

An interpreted programming language for text processing, typically used for data extraction and reporting.  Standard feature of Unix-like operating systems.

Name derived from authors: **A**ho, **W**einberger, **K**ernighan

##### How to Use:
`pattern { action }`
* The **pattern** specifies when an action is performed, and is typically a regular expression.
* If the pattern condition is true, then the **action** is taken.  Using a pattern is optional, and actions without patterns will always be performed.
* `BEGIN` and `END` are also common patterns, meaning before and after any lines are read, respectively.
* Uses specified input and output files, otherwise defaults to Standard Input and Output.

##### Some Options:

* Multiple commands can be used together if written in a _.awk_ file and excecuted with the `-f` option.
* Awk can print, create variables, do calculations, perform checks, use _for_ loops, etc.
* It's an entire programming language, so there's _a lot_ more it can do that isn't covered here.

##### Examples:

`awk '/li/ { print $0 }' mail-list`
* Prints all lines containing the regular expression `li` in the file _mail-list_.  `$0` refers to the current line.  (There are single quotes around the program so the shell won't try to interpret it.)

`awk -f program-file input-file`

* Executes the Awk commands in the _program-file_ file using the _input-file_ file as input.