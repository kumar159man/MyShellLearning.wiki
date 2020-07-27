# Input Output commands

As we are aware **echo** is the output command

### Read input from a command line
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ read myname
Manish
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $myname 
Manish
</pre>

**read** command is used to read variables from command line

### Read input from a command line with prompt

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ read -p &quot;What is your pet&apos;s name &quot; petsName
What is your pet&apos;s name Chelsea
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $petsName
Chelsea
</pre>

### Default variable for read
If we don't give any variable name after read then the value get stored in default variable REPLY
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ read -p &quot;Which shell you are using &quot;
Which shell you are using bash
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $REPLY
bash
</pre>

### Command Line /Positional arguments
Let's write a shell script to understand this
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat cmdArg.sh 
#!/usr/bin/bash
echo $0
echo $1
echo $2
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./cmdArg.sh first second
./cmdArg.sh
first
second
</pre>

$0 ->script name
$1 ->first argument

### How to pass space in arguments
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./cmdArg.sh &quot;first arguments&quot; &quot;second arguments&quot;
./cmdArg.sh
first arguments
second arguments
</pre>

### How to get number of command line arguments
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat cmdArg.sh 
#!/usr/bin/bash
echo $0
echo $1
echo $2
echo &quot;Number of arguments $#&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./cmdArg.sh &quot;first arguments&quot; &quot;second arguments&quot;
./cmdArg.sh
first arguments
second arguments
Number of arguments 2
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ </pre>

### How to print all the command line arguments
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat cmdArg.sh 
#!/usr/bin/bash
echo $0
echo $1
echo $2
echo &quot;Number of arguments $#&quot;
echo &quot;Argument list $@&quot;
echo &quot;Argument list $*&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./cmdArg.sh &quot;first arguments&quot; &quot;second arguments&quot;clear
./cmdArg.sh
first arguments
second argumentsclear
Number of arguments 2
Argument list first arguments second argumentsclear
Argument list first arguments second argumentsclear
</pre>

### use {} for positional arguments >=10
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat cmdArg.sh 
#!/usr/bin/bash
echo $0
echo $1
echo $2
**echo 0**
echo &quot;Number of arguments $#&quot;
echo &quot;Argument list $@&quot;
echo &quot;Argument list $*&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./cmdArg.sh first second 3 4 5 6 7 8 9 10
./cmdArg.sh
first
second
**first0**
Number of arguments 10
Argument list first second 3 4 5 6 7 8 9 10
Argument list first second 3 4 5 6 7 8 9 10
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat cmdArg.sh 
#!/usr/bin/bash
echo $0
echo $1
echo $2
**echo ${10}**
echo &quot;Number of arguments $#&quot;
echo &quot;Argument list $@&quot;
echo &quot;Argument list $*&quot;
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./cmdArg.sh first second 3 4 5 6 7 8 9 10
./cmdArg.sh
first
second
**10**
Number of arguments 10
Argument list first second 3 4 5 6 7 8 9 10
Argument list first second 3 4 5 6 7 8 9 10
</pre>
