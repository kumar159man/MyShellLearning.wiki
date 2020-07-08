# Command Chaining

### Command Chaining using semicolon(;)
cmd1 ; cmd2 ; cmd3 
Through semicolon we can execute multiple commands irrespective of command sucess/failure
 <pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ pwd;ls;date
/home/myubuntu/Desktop/shellScripts
<font color="#4E9A06"><b>case1.sh</b></font>  <font color="#4E9A06"><b>case.sh</b></font>  <font color="#4E9A06"><b>cmdArg.sh</b></font>  cut.txt  <font color="#4E9A06"><b>first.sh</b></font>  grepUsage.txt  regex.txt  search.txt  <font color="#4E9A06"><b>second.sh</b></font>  <font color="#4E9A06"><b>third.sh</b></font>  variables.txt
Wednesday 08 July 2020 02:50:32 PM IST
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ pwd ; date ; dgthteh
/home/myubuntu/Desktop/shellScripts
Wednesday 08 July 2020 02:51:27 PM IST
dgthteh: command not found
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ x=5;y=10;echo &quot;Sum is $((x+y))&quot;
Sum is 15
</pre>


### Command Chaining using logical AND (&&)
`cmd1 && cmd2 && cmd3` cmd3 will only execute 