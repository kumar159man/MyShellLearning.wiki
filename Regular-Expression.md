# Regular Expression
### Usage of [a-z],[0-9]
Let's create a file
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
cat
bat
rat
mat
hat
sat
</pre>

Let's grab cat
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;[c]at&quot; regex.txt 
<font color="#CC0000"><b>cat</b></font>
</pre>
Let's grab cat, hat and sat
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;[chs]at&quot; regex.txt 
<font color="#CC0000"><b>cat</b></font>
<font color="#CC0000"><b>hat</b></font>
<font color="#CC0000"><b>sat</b></font>
</pre>
let's grab everything which starts with a-z and ends with at
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;[a-z]at&quot; regex.txt 
<font color="#CC0000"><b>cat</b></font>
<font color="#CC0000"><b>bat</b></font>
<font color="#CC0000"><b>rat</b></font>
<font color="#CC0000"><b>mat</b></font>
<font color="#CC0000"><b>hat</b></font>
<font color="#CC0000"><b>sat</b></font>
</pre>

let's grab everything which starts with a-z and ends with at. Except bat and mat


<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;[^bm]at&quot; regex.txt 
<font color="#CC0000"><b>cat</b></font>
<font color="#CC0000"><b>rat</b></font>
<font color="#CC0000"><b>hat</b></font>
<font color="#CC0000"><b>sat</b></font>
</pre>

let's grab everything whose first letter is in range a-m and ends with at
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;[a-m]at&quot; regex.txt 
<font color="#CC0000"><b>cat</b></font>
<font color="#CC0000"><b>bat</b></font>
<font color="#CC0000"><b>mat</b></font>
<font color="#CC0000"><b>hat</b></font>
</pre>

Let's grab words in capital too
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
cat
bat
rat
mat
hat
sat
PAT
Oat
</pre>
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;[a-zA-Z]at&quot; regex.txt 
<font color="#CC0000"><b>cat</b></font>
<font color="#CC0000"><b>bat</b></font>
<font color="#CC0000"><b>rat</b></font>
<font color="#CC0000"><b>mat</b></font>
<font color="#CC0000"><b>hat</b></font>
<font color="#CC0000"><b>sat</b></font>
<font color="#CC0000"><b>Oat</b></font>
</pre>

