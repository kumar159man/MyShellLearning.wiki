# Basics of awk command
Let's learn basics of awk command
# Using awk command
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -l
total 48
drwxr-xr-x 5 myubuntu myubuntu  4096 Jul  1 20:47 <font color="#3465A4"><b>Desktop</b></font>
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 <font color="#3465A4"><b>Documents</b></font>
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 <font color="#3465A4"><b>Downloads</b></font>
-rw-rw-r-- 1 myubuntu myubuntu 13857 Jun 26 11:28 get-docker.sh
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 <font color="#3465A4"><b>Music</b></font>
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 <font color="#3465A4"><b>Pictures</b></font>
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 <font color="#3465A4"><b>Public</b></font>
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 <font color="#3465A4"><b>Templates</b></font>
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 <font color="#3465A4"><b>Videos</b></font>
</pre>
Let's get the file\directory name using awk
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -l | awk &apos;{print $9}&apos;

Desktop
Documents
Downloads
get-docker.sh
Music
Pictures
Public
Templates
Videos
</pre>

$9 is the field where the file/directory name

### Field Records and Default delimiter of awk
In awk rows are reffered as records
### How to get number of records
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -l | awk &apos;{print NR&apos;}
1
2
3
4
5
6
7
8
9
10
</pre>

### How to get number of fields
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -l | awk &apos;{print NF&apos;}
2
9
9
9
9
9
9
9
9
9
</pre>

By default awk takes space as a delimiter

### Printing all the records with record number and field number
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -l | awk &apos;{print NR $0 NF}&apos;
1total 482
2drwxr-xr-x 5 myubuntu myubuntu  4096 Jul  1 20:47 Desktop9
3drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Documents9
4drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Downloads9
5-rw-rw-r-- 1 myubuntu myubuntu 13857 Jun 26 11:28 get-docker.sh9
6drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Music9
7drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Pictures9
8drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Public9
9drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Templates9
10drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Videos9
</pre>

### Printing multiple fields
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -l | awk &apos;{print $1,$4}&apos;
total 
drwxr-xr-x myubuntu
drwxr-xr-x myubuntu
drwxr-xr-x myubuntu
-rw-rw-r-- myubuntu
drwxr-xr-x myubuntu
drwxr-xr-x myubuntu
drwxr-xr-x myubuntu
drwxr-xr-x myubuntu
drwxr-xr-x myubuntu
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ 
</pre>

### Printing field of a specific row
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -l | awk &apos;NR==2 {print $1,$9}&apos;
drwxr-xr-x Desktop
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ </pre>


### Ignore first line in ls -l
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -l | awk &apos;NR&gt;1 {print $0}&apos;
drwxr-xr-x 5 myubuntu myubuntu  4096 Jul  1 20:47 Desktop
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Documents
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Downloads
-rw-rw-r-- 1 myubuntu myubuntu 13857 Jun 26 11:28 get-docker.sh
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Music
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Pictures
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Public
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Templates
drwxr-xr-x 2 myubuntu myubuntu  4096 Jun 26 11:07 Videos
</pre>
