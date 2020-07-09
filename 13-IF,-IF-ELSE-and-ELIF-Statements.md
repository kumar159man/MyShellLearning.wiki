#  IF, IF-ELSE and ELIF Statements

### IF statements
Let's write a shell script 

```
#!/usr/bin/bash
echo "This script will not print anthing for odd number"
read -p "Enter a number " num
((mod=num%2))
if [[ $mod -eq 0 ]]
then
    echo "Number is even"
fi 
```

### IF-ELSE statements

```
#!/usr/bin/bash
read -p "Enter first number " num1
read -p "Enter second number " num2
if [[ num1 -ge num2 ]]
then
     echo "$num1 is greater than $num2"
else
     echo "$num2 is greater than $num1"
fi  
```

### elif statement
```
#!/usr/bin/bash
read -p "Enter first number" num1
read -p "Enter second number" num2
read -p "Enter third number" num3
if [[ $num1 -ge $num2 && $num1 -ge $num2 ]]
then
     echo "$num1 is greatest number among three"
elif [[ $num2 -ge $num1 && $num2 -ge $num3 ]]
then
     echo "$num2 is greatest number among three"
else
     echo "$num3 is greatest number among three"
fi
```

