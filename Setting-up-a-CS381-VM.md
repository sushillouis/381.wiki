This tutorial will cover the steps to set up our Ubuntu virtual machine inside Windows.

\* Note: if you are using the ECC computers they should be bootable into Debian which has the neccessary software to do these projects. 

Here is the [video tutorial](https://www.youtube.com/watch?v=jYDldC_RrVw) for these steps.  

[![supplementary video](https://img.youtube.com/vi/jYDldC_RrVw/maxresdefault.jpg)](https://www.youtube.com/watch?v=jYDldC_RrVw)

# Setting up the 381VM

## Required downloads
First download and install the following
* [VMware Virtual Machine Player](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html)
* [CS381-S22.ova](https://drive.google.com/file/d/1XHyrfeljajtZUoL1YKEndwMvzaL8pHEM/view?usp=sharing)

## Installing VMware
Choose next  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image.png?raw=true)  

Click the checkbox to accept the license terms, then hit next  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(1).png?raw=true)  

You can elect to use the keyboard driver, up to you, then hit next  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(2).png?raw=true)  

Uncheck the two options and hit next    
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(3).png?raw=true)    
Choose if you want to create start menu options and desktop icons and then hit next     
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(4).png?raw=true)  

Then hit install, the installer will take a minute or so to finish  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(5).png?raw=true)  

Now the installer is complete, hit finish  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(6).png?raw=true)  

The icon will look something like this, click on it to launch the program  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(7).png?raw=true)  

Then a license window will pop up, choose the first option  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(8).png?raw=true)  

Then on the next window hit finish  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(9).png?raw=true)  

## Importing the CS381.ova VM

On this window, hit Open a Virtual Machine  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(10).png?raw=true)  
Then look in the downloads folder or wherever your downloads go for the CS381VM.ova file and click open  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(11).png?raw=true)  
Then choose the name for the VM and the path for the storage file (Defaults are fine unless you want them somewhere else)  
Then click import  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(12).png?raw=true)  
This message will pop up and then click retry and it will import  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(13).png?raw=true)  
Wait until the import is complete  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(14).png?raw=true)  
Change the RAM and CPU allocations based on your computer's hardware by clicking on edit virtual machine settings  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(15).png?raw=true)  
You can change the settings you need here  
![img](https://github.com/sushillouis/381/blob/main/tutorials/vm/img/image(16).png?raw=true)  
Then launch the VM by clicking on the name of the VM  

Once it starts up, the credentials are below

* User: student
* Pass: student

# What's inside the VM?
- Ubuntu 2020 LTS
- Ogre 1.9.1
- Eclipse IDE Version 2021-12 (4.22.0)
- Eclipse C/C++ IDE CDT 10.4
- Kazam
- VLC