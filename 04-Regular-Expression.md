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

### Grab repeating characters
Let's create a file 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
bat
rat
0983207447284
3984734327
map
43445
64
abcd
</pre>
Let's grab only numbers from the file
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;[0-9]+&quot; regex.txt 
<font color="#CC0000"><b>0983207447284</b></font>
<font color="#CC0000"><b>3984734327</b></font>
<font color="#CC0000"><b>43445</b></font>
<font color="#CC0000"><b>64</b></font>
</pre>

Let's grab valid mobile numbers from the file<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
1234567890
9753747484
9473930484749
3847439204
4747384748
4847474747720
44729567829034
9999444444
</pre>
Valid mobile number consist of 10 digits
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -wE &quot;[0-9]{10}&quot; regex.txt 
<font color="#CC0000"><b>1234567890</b></font>
<font color="#CC0000"><b>9753747484</b></font>
<font color="#CC0000"><b>3847439204</b></font>
<font color="#CC0000"><b>4747384748</b></font>
<font color="#CC0000"><b>9999444444</b></font>
</pre>
Grab words which are more than 7 characters
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt
mirinda
limca
tom
jerry
pepsi
aquafina
watermellon
pineapple
mackbookpro
chelsea
</pre> 
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -wE &quot;[a-z]{8,}&quot; regex.txt 
<font color="#CC0000"><b>aquafina</b></font>
<font color="#CC0000"><b>watermellon</b></font>
<font color="#CC0000"><b>pineapple</b></font>
<font color="#CC0000"><b>mackbookpro</b></font>
</pre>

Grab words which have no. of charecters between 6-9
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -wE &quot;[a-z]{6,9}&quot; regex.txt 
<font color="#CC0000"><b>mirinda</b></font>
<font color="#CC0000"><b>aquafina</b></font>
<font color="#CC0000"><b>pineapple</b></font>
<font color="#CC0000"><b>chelsea</b></font>
</pre>

### Meta characters
**\w** ->\w matches any word character (equal to [a-zA-Z0-9_])
* **\s** -> \s matches any whitespace character (equal to [\r\n\t\f\v ])
* **\t** -> \t matches a tab character

Grab name and valid mobile number
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
manav 8765123467
raj 9812345678
rahul 7812345679
saurav 7345690132
ralph 8712345670
rocky 8123478562
shilpa 87676765744
shweta 09707986865987
</pre>

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -wE &quot;\w+\s[0-9]{10}&quot; regex.txt 
<font color="#CC0000"><b>manav 8765123467</b></font>
<font color="#CC0000"><b>raj 9812345678</b></font>
<font color="#CC0000"><b>rahul 7812345679</b></font>
<font color="#CC0000"><b>saurav 7345690132</b></font>
<font color="#CC0000"><b>ralph 8712345670</b></font>
<font color="#CC0000"><b>rocky 8123478562</b></font>
</pre>
 
```
Character Group	 Meaning
[:alnum:]	Alphanumeric
[:cntrl:]	Control Character
[:lower:]	Lower case character
[:space:]	Whitespace
[:alpha:]	Alphabetic
[:digit:]	Digit
[:print:]	Printable character
[:upper:]	Upper Case Character
[:blank:]	whitespace, tabs, etc.
[:graph:]	Printable and visible characters
[:punct:]	Punctuation
[:xdigit:]	Extended Digit
```

### Usage of .
. is used to match a character with anything
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
4555556
4555557
4555889
45559999
45558769
4555508997
455555098098879878
4555557657890-987657890876879
4555vdbjsnjsfdgdkjf
4555fdsjghsdflksjgr@$32
</pre>
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -oE &quot;4555.&quot; regex.txt 
<font color="#CC0000"><b>45555</b></font>
<font color="#CC0000"><b>45555</b></font>
<font color="#CC0000"><b>45558</b></font>
<font color="#CC0000"><b>45559</b></font>
<font color="#CC0000"><b>45558</b></font>
<font color="#CC0000"><b>45555</b></font>
<font color="#CC0000"><b>45555</b></font>
<font color="#CC0000"><b>45555</b></font>
<font color="#CC0000"><b>4555v</b></font>
<font color="#CC0000"><b>4555f</b></font>
</pre>

### Usage of ?
? Quantifier — Matches between zero and one times, as many times as possible, giving back as needed

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
341
34a
355
36asd
3adsdf
3@#!$
</pre><pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -oE &quot;34?&quot; regex.txt 
<font color="#CC0000"><b>34</b></font>
<font color="#CC0000"><b>34</b></font>
<font color="#CC0000"><b>3</b></font>
<font color="#CC0000"><b>3</b></font>
<font color="#CC0000"><b>3</b></font>
<font color="#CC0000"><b>3</b></font>
</pre>
in above ` grep -oE "34?" regex.txt ` it will try to match 4 with one or 0 occurrence 

### Usage of * 
* Quantifier — Matches between zero and unlimited times, as many times as possible, giving back as needed
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -oE &quot;34*&quot; regex.txt 
<font color="#CC0000"><b>3444444444444</b></font>
<font color="#CC0000"><b>344</b></font>
<font color="#CC0000"><b>3444</b></font>
<font color="#CC0000"><b>34</b></font>
<font color="#CC0000"><b>344</b></font>
<font color="#CC0000"><b>3444</b></font>
</pre>

### Usage of ^
^ use to match the beginning of a string
<pre><font color="#4E9A06"><b>yubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
apple
anaconda
icecream
matchbox
acer
acronym
aristocract
tom
jerry
kinley
bailley
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;^a&quot; regex.txt 
<font color="#CC0000"><b>a</b></font>pple
<font color="#CC0000"><b>a</b></font>naconda
<font color="#CC0000"><b>a</b></font>cer
<font color="#CC0000"><b>a</b></font>cronym
<font color="#CC0000"><b>a</b></font>ristocract
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ 
</pre>

### Use of $
$ use to match the end of a string
Let's fetch the words which ends wit t
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ cat regex.txt 
cat
dog
mat
mouse
dock
rat
bamboo
mango
hat
icecream
bat
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~/Desktop/shellScripts</b></font>$ grep -E &quot;t$&quot; regex.txt 
ca<font color="#CC0000"><b>t</b></font>
ma<font color="#CC0000"><b>t</b></font>
ra<font color="#CC0000"><b>t</b></font>
ha<font color="#CC0000"><b>t</b></font>
ba<font color="#CC0000"><b>t</b></font>
</pre>

