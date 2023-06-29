Welcome to the linuxb wiki!

Linux FileSystem

The root (/) of the filesystem is at the top of the tree, and the following
are the most important subdirectories to know:
/root The home directory of the all-powerful root user
/etc Generally contains the Linux configuration files—files that control when and how programs start up
/home The user’s home directory
/mnt Where other filesystems are attached or mounted to the
filesystem
/media Where CDs and USB devices are usually attached or mounted
to the filesystem
/bin Where application binaries (the equivalent of executables in
Microsoft Windows or applications in macOS) reside
/lib Where you’ll find libraries (shared programs that are similar to
Windows DLLs)


Basic Commands
1. pwd 
2. cd
3. ls -l
4. --help
5. man
6. Finding binaries (whereis , which)
7. Finding Files >find / -type f -name apache2w
8. ps (process running on the system)
9. ps | grep python

Modifying files and directories
1. touch/ vim/ nano
2. cat
3. mkdir
4. cd 
5. renaming (mv oldfile newfile)
6. rm (delete)
7. rmdir
8. rm -r folder1

Viewing files
1. cat
2. head / tail
3. nl  (numbering the lines)
4. sed 
5. replacing file content (sed s/mysql/MySQL/g /etc/snort/snort.conf > snort2.conf)
6. more / less (less is more)

Networking Basics
1. ifconfig
2. Change network address (ifconfig eth0 192.168.181.115)
3. ifconfig eth0 192.168.181.115 netmask 255.255.0.0 broadcast 192.168.1.255
4. examining DNS (dig)
5.  /etc/hosts

Add / search software
1. apt-cache search keyword
2. apt-get install cuda (package of your choice)
3. apt-get remove
4. apt-get purge cuda
5. apt update
6. apt-get upgrade
7. find source file for updates /etc/apt/sources.list


Controlling File and Directory Permissions 
rwx
1. chown (change ownership)
2. chgrp (change group)
3. ls -l 

Representations of Permissions
Binary Octal rwx
000 0 ---
001 1 --x
010 2 -w011 3 -wx
100 4 r--
101 5 r-x
110 6 rw111 7 rwx

UGO method 
chmod u-w hashcat.hcstat
 4. unmask permission  umask 

Process id
1. ps 
2. ps aux
3. top 
4. nice -n -10 /bin/slowprocess
5. renice 19 6996
6. kill -9 6996
7 >at 7:20am
at >/root/myscanningscript

Managing user environment variables
1. env (view all environment variables)
2. set |more (see all variables)
3. set | grep HISTSIZE
4. >echo $HISTSIZE> ~/valueofHISTSIZE.txt ,set> ~/valueofALLon01012019.txt, export HISTSIZE
5. exec env TMOUT=3600 bash