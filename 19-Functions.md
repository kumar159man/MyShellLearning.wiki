# Functions
### Defining a function
One way to define a function is shown below
```
#!/usr/bin/bash

#Define a function
add()
{
   num1=5
   num2=10
   sum=$(($num1+$num2))
   echo "Sum is $sum"
}

# Call the function
add
```
defining a function with function keyword

```
#!/usr/bin/bash

#Define a function
function add
{
   num1=5
   num2=10
   sum=$(($num1+$num2))
   echo "Sum is $sum"
}

# Call the function
add
```
### What happens when we call a function before defining it
```
#!/usr/bin/bash

# Call the function
add

#Define a function
function add
{
   num1=5
   num2=10
   sum=$(($num1+$num2))
   echo "Sum is $sum"
}
```
Output
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ ./func1.sh 
./func1.sh: line 4: add: command not found
</pre>


