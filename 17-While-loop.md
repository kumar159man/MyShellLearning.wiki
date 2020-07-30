# While loop
### infinite while loop
```
#!/usr/bin/bash
while true
do
  echo "This is an infinite loop"
done
```
Another way
```
#!/usr/bin/bash
while :
do
  echo "This is an infinite loop"
done
```
### while loop with commands
```
#!/usr/bin/bash

while i=$(whoami)
do
  echo $i
done
```
This is also an infinite loop it will keep on executing

### while loop with some condition
#!/usr/bin/bash
i=1
while [[ $i -le 10 ]]
do
  echo $i
  (( i++ ))
done

### while loop to read a file
```
#!/usr/bin/bash
while read file
do
  echo $file
done < file.txt
```
* Output
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./while2.sh 
This is first line
This is second line
This is third line
This is fourth line
</pre>

* File content
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat file.txt 
This is first line
This is second line
This is third line
This is fourth line
</pre>

* Reading a file another way
```
#!/usr/bin/bash
cat file.txt |while read file
do
  echo $file
done
```