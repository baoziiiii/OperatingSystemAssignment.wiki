# What is Uniq
Uniq is a Unix command which, when fed a text file, outputs the file with adjacent identical lines collapsed to one. If a filename is provided on the command line (i.e., uniq FILE) then uniq should open it, read, filter out, print without repeated lines in this file, and then close it. If no filename is provided, uniq should read from standard input.

The traditional UNIX uniq utility can do lots of things, such as:

• -c: count and group preﬁx lines by the number of occurrences

• -d: only print duplicate lines

• -i: ignore differences in case when comparing

# How to use uniq

- uniq example.txt 
- cat example.txt | uniq
- uniq -i example.txt [or] uniq example.txt -i
- uniq -c example.txt [or] uniq example.txt -c 
- uniq -d example.txt [or] uniq example.txt -d
- uniq [any two or three of -i/-c/-d] example.txt 
- uniq [-i/-c/-d] example1.txt example2.txt ...