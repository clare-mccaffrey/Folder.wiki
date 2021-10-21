# System Utilities 

A **utility** is a type of system software that lets users do their own maintenance tasks to help manage the computer, its devices, and its programs. The things they allow you to do are usually managing files, searching for files, viewing images, uninstalling programs, cleaning up disks, defragmenting disks, backing up files and disks, setting up screen savers, securing a computer from unauthorized access, protecting against viruses, removing spyware and adware, filtering Internet content, compressing files, playing media files, burning optical discs, and keeping your computer personal to you and your preferences. 

One type of utility is a **file manager** which displays your files and helps you organize them. You can copy, rename, move, sort, and create shortcuts for files in the file manager. You can also create folders to help sort them. Operating systems usually come with a default file manager.

A **search utility** is a program that helps you locate files on your computer based on your search term which can be anything that has to do with the file, whether it’s a file name, the date it was created, or even just the size of the file. 
An **image viewer** is a utility that lets people look at, copy, and print content from a graphics file. It also allows you to see a photo without having to open it in something like paint. 

**Disk cleanup** utilities search for and remove unneeded files. 

**Uninstallers** remove programs and everything associated with them from the hard disk along with their entries in the files system. 

**Disk defragmenters** are utilities that see how files are laid out and see the unused space so that the OS can access data faster. They attempt to make the data as contiguous as possible. 

**Back up** and **restore** utilities are to copy, or back up, selected files or an entire hard disk to another storage system so that if your current storage system fails your data won’t be lost. The system receiving the copies of your files tends to require less space than your current storage system since it compresses the files before storing them. But this means in order to access those files you will need to revert them back to their original state. 

**Screensavers** are utilities that just allow you to display a moving image or blank screen if no keyboard or mouse activity occurs. They also typically require a password now in order to access the computer behind the screen saver, making them good for security. 

A **personal firewall** is a utility that detects and protects a personal computer from 
Intrusions by monitoring all transmissions to and from a computer.

**Antivirus Programs** protect a computer from virus attacks as well as identify and remove any computer viruses found in memory, on storage media, or on incoming files. These viruses are usually in the form of worms and Trojan horses.

A **file compression** utility shrinks the size of a file so it requires less space to store. In order to access a compressed file (aka zipped file) you need to uncompress/unzip it, and you will get its original form. 

A **media player** is a utility that allows you to view images and animation, listen to 
audio, and watch video files. They can also organize and even change the file format of media files. 

### Microsoft Management Console

Microsoft management consoles hold tools that maintain the computer, called snap-ins. It allows the user to manage shared folders and drives. They can also look at start/stop services, performance logs, and system alerts. They can also troubleshoot any of these things. 
A certain snap-in called **Component services** allows you to view, configure, and administer the Component Object Model (COM) components, COM+ applications, and Distribution Transaction Coordinator (DTC). **COM apps** are a group of components that exist inside of one application that are designed to work together. They can be used to track services and assess performance measures. 
The **Computer Management Console** is extremely important. There are 3 major categories for the tools inside of the management consoles, system tools, storage, and services and applications. 

### Managing Services and Applications

Common options inside of the management and applications section include telephony, WMI control, services, and indexing service. There is also just a general and frequently used option called services. 
A **service** is an application that can be started using this window or configured so that it starts when the computer turns on. When you select the services option you get shown a list of services the computer offers. You use this to navigate to where you can start, stop, pause, resume, disable, and enable services on either your local computer or a remote computer. You cannot change anything about services unless you are under administrative control of the computer. If a service **fails** then you can use the recovery tab to see what happened. After one failure a print service restarts, the second time the print server can be restarted manually, and if there is a third failure  a file that pages a technician can be executed.

### Overview of the Windows Boot Process

Windows can be booted using many different methods. Some methods may require additional BIOS/UEFI configuration.
The **system volume** is the active drive partition that contains the files needed to load the OS. 
The **boot volume** is the partition or logical drive where the OS’s files are located. These two things can be located on the same partition but not always. 

**System files/ startup files** are the specific files that allow a computer to boot up. 

If you install Windows onto a drive letter (which refers to a  partition or logical drive) other than the active partition (usually c), the startup files can be on two different drive letters. Microsoft uses the %systemroot% to represent the **boot partition**, which contains the majority of the Windows files. %systemdrive% represents the root directory.

### Advanced Boot Options/Startup Settings Menu

The **Windows Advanced Boot Options menu** gives you tools to help troubleshoot booting problems like the last known good configuration, safe mode, Windows recovery environment, and startup repair if Windows doesn’t boot up properly.
*Safe mode** can be used when the computer stalls, slows down, or does not work correctly, or problems are caused by improper video, intermittent errors, or new hardware/software installation. It starts Windows with as few device drivers and services as possible, so software that automatically loads during bootup will be disabled. 

### System Configuration Utility

The **system configuration utility** is used to troubleshoot Windows startup problems by disabling startup programs and services one at a time or several at once in order to see which is the problem. Only an admin can run this msconfig command. 

**Normal startup** is the default option, and all device drivers and services load normally when this button is selected.

**Diagnostic startup** is when you want to create a clean environment for troubleshooting, so the system boots to Safe Mode and only the most basic device drivers and services are active.

**Selective startup** is the most common troubleshooting tab in general, you can pick which startup options load in order to isolate them and figure out which is the issue. 

The **boot tab** enables you to control and modify the Windows boot environment. It allows you to select the default operating system and the time it’s granted to wait for the default OS to load if there is no other OS chosen from the boot menu when multiple OSs are needed. In the advanced options of the boot tab you can define the number of processors and maximum memory used to boot the system. 

The **tools** tab allows launching such options as Task Manager, Performance Monitor, and Internet Options, all things that might need to be changed as a result of a startup issue. 
### Task Manager 

**Task manager** is a utility that displays applications currently loaded into memory, processes that are currently running, processor usage, and memory details. It’s used to stop programs that have quit responding and to get a good visual understanding of how the system is performing and what is using more memory. 
