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