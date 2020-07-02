# Grep
grep is a command-line utility for searching plain-text data sets for lines that match a regular expression

### Usage of grep
Let's use a sample file
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat grepUsage.txt 
One line of lines
Two line of lines
Three line of lines
Four line of lines
Five line of lines
Six line of lines
Seven line of lines</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep &quot;Three&quot; grepUsage.txt 
<font color="#CC0000"><b>Three</b></font> line of lines
</pre>

If the string is not available then there is no output
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep &quot;Ten&quot; grepUsage.txt 
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ 

</pre>

### Using grep in multiple files
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep &quot;bash&quot; first.sh second.sh
<font color="#75507B">first.sh</font><font color="#06989A">:</font>#!/usr/bin/<font color="#CC0000"><b>bash</b></font>
<font color="#75507B">second.sh</font><font color="#06989A">:</font>#!/usr/bin/<font color="#CC0000"><b>bash</b></font>
</pre>

### Using grep with output of a command
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls | grep &quot;first&quot;
<font color="#CC0000"><b>first</b></font>.sh
</pre>

