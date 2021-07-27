# Linux Cheat sheet

## list open ports
`ss -lntu`

## verify download
`echo "add4614b6fe3bb8e7dddcaab0ea97c476fbd4ffe288f2a4912cb06f1a47dcfa0 *ubuntu-18.04.3-desktop-amd64.iso" | shasum -a 256 --check`

# Directory navigation

`pwd` 
Get the full path of the current working directory.  
`cd -` 
Navigate to the last directory you were working in.  
`cd ~` or just cd 
Navigate to the current user's home directory.  
`cd ..` 
Go to the parent directory of current directory (mind the space between cd and ..)  

# Listing files inside a directory
`ls -l` List the files and directories in the current directory in long (table) format (It is recommended to
use -l with ls for better readability).  
`ls -ld dir-name` List information about the directory dir-name instead of its contents.  
`ls -a` List all the files including the hidden ones (File names starting with a . are hidden files in Linux).  
`ls -F` Appends a symbol at the end of a file name to indicate its type (* means executable, / means
directory, @ means symbolic link, = means socket, | means named pipe, > means door).  
`ls -lt` List the files sorted by last modified time with most recently modified files showing at the top
(remember -l option provides the long format which has better readability).  
`ls -lh` List the file sizes in human readable format.  
`ls -lR` Shows all subdirectories recursively.  
`tree` Will generate a tree representation of the file system starting from the current directory.  

# File/directory create, copy and remove

`cp -p source destination` Will copy the file from source to destination. -p stands for preservation. It preserves the original attributes of file while copying like file owner, timestamp, group, permissions etc.  
`cp -R source_dir destination_dir` Will copy source directory to specified destination recursively.  
`mv file1 file2` In Linux there is no rename command as such. Hence mv moves/renames the file1 to file2.  
`rm -i filename` Asks you before every file removal for confirmation. IF YOU ARE A NEW USER TO LINUX COMMAND LINE, YOU SHOULD ALWAYS USE `rm -i`. You can specify multiple files.  
`rm -R dir-name` Will remove the directory dir-name recursively.  
`rm -rf dir-name` Will remove the directory dir recursively, ignoring non-existent files and will never prompt for anything. BE CAREFUL USING THIS COMMAND! You can specify multiple directories.  
`rmdir dir-name` Will remove the directory dir-name, if it's empty. This command can only remove empty directories.
`mkdir dir-name` Create a directory dir-name.  
`mkdir -p dir-name/dir-name` Create a directory hierarchy. Create parent directories as needed, if they don't
exist. You can specify multiple directories.   
`touch filename` Create a file filename, if it doesn't exist, otherwise change the timestamp of the file to current time.  

# File/directory permissions and groups
`chmod <specification> filename` Change the file permissions. Specifications = u user, g group, o other, + add
permission, - remove, r read, w write,x execute.  
`chmod -R <specification> dirname`
Change the permissions of a directory recursively. To change permission of
a directory and everything within that directory, use this command.  
`chmod go=+r myfile` Add read permission for the owner and the group.  
`chmod a +rwx myfile` Allow all users to read, write or execute myfile.  
`chmod go -r myfile` Remove read permission from the group and others.  
`chown owner1 filename` Change ownership of a file to user owner1.  
`chgrp grp_owner filename` Change primary group ownership of file filename to group grp_owner.  
`chgrp -R grp_owner dir-name`
Change primary group ownership of directory dir-name to group grp_owner
recursively. To change group ownership of a directory and everything within
that directory, use this command.  

# Permissions in detail

## chmod
chmod permissions file
chmod permission1_permission2_permission3 file

## permission
Owner
Group
World 

4 – read (r)
2 – write (w)
1 – execute (x) 

## example
COMMAND : OWNER : GROUP : WORLD : PATH

chmod read & write read read FileName
chmod 6 4 4 myDoc.txt 

chmod 400 mydoc.txt – read by owner
chmod 040 mydoc.txt – read by group
chmod 004 mydoc.txt – read by anybody (other)
chmod 200 mydoc.txt – write by owner
chmod 020 mydoc.txt – write by group
chmod 002 mydoc.txt – write by anybody
chmod 100 mydoc.txt – execute by owner
chmod 010 mydoc.txt – execute by group
chmod 001 mydoc.txt – execute by anybody 

## list
[root@demo]$ ls -l 
-rw-r--r-- 1 gcawood iqnection 382 Dec 19 6:49 myDoc.txt

## octal combos
7 = 4+2+1 (read/write/execute)
6 = 4+2 (read/write)
5 = 4+1 (read/execute)
4 = 4 (read)
3 = 2+1 (write/execute)
2 = 2 (write)
1 = 1 (execute)

