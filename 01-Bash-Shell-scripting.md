# BASH shell scripting
### Which shell is there in system
`echo $SHELL`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $SHELL
/bin/bash
</pre>

### Shells available on the system
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ cat /etc/shells
# /etc/shells: valid login shells
/bin/sh
/bin/bash
/usr/bin/bash
/bin/rbash
/usr/bin/rbash
/bin/dash
/usr/bin/dash
</pre>

### How to get path of Bash
`which bash`
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ which bash
/usr/bin/bash
</pre>
### Input output and error re directors
0 -> input redirection
1 -> output redirection
2 -> error redirection

### Input redirection
< is used for input redirection 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ cat &lt; Dockerfile 
FROM ubuntu
LABEL myfirst docker file
RUN apt-get update
RUN apt-get install -y nginx
CMD [&quot;echo&quot;,&quot;Image has been created&quot;]</pre>

### Output redirection
* `>` is used to write in a file
* `>>` is used to append on an existing file
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ ls &gt; output.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ cat output.txt 
Dockerfile
dockerfileforCustomNginx
nodeApp
output.txt
StaticWebsite</pre>

Using 1 to write in a file
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ ls 1&gt;t1.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ cat t1.txt 
Dockerfile
dockerfileforCustomNginx
nodeApp
output.txt
StaticWebsite
t1.txt
</pre>

### Error redirection
Use 2 to redirect the error out put
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ csf 2&gt;err.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ cat err.txt 

Command &apos;csf&apos; not found, did you mean:

  command &apos;qsf&apos; from deb qsf (1.2.7-1.3build3)
  command &apos;sf&apos; from deb ruby-sprite-factory (1.7.1-3)
  command &apos;csh&apos; from deb csh (20110502-5)
  command &apos;csh&apos; from deb tcsh (6.21.00-1)
  command &apos;csc&apos; from deb chicken-bin (5.1.0-1)
  command &apos;gsf&apos; from deb libgsf-bin (1.14.46-1)
  command &apos;cst&apos; from deb imx-code-signing-tool (3.3.0+dfsg-2)
  command &apos;csr&apos; from deb rheolef (7.1-1)
  command &apos;cs&apos; from deb csound (1:6.13.0~dfsg-3build2)
  command &apos;psf&apos; from deb tcm (2.20+TSQD-5build1)
  command &apos;csi&apos; from deb chicken-bin (5.1.0-1)

Try: sudo apt install &lt;deb name&gt;

<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ 
</pre>

### Writing stdout and stderr in the same file

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ ls &amp;&gt;t2.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ cat t2.txt 
Dockerfile
dockerfileforCustomNginx
err.txt
nodeApp
output.txt
StaticWebsite
t1.txt
t2.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ hfdsa &amp;&gt;t2.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ cat t2.txt
hfdsa: command not found
</pre>


## ECHO command
echo is used to display/print in shell scripting

### echo for displaying a string
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo &quot;Hello&quot;
Hello
</pre>

### echo for running command
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo &quot;$(ls)&quot;
Dockerfile
dockerfileforCustomNginx
err.txt
nodeApp
output.txt
StaticWebsite
t1.txt
t2.txt
</pre>

### echo with variable
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
</pre>

### echo with -n flag
n flag will not take the pointer in the new line
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo &quot;Hello&quot;;echo &quot;World&quot;
Hello
World
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo -n &quot;Hello&quot;;echo &quot;World&quot;
HelloWorld
</pre>

### echo with -e flag
-e flag is used if we have \n,\b , \t etc

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/docKerFile</b></font>$ echo -e &quot;Hello this is first line\nThis is second line&quot;
Hello this is first line
This is second line
</pre>








