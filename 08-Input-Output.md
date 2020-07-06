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
