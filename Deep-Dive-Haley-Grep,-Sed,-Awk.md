For my deep dive, I create a [presentation](http://prezi.com/uew9khbhg3sq/?utm_campaign=share&utm_medium=copy&rc=ex0share) to teach the basics of Regular Expressions, Grep, Sed, and Awk.  I also created a short [puzzle](https://github.com/aloverso/SoftwareSystems/tree/master/deep_dives/haley_deep_dive) exercise to be solved using the information covered in the presentation.

The information covered in the presentation is summarized below.

---------------------
## Regular Expressions

* A regular expression is a sequence of characters that define a search pattern.
   * **Regular characters** have literal meanings.
   * **Metacharacters** have special meanings.
   * We use them together to create **patterns**.

* Some examples of metacharacters:

![http://2.bp.blogspot.com/--t860ysZGE8/UVrWA6nO3LI/AAAAAAAAAvg/9oaDmYmD4Fo/s1600/regular-expressions-cheat-sheet.png](http://2.bp.blogspot.com/--t860ysZGE8/UVrWA6nO3LI/AAAAAAAAAvg/9oaDmYmD4Fo/s1600/regular-expressions-cheat-sheet.png)

* Some examples of regular expressions and what they translate to:
   * `pattern` = `pattern`
   * `gr(a|e)y` = `gray`, `grey`
   * `colou?r` = `color`, `colour`
   * `ab*c` = `ac`, `abc`, `abbc`, `abbbc`, ...
   * `ab+c` = `abc`, `abbc`, `abbbc`, ...

## Grep

A Unix command-line utility for searching file(s) for lines that contain a regular expression pattern.

Stands for: **G**lobally search a **R**egular **E**xpression and **P**rint

##### How to Use:
`grep [options] pattern [files]`
* Searches input file(s) if specified, defaults to Standard Input otherwise.
* Reports results on Standard Output.

##### Options:
* `-c`: Display the number of matched lines.
* `-i`: Ignore case sensitivity.
* `-n`: Display the matches lines and their line numbers.
* `-v`: Display all lines that DO NOT match.
* `-w`: Match the whole word.

##### Examples:
* `grep apple *.txt`  --  Searches all .txt files for the pattern "apple".
* `grep -n patterns? file1`  --  Searches file1 for "pattern(s)" and displays line numbers in the results.

## Sed

## Awk