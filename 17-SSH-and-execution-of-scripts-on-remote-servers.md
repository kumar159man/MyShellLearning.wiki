# SSH
### SSH
The SSH (secured shell) protocol uses encryption to secure the connection between a client and a server. All user authentication, commands, output, and file transfers are encrypted to protect against attacks in the network.
![](https://github.com/kumar159man/MyShellLearning/blob/master/ssh.PNG)

Through ssh we can connect the remote server through password and password less connection
### ssh through password
While using ssh there is one pre-requisite sshd should be running on the server. For establishing ssh connection with password we need to un-comment  argument **PasswordAuthentication yes** and comment **PasswordAuthentication no** in /etc/ssh/sshd_config file
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ssh myubuntu@18.217.208.222
myubuntu@18.217.208.222&apos;s password: 
Last login: Thu Jul 30 03:58:25 2020 from 49.207.56.4

       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-2/
21 package(s) needed for security, out of 42 available
Run &quot;sudo yum update&quot; to apply all updates.
[myubuntu@ip-172-31-34-155 ~]$ whoami
myubuntu
</pre>

**NOTE:** The user should be available on the remote server

### ssh through passwordless entry
In order to have a passwordless entry keys should be exchanged between local and remote server
* Generating a key on local
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/myubuntu/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/myubuntu/.ssh/id_rsa
Your public key has been saved in /home/myubuntu/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:gNuSjInih0SnEJKLweq0jpo7TTsa3QhITM3bfgO++KQ myubuntu@myubuntu-VirtualBox
The key&apos;s randomart image is:
+---[RSA 3072]----+
|+oo              |
|*o o .           |
|+* .+ .          |
|Ooo= * .         |
|Bo+ B o S        |
|+=oo + o         |
|+=ooo.o .        |
|o+=.o.           |
|*+ E..           |
+----[SHA256]-----+
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ </pre>
* Location of the key generated
.ssh folder will be created on home folder of the user
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ls -a /home/myubuntu/.ssh/
<font color="#3465A4"><b>.</b></font>  <font color="#3465A4"><b>..</b></font>  id_rsa  id_rsa.pub  known_hosts
<font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ </pre>

id_rsa.pub is the public key which needs to be copied to the remote server

* Copy keys to remote
<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ssh-copy-id myubuntu@18.217.208.222
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
myubuntu@18.217.208.222&apos;s password: 

Number of key(s) added: 1

Now try logging into the machine, with:   &quot;ssh &apos;myubuntu@18.217.208.222&apos;&quot;
and check to make sure that only the key(s) you wanted were added.
</pre>

* Login to remote without a prompt for password

<pre><font color="#4E9A06"><b>myubuntu@myubuntu-VirtualBox</b></font>:<font color="#3465A4"><b>~</b></font>$ ssh myubuntu@18.217.208.222
Last login: Thu Jul 30 03:59:25 2020 from 49.207.56.4

       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-2/
21 package(s) needed for security, out of 42 available
Run &quot;sudo yum update&quot; to apply all updates.
[myubuntu@ip-172-31-34-155 ~]$ </pre>



