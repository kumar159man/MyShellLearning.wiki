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


### Accessing variables from other shell script or file
Lets create a file and have variables x and y
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat variables.txt 
x=18
y=20
</pre>
Also let's create another variable in a shell script
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat first.sh 
#!/usr/bin/bash
echo &quot;Hello this is my first shell script&quot;
dog=&quot;Chelsea&quot; 
</pre>

Content of shell script where we are accesing variables from a file
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat third.sh 
#!/usr/bin/bash
source ./variables.txt
. ./first.sh
echo &quot;Value of x is $x&quot;
echo &quot;Value of y is $y&quot;
echo &quot;Value of dog is $dog&quot;
</pre>
**source** and **. ** is used to access the variable in the shell script from another file
Output
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./third.sh
Hello this is my first shell script
Value of x is 18
Value of y is 20
Value of dog is Chelsea
</pre>

### Storing exit status in a variable
In Linux execution of command returns an exit code . exit code ranges from 0-255. 
Through `$?`we can get exit status
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls
<font color="#4E9A06"><b>first.sh</b></font>  <font color="#4E9A06"><b>second.sh</b></font>  <font color="#4E9A06"><b>third.sh</b></font>  variables.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo $?
0
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ lddf

Command &apos;lddf&apos; not found, did you mean:

  command &apos;ldd&apos; from deb libc-bin (2.31-0ubuntu9)
  command &apos;ldrdf&apos; from deb nasm (2.14.02-1)

Try: sudo apt install &lt;deb name&gt;

<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo $?
127
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls -ltr
total 16
-rwxrwxr-x 1 myubuntu myubuntu  27 Jul  1 21:01 <font color="#4E9A06"><b>second.sh</b></font>
-rw-rw-r-- 1 myubuntu myubuntu  10 Jul  1 21:08 variables.txt
-rwxrwxr-x 1 myubuntu myubuntu  74 Jul  1 21:13 <font color="#4E9A06"><b>first.sh</b></font>
-rwxrwxr-x 1 myubuntu myubuntu 128 Jul  1 21:17 <font color="#4E9A06"><b>third.sh</b></font>
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo $?
0
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls -xyz
ls: invalid option -- &apos;y&apos;
Try &apos;ls --help&apos; for more information.
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo $?
2
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls
<font color="#4E9A06"><b>first.sh</b></font>  <font color="#4E9A06"><b>second.sh</b></font>  <font color="#4E9A06"><b>third.sh</b></font>  variables.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ exit_status=$?
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ echo &quot;$exit_status&quot;
0
</pre>
