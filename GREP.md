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

### Use of v flag with grep
v flag is used for displaying lines which doesn't consist the string
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -v &quot;Four&quot; grepUsage.txt 
One line of lines
Two line of lines
Three line of lines
Five line of lines
Six line of lines
Seven line of lines
End of lines of lines
</pre>

### Use of o flag with grep
o flag is used for displaying the string
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -o &quot;Four&quot; grepUsage.txt 
<font color="#CC0000"><b>Four</b></font>
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ </pre>

### Use of n flag with grep
n flag is used for displaying the line number
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -n &quot;Four&quot; grepUsage.txt 
<font color="#4E9A06">4</font><font color="#06989A">:</font><font color="#CC0000"><b>Four</b></font> line of lines
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$</pre>

### Use of c flag with grep
c flag is used for displaying the matched number of lines
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -cw &quot;line&quot; grepUsage.txt 
7
</pre>

### Use of A flag with grep
A flag is used for displaying lines after the match
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -A3 &quot;Three&quot; grepUsage.txt 
<font color="#CC0000"><b>Three</b></font> line of lines
Four line of lines
Five line of lines
Six line of lines
</pre>

### Use of B flag with grep
B flag is used for displaying lines after the match
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -B2 &quot;Three&quot; grepUsage.txt 
One line of lines
Two line of lines
<font color="#CC0000"><b>Three</b></font> line of lines
</pre>

### Use of C flag with grep
C flag is used for displaying lines after and before the match
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -C2 &quot;Three&quot; grepUsage.txt 
One line of lines
Two line of lines
<font color="#CC0000"><b>Three</b></font> line of lines
Four line of lines
Five line of lines
</pre>

### Use of r flag with grep
r flag is for recursive
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop</b></font>$ ls
<font color="#3465A4"><b>docKerFile</b></font>  <font color="#3465A4"><b>gitDockerCourse</b></font>  <font color="#3465A4"><b>shellScripts</b></font>
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop</b></font>$ grep &quot;bash&quot; *
grep: docKerFile: Is a directory
grep: gitDockerCourse: Is a directory
grep: shellScripts: Is a directory
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop</b></font>$ grep -r &quot;bash&quot; *
<font color="#75507B">shellScripts/first.sh</font><font color="#06989A">:</font>#!/usr/bin/<font color="#CC0000"><b>bash</b></font>
<font color="#75507B">shellScripts/third.sh</font><font color="#06989A">:</font>#!/usr/bin/<font color="#CC0000"><b>bash</b></font>
<font color="#75507B">shellScripts/second.sh</font><font color="#06989A">:</font>#!/usr/bin/<font color="#CC0000"><b>bash</b></font>
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop</b></font>$ 
</pre> 

### Use of l flag with grep
l flag will display the file name
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop</b></font>$ grep -rl &quot;bash&quot; *
<font color="#75507B">shellScripts/first.sh</font>
<font color="#75507B">shellScripts/third.sh</font>
<font color="#75507B">shellScripts/second.sh</font>
</pre>

### Use of f flag
f flag is used to read the search string from a file
Let's create a file search.txt 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat search.txt 
Three
Seven
Two
</pre>
Now let's use -f flag
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -f search.txt grepUsage.txt
<font color="#CC0000"><b>Two</b></font> line of lines
<font color="#CC0000"><b>Three</b></font> line of lines
<font color="#CC0000"><b>Seven</b></font> line of lines
</pre>

### Use of e flag
e flag can be used to search multiple string 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -e &quot;Three&quot; -e &quot;Seven&quot; -e &quot;Two&quot; grepUsage.txt 
<font color="#CC0000"><b>Two</b></font> line of lines
<font color="#CC0000"><b>Three</b></font> line of lines
<font color="#CC0000"><b>Seven</b></font> line of lines
</pre>

### Use of E flag
E flag is used for patterns
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -oE &quot;li(.*?)&quot; grepUsage.txt 
<font color="#CC0000"><b>line of lines</b></font>
<font color="#CC0000"><b>line of lines</b></font>
<font color="#CC0000"><b>line of lines</b></font>
<font color="#CC0000"><b>line of lines</b></font>
<font color="#CC0000"><b>line of lines</b></font>
<font color="#CC0000"><b>line of lines</b></font>
<font color="#CC0000"><b>line of lines</b></font>
<font color="#CC0000"><b>lines of lines</b></font>
</pre>

