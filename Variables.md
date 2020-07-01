# Variables
### Naming a variable
* Variable name should start from a-z or A-Z followed by _ or digits 0-9
* x=13 is the proper way to declare variable

### Storing integer in a variable
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ x=5
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo &quot;$x&quot;
5
</pre>

### Storing String in a variable
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ x=SHELL
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo &quot;$x&quot;
SHELL
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ x=&quot;Bash Shell Scripting&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo &quot;$x&quot;
Bash Shell Scripting
</pre>

### Storing float in a variable
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ x=10.23
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo &quot;$x&quot;
10.23
</pre>

### Storing output of a command in a variable
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ x=$(ls)
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo &quot;$x&quot;
Dockerfile
dockerfileforCustomNginx
err.txt
nodeApp
output.txt
StaticWebsite
t1.txt
t2.txt
</pre>

