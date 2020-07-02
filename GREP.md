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
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls
<font color="#4E9A06"><b>first.sh</b></font>  grepUsage.txt  <font color="#4E9A06"><b>second.sh</b></font>  <font color="#4E9A06"><b>third.sh</b></font>  variables.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls | grep &quot;first&quot;
<font color="#CC0000"><b>first</b></font>.sh
</pre>

### grep with i flag
i is the flag for ignoring case
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat grepUsage.txt 
One line of lines
Two line of lines
Three line of lines
Four line of lines
Five line of lines
Six line of lines
Seven line of lines
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep &quot;one&quot; grepUsage.txt 
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ </pre>

Let's use -i flag
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -i &quot;one&quot; grepUsage.txt 
<font color="#CC0000"><b>One</b></font> line of lines
</pre>

### Use of w flag with grep
w flag is used for matching a word

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep &quot;line&quot; grepUsage.txt 
One <font color="#CC0000"><b>line</b></font> of <font color="#CC0000"><b>line</b></font>s
Two <font color="#CC0000"><b>line</b></font> of <font color="#CC0000"><b>line</b></font>s
Three <font color="#CC0000"><b>line</b></font> of <font color="#CC0000"><b>line</b></font>s
Four <font color="#CC0000"><b>line</b></font> of <font color="#CC0000"><b>line</b></font>s
Five <font color="#CC0000"><b>line</b></font> of <font color="#CC0000"><b>line</b></font>s
Six <font color="#CC0000"><b>line</b></font> of <font color="#CC0000"><b>line</b></font>s
Seven <font color="#CC0000"><b>line</b></font> of <font color="#CC0000"><b>line</b></font>s
End of <font color="#CC0000"><b>line</b></font>s of <font color="#CC0000"><b>line</b></font>s
</pre>

if w flag is not used then grep also filters lines
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -w &quot;line&quot; grepUsage.txt 
One <font color="#CC0000"><b>line</b></font> of lines
Two <font color="#CC0000"><b>line</b></font> of lines
Three <font color="#CC0000"><b>line</b></font> of lines
Four <font color="#CC0000"><b>line</b></font> of lines
Five <font color="#CC0000"><b>line</b></font> of lines
Six <font color="#CC0000"><b>line</b></font> of lines
Seven <font color="#CC0000"><b>line</b></font> of lines
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ </pre>



