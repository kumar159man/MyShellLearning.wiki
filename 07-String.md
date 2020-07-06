# Strings

### How to get length of a string
Use # to get variable name
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ c=&quot;CHELSEA&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo &quot;Length of the string is ${#c}&quot;
Length of the string is 7
</pre>

### Concatenation of strings
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ c=&quot;Chelsea&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ d=&quot; is a dog&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo &quot;$c$d&quot;
Chelsea is a dog
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ e=$c$d
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo &quot;$e&quot;
Chelsea is a dog
</pre>

### Converting a string to uppercase
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ c=&quot;chelsea&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo &quot;${c^^}&quot;
CHELSEA
</pre>

### Converting a string to lowercase
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo &quot;${c,,}&quot;
chelsea
</pre>

### Commands dirname and basename
dirname and basename commands are very important while working with paths
* dirname-> removes file name from directoy
* basename-> gives only file name

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ dirname /home/myubuntu/Desktop/shellScripts/cut.txt
/home/myubuntu/Desktop/shellScripts
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ basename /home/myubuntu/Desktop/shellScripts/cut.txt
cut.txt
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ d=$(dirname /home/myubuntu/Desktop/shellScripts/cut.txt)
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ e=$(basename /home/myubuntu/Desktop/shellScripts/cut.txt)
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo &quot;$d&quot;
/home/myubuntu/Desktop/shellScripts
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo &quot;$e&quot;
cut.txt
</pre>