## examples
chmod 666 mydoc.txt – read/write by anybody! (the devil loves this one!)
chmod 755 mydoc.txt – rwx for owner, rx for group and rx for the world
chmod 777 mydoc.txt – read, write, execute for all! (may not be the best plan in the world...) 


# Using `tar`
First we'll start with 'tar'. This program assembles various files into one package, commonly called a "tarball". Let's say you have some files - notes that you've taken during this course.

You have:

Code:

notes_1.txt
notes_2.txt
notes_3.txt
notes_4.txt
notes_5.txt

and you've placed them in a directory called /linux_course. You want to back them up and keep them on a floppy, let's say. You would type the following command to package them in a tarball.

Code:

tar -cvf linux_notes.tar notes*.txt

First, you have tar, the name of the program. Then you have the options, c (--create) v (--verbose-show what files they are) (f--file -make a file - should always be the last option) Then you have the name of the file you want to create ( linux_notes.tar) and the files you want to backup (notes*.txt).

This presupposes that you may have other files in the directory that you don't want to include. If you want to include ALL files in a directory, just substitute notes*.txt for *.*.

If you've got good data storage capabilities (Jaz or Zip drives, a CD writer or a tape backup drive), you might want to back up whole directories along with their corresponding subdirectories. Then you would enter in the directory, let's say /home/bob/ and issue the command:

Code:

tar -cvf bob_backup.tar *

With one asterisk, you will include directories and files without extensions (my_file as opposed to my_file.txt). Be prepared to get a fairly voluminous tarball.

This is the first step in the backup process. Now let's look at the second step; the compression of these files.

Using 'gzip'

As we mentioned, 'tar' just assembles the files together into only one file. There is no reduction in the size of these files (the tarball might even be bigger!) Now we would have to do one more thing in order to reduce this file into a more manageable size: use 'gzip'.

gzip is the preferred compression tool for Linux. To reduce the size of your tar file, you would issue the following command:

Code:

gzip your_tar_file.tar

and the tar file would be compressed. You can also compress a regular file using the same command, but gzip is used primarily with tarballs.

The result would be a file like this: your_tar_file.tar.gz

The two file extensions show us that the file is a tarball and it is compressed with the 'gzip' format. You can now proceed to store this as you see fit.

Putting it all together

tar

tar has an option built into it to use 'gzip' to zip the file at the same time you make the tarball. If you add z to the options, and change the name of the file to create to a .gz extension, you have the whole shebang in one step. Our previous example would be modified to this:

Code:

tar -czvf bob_backup.tar.gz *

Remember f should always be the last option.

UnTar

Using 'tar' and 'gzip' sort of supposes that you're going to want to "untar" and "unzip" these files at one point or another.

The easiest way for doing this is to use 'tar' for the whole process. You would locate the zipped tarball in question and then ask yourself a question:

Did I make any changes to the files inside the tarball after I made it? If you did, then you've got an old tarball. If you untarred it in the same directory, you'd overwrite the existing ones. If you would like a copy of the old file, untar it in a different directory. If you don't want the old files, then you should make a new tarball. It's pretty standard backup practice.

When you've decided what you want to do, to proceed with the "untarring" issue this command:

Code:

tar -zxvpf my_tar_file.tar.gz

I've used my preferred options. I'll explain them:

-z - unzip the file first
-x - extract the files from the tarball
-v - \&quot;verbose\&quot; (i.e tar tells you what files it's extracting)
-p - preserves dates, permissions of the original files
-f - use the file in question (if you don't specify this, tar just sort of sits around doing nothing)

The files are extracted and your original tarball is preserved (my_tar_file.tar.gz).

You can also untar the file and then use gzip separately. Just leave the z option out of the previous example and type:

Code:

gzip -d my_tar_file.tar.gz

or
Code:

gunzip my_tar_file.tar.gz

(gunzip runs gzip -d "automagically"!)

These commands are good if you've just zipped a regular file (not a tarball).

Other compression tools

zip

Most Linux distributions come with other tools to compress files. One of these is zip, famous in the MS-DOS/Windows world. If you're planning on compressing files to give to someone who (still) uses the Windows operating system, this might be your best bet. You can also use unzip if someone gives you a file compressed with 'zip'. Consult the man file ( man zip) for specific instructions on using this tool.

bzip2

There is also another tool that is rapidly gaining acceptance in the Linux world: bzip2. As a matter of fact, the Linux kernel source package, usually comes "bzipped". When you compile a kernel (create a custom kernel for yourself from source) there is an option to create a bzipped kernel. This is supposed to become the official way of doing it in the near future, so it may be a good idea to get to know 'bzip2'

For all practical purposes you would use this tool in the same way as you would 'gzip'. The compression factor is supposed to be a little better. There are some differences in options for more advanced users. Consult man bzip2for more information.
