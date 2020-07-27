# Command Chaining

### Command Chaining using semicolon(;)
`cmd1 ; cmd2 ; cmd3` 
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
`cmd1 && cmd2 && cmd3` cmd3 will only execute when there is succesful execution of cmd1 and cmd2 commands
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ pwd &amp;&amp; ls &amp;&amp; date
/home/myubuntu
<font color="#3465A4"><b>Desktop</b></font>  <font color="#3465A4"><b>Documents</b></font>  <font color="#3465A4"><b>Downloads</b></font>  get-docker.sh  <font color="#3465A4"><b>Music</b></font>  <font color="#3465A4"><b>Pictures</b></font>  <font color="#3465A4"><b>Public</b></font>  <font color="#3465A4"><b>Templates</b></font>  <font color="#3465A4"><b>Videos</b></font>
Wednesday 08 July 2020 03:05:08 PM IST
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ [[ -e first.sh ]] &amp;&amp; echo &quot;File Exists&quot; &amp;&amp; cat first.sh 
File Exists
#!/usr/bin/bash
echo &quot;Hello this is my first shell script&quot;
dog=&quot;Chelsea&quot; 
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ date &amp;&amp; pwe &amp;&amp; ls -ltr
Wednesday 08 July 2020 03:18:42 PM IST

Command &apos;pwe&apos; not found, did you mean:

  command &apos;wpe&apos; from deb xwpe (1.5.30a-2.1build3)
  command &apos;xwe&apos; from deb xwpe (1.5.30a-2.1build3)
  command &apos;pee&apos; from deb moreutils (0.63-1)
  command &apos;we&apos; from deb xwpe (1.5.30a-2.1build3)
  command &apos;pwd&apos; from deb coreutils (8.30-3ubuntu2)

Try: sudo apt install &lt;deb name&gt;
</pre>

### Command Chaining using logical OR (||)
`cmd1 || cmd2`  cmd2 will only execute when cmd1 will fail
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ djsf || date
djsf: command not found
Wednesday 08 July 2020 03:27:03 PM IST
</pre>


### Clubbing Logical AND with Logical OR
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls
<font color="#4E9A06"><b>case1.sh</b></font>  <font color="#4E9A06"><b>case.sh</b></font>  <font color="#4E9A06"><b>cmdArg.sh</b></font>  cut.txt  <font color="#4E9A06"><b>first.sh</b></font>  grepUsage.txt  regex.txt  search.txt  <font color="#4E9A06"><b>second.sh</b></font>  <font color="#4E9A06"><b>third.sh</b></font>  variables.txt
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ [[ -e first.sh ]] &amp;&amp; echo &quot;File is present&quot; || touch first.sh
File is present
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ^C
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ [[ -e first1.sh ]] &amp;&amp; echo &quot;File is present&quot; || touch first1.sh
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ls
<font color="#4E9A06"><b>case1.sh</b></font>  <font color="#4E9A06"><b>case.sh</b></font>  <font color="#4E9A06"><b>cmdArg.sh</b></font>  cut.txt  first1.sh  <font color="#4E9A06"><b>first.sh</b></font>  grepUsage.txt  regex.txt  search.txt  <font color="#4E9A06"><b>second.sh</b></font>  <font color="#4E9A06"><b>third.sh</b></font>  variables.txt
</pre>


### Shell script for taking backup
```
#!/usr/bin/bash
[[ -e /home/myubuntu/Desktop/myShellScriptBackup ]] || mkdir /home/myubuntu/Desktop/myShellScriptBackup
tar -cvf /home/myubuntu/Desktop/myShellScriptBackup/shellScriptBackup_$(date +%d-%b-%y-%H:%M:%S).tar.gz /home/myubuntu/Desktop/shellScripts/
```