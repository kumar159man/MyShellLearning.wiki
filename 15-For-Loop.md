# FOR loop
### Basic shell script to demonstrate for loop
```
#!/usr/bin/bash
for i in 1 2 3 4 5
do
   echo "This is iteration $i"
done
```

**Output**
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./for1.sh 
This is iteration 1
This is iteration 2
This is iteration 3
This is iteration 4
This is iteration 5
</pre>

Shell script to check execute permission for every file in a directory
```
#!/usr/bin/bash
if [[ $# -ne 1 ]]
then
     echo "You missed to enter the path as command line argument"
     exit
fi

for fileName in $(ls $1)
do
   [[ -x $fileName ]] && echo "$fileName has execute permission" || echo "$fileName do not have execute permission" 
done   
```
Same script can be implemented with if else block
```
#!/usr/bin/bash
if [[ $# -ne 1 ]]
then
     echo "You missed to enter the path as command line argument"
     exit
fi

for fileName in $(ls $1)
do
   if [[ -x $fileName ]]
   then
       echo "$fileName has execute permission"
   else
       echo "$fileName do not have execute permission"
   fi 
done   
```

### C type FOR loop
for loop to print even numbers from 1-100
```
#!/usr/bin/bash
for((c=2;c<=100;c+=2))
do
   echo $c
done
```

### Infinite for loop
```
#!/usr/bin/bash
for((;;))
do
   echo "This one is infinite for loop"
done
```


