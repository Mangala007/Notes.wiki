
[Linux commands (1).pdf](https://github.com/user-attachments/files/22642468/Linux.commands.1.pdf)
[Commands_Linux.txt](https://github.com/user-attachments/files/22642477/Commands_Linux.txt)
[Devops.txt](https://github.com/user-attachments/files/22642478/Devops.txt)
[Docker.txt](https://github.com/user-attachments/files/22642479/Docker.txt)
[Git & Git Hub.txt](https://github.com/user-attachments/files/22642480/Git.Git.Hub.txt)
[Jenkins.txt](https://github.com/user-attachments/files/22642482/Jenkins.txt)
[Kubernetes.txt](https://github.com/user-attachments/files/22642483/Kubernetes.txt)
[Linux commands (1).pdf](https://github.com/user-attachments/files/22642485/Linux.commands.1.pdf)
[LINUX.txt](https://github.com/user-attachments/files/22642486/LINUX.txt)
[Linux_Commands_Complete_Guide.pdf](https://github.com/user-attachments/files/22642487/Linux_Commands_Complete_Guide.pdf)
Linux Architecture + Commands
1. Hardware Layer

Role: Physical components (CPU, RAM, Disk, Network)

Linux Commands to check hardware:

lscpu        # CPU info
free -h      # RAM info
df -h        # Disk usage
lsblk        # Block devices
lspci        # PCI devices
ifconfig / ip a   # Network info

2. Kernel Layer

Role: Core of Linux, manages CPU, memory, devices, processes

Linux Commands related to kernel:

uname -r       # Kernel version
uname -a       # Full system info
dmesg          # Kernel log messages
top / htop     # Monitor CPU & processes
ps aux         # List all running processes
free -h        # Check memory usage

3. Shell / Command Interpreter

Role: Interface between user & kernel, executes commands

Popular Shells: bash, zsh, sh

Commands to know shell info:

echo $SHELL    # Shows current shell
echo $PATH     # Shows command search paths
whoami         # Shows current user

4. System Libraries

Role: Pre-written code for apps to interact with kernel

Common Libraries & Commands:

ldd /bin/ls    # Shows linked libraries for a command
dpkg -L libc6  # List files of a library package (Ubuntu)

5. User Space / Applications

Role: Programs running on Linux

Common Applications & Commands:

vim / nano      # Text editors
firefox         # Browser
apache2ctl      # Apache server control
systemctl start nginx  # Start Nginx server
mysql -u root -p       # Access MySQL database

🔹 Linux Architecture Diagram with Commands
 --------------------------
|  User Applications       |  vim, nano, firefox, apache2ctl, mysql
 --------------------------
|  System Libraries        |  ldd, dpkg -L libc6
 --------------------------
|  Shell / CLI             |  echo $SHELL, whoami, echo $PATH
 --------------------------
|  Kernel                  |  uname -r, top, ps aux, free -h, dmesg
 --------------------------
|  Hardware                |  lscpu, free -h, df -h, lsblk, ifconfig/ip a
 --------------------------


✅ In Short:

Hardware → CPU, RAM, Disk, Network → check with lscpu, df -h

Kernel → core manager → check with uname, top, dmesg

Shell → interface → echo $SHELL, whoami

Libraries → helpers for apps → ldd /bin/ls

Applications → programs → vim, apache2ctl, mysql



<html>
<body>
<!--StartFragment--><h1 data-start="163" data-end="201"><strong data-start="165" data-end="201">1. Basic Commands (Beginners)</strong></h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Command | Purpose | Example
-- | -- | --
pwd | Show current directory | pwd → /home/mana
ls | List files/folders | ls -l
cd | Change directory | cd /var/log
mkdir | Create folder | mkdir test
rmdir | Remove empty folder | rmdir test
touch | Create empty file | touch file.txt
rm | Delete file/folder | rm file.txt, rm -r folder
cp | Copy file/folder | cp file.txt /tmp/
mv | Move/rename file | mv file.txt file2.txt
cat | View file content | cat file.txt
echo | Print text | echo "Hello"
whoami | Show current user | whoami → mana

</div></div>
<hr data-start="4706" data-end="4709">
<p data-start="4711" data-end="4726">✅ <strong data-start="4713" data-end="4726">In Short:</strong></p>
<ul data-start="4727" data-end="4962">
<li data-start="4727" data-end="4770">
<p data-start="4729" data-end="4770">Start with <strong data-start="4740" data-end="4768">basic navigation &amp; files</strong></p>
</li>
<li data-start="4771" data-end="4814">
<p data-start="4773" data-end="4814">Learn <strong data-start="4779" data-end="4812">users, permissions, processes</strong></p>
</li>
<li data-start="4815" data-end="4862">
<p data-start="4817" data-end="4862">Add <strong data-start="4821" data-end="4860">network, package, and disk commands</strong></p>
</li>
<li data-start="4863" data-end="4917">
<p data-start="4865" data-end="4917">Then <strong data-start="4870" data-end="4915">logs, advanced text processing, cron, SSH</strong></p>
</li>
<li data-start="4918" data-end="4962">
<p data-start="4920" data-end="4962">Finally <strong data-start="4928" data-end="4960">containers &amp; Docker commands</strong></p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>