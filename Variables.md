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

### Basics of shell script
```
#!/usr/bin/bash
echo "Hello this is my first shell script" 
```
First line (shebang) consist of path consisting path of bash shell . This is must for every shell script. Executing this shell script require execute permission.
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls -l
total 4
-rw-rw-r-- 1 myubuntu myubuntu 62 Jul  1 20:52 first.sh
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ vi first.sh 
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls -l
total 4
-rw-rw-r-- 1 myubuntu myubuntu 60 Jul  1 20:56 first.sh
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ chmod +x first.sh 
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls -l
total 4
-rwxrwxr-x 1 myubuntu myubuntu 60 Jul  1 20:56 <font color="#4E9A06"><b>first.sh</b></font>
</pre>

Once execute permission is given then in order to run issue command `./{shellScriptName}`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./first.sh 
Hello this is my first shell script
</pre>

### Running shell script from another shell script
Lets create second.sh shell script and invoke first.sh from it
```
#!/usr/bin/bash
./first.sh
```
./{path of the shell script} should be placed in the shell script. Now Let's run 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./second.sh 
Hello this is my first shell script</pre>
