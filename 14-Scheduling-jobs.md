# Scheduling jobs
Execution of shell script can be scheduled through **at** and **crontab**

### at command
at command can be used for scheduling a job which needs to be executed for one time

Running a shell script to take backup through at command
```
#!/usr/bin/bash
[[ -e /home/myubuntu/Desktop/myShellScriptBackup ]] || mkdir /home/myubuntu/Desktop/myShellScriptBackup
tar -cvf /home/myubuntu/Desktop/myShellScriptBackup/shellScriptBackup_$(date +%d-%b-%y-%H:%M:%S).tar.gz /home/myubuntu/Desktop/shellScripts/
```

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ at 14:40
warning: commands will be executed using /bin/sh
at&gt; bash backup.sh
at&gt; &lt;EOT&gt;
job 3 at Mon Jul 27 14:40:00 2020
</pre>

after giving shell type and script name press Ctrl+d
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ at 14:40
warning: commands will be executed using /bin/sh
at&gt; bash backup.sh
at&gt; &lt;EOT&gt;
job 3 at Mon Jul 27 14:40:00 2020
</pre>

Script ran and backup was created.

