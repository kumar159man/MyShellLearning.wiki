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

### Slicing of a string 
slicing can be done through cut command
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ d=&quot;Chelsea&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo $d | cut -c 1,3
Ce
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ c=&quot;Chelsea&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo &quot;${c:0}&quot;
Chelsea
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo &quot;${c:1}&quot;
helsea
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo &quot;${c:2:1}&quot;
e
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo &quot;${c:2:3}&quot;
els
</pre>

### Multi-line comments 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat third.sh 
#!/usr/bin/bash
source ./variables.txt
. ./first.sh
echo &quot;Value of x is $x&quot;
echo &quot;Value of y is $y&quot;
echo &quot;Value of dog is $dog&quot;

&lt;&lt;mycomment1
echo &quot;Comment line1&quot;
echo &quot;Comment line2&quot;
echo &quot;Comment line3&quot;
mycomment1
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./third.sh 
Hello this is my first shell script
Value of x is 18
Value of y is 20
Value of dog is Chelsea
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ </pre>

### shell script to install tomcat
Applying these concepts and creating script for installing tomcat
[tomcat installation script](https://github.com/kumar159man/MyShellLearning/blob/master/installTomcat.sh)