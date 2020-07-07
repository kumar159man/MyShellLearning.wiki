# Arithmetic Operations
By default shell takes a variable type as string 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ x=5
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ y=5
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ sum=$x+$y
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $sum
5+5
</pre>

### How to perform arithmetic operations
**Sum**
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ x=5
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ y=3
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ((sum=x+y))
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $sum
8
</pre>

**Substraction**
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ((sub=x-y))
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $sub
2
</pre>

**Multiplication**
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ((mul=x*y))
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $mul
15
</pre>

**Modulus**
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ((rem=x%y))
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $rem
2
</pre>

**Division**
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ((div=x/y))
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ echo $div
1
</pre>

If we see the division result is not proper. (()) is not suited for float values
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ a=5.6
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ b=3.2
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ((sum=a+b))
bash: ((: 5.6: syntax error: invalid arithmetic operator (error token is &quot;.6&quot;)
</pre>


### Handling float values
bc -> bash calculator is used to handle floating point numbers
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ a=3.6
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ b=4.5
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ bc&lt;&lt;&lt;&quot;$a+$b&quot;
8.1
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ x=10
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ y=3
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ bc&lt;&lt;&lt;&quot;$x/$y&quot;
3
</pre>

After using bc also we are not able to see the exact result
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ bc&lt;&lt;&lt;&quot;scale=2; $x/$y&quot;
3.33
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ bc&lt;&lt;&lt;&quot;scale=3; $x/$y&quot;
3.333
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ bc&lt;&lt;&lt;&quot;scale=4; $x/$y&quot;
3.3333
</pre>


