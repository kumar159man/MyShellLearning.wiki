# CUT command
Cut command is used to grab something from command output or a file content

With cut c,b and f flags are used

In UTF-8 encoding c-character and b-bytes are same

### c flag
Let's display first character of the file
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat cut.txt 
This is line one
This is line two
This is line three
This is line four
This is line five
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -c 1 cut.txt 
T
T
T
T
T
</pre>

Let's grab the first byte of the file

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -b 1 cut.txt 
T
T
T
T
T
</pre>

Let's display first 10 charecters
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -c 1-10 cut.txt 
This is li
This is li
This is li
This is li
This is li
</pre>
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -c -10 cut.txt 
This is li
This is li
This is li
This is li
This is li
</pre>
Display all characters
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -c 1- cut.txt 
This is line one
This is line two
This is line three
This is line four
This is line five
</pre>

### Fields f flag
By default cut has tab as a field delimiter

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -f 1 cut.txt 
This
This
This
This
This
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -f 1- cut.txt 
This	is	line	one
This	is	line	two
This	is	line	three
This	is	line	four
This	is	line	five
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -f -3 cut.txt 
This	is	line
This	is	line
This	is	line
This	is	line
This	is	line
</pre>

### Working on other delimiter
-d should be used to specify the delimiter
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -d &quot; &quot; -f 4 cut.txt 
one
two
three
four
five
</pre>

### Printing the result with other delimiter
If we want to get the result with other delimiter use --output-delimiter flag
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -d &quot; &quot; -f -3 cut.txt --output-delimiter=&quot;|&quot;
This|is|line
This|is|line
This|is|line
This|is|line
This|is|line
</pre>

### use of s flag
Let's have the content of the file as 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat cut.txt 
This is line one
This is line two
This is line three
This is line four
This is line five

This	is	line	one	delimited	by	tab
This	is	line	two	delimited	by	tab
This	is	line	three	delimited	by	tab
</pre>

File has both tab and space as a delimiter
let's use cut operations
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -d &quot; &quot; -f -3 cut.txt
This is line
This is line
This is line
This is line
This is line

This	is	line	one	delimited	by	tab
This	is	line	two	delimited	by	tab
This	is	line	three	delimited	by	tab
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -f -3 cut.txt
This is line one
This is line two
This is line three
This is line four
This is line five

This	is	line
This	is	line
This	is	line
</pre>
In order to get a proper out put s flag is used
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -d &quot; &quot; -sf -3 cut.txt
This is line
This is line
This is line
This is line
This is line
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cut -sf -3 cut.txt
This	is	line
This	is	line
This	is	line
</pre>