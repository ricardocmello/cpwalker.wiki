# A practical guide to the novel ROS-based CPWalker system

	Author: Ricardo Mello 
	Date: 25/03/2020
	Contact: · ricardo.mello@ieee.org 
		 · ricardocmello (Github)

over the last few months, I've been working on this computer developing applications and ROS packages to be used with the CPWalker and the SWalker. I'm currently trying to document everything and that's why I'm writing this. As I'll probably forget to write down something important, do not hesitate in contacting me if you have any doubts. I'll upload this to the Wiki without usernames/passwords in case the local file gets eventually lost. As this is a .md document, you may want to use a program that can display it, such as the Visual Studio (press `CTRL+K V`).

## Macbook
	Ubuntu 18.04
	·user: car
	·pwd: [REMOVED]
If you're not used to Ubuntu or Linux, there are [lots of great resources online](https://itsfoss.com/free-linux-training-courses/). You'll need to be familiarized with the terminal and to know how to use basic Linux commands, such as `cd`, `ls`, `ssh`, `ping`, `ifconfig`, and so on. Take your time and learn it, it will save you a lot of trouble.

## Raspberry Pi 4 (both):
	user: pi
	pwd: [REMOVED]
You will find backup images for both Pis in this computer's `~/CPWalker Docs/Backup RPi Images` directory. You'll also find instructions on how to backup and how to burn backup images into the SD cards.  

## ROS setup:
	ROS Melodic (all devices)
	Workspace (all devices): ~/catkin_ws

ROS is already installed and working in all of the devices.

## CPWalker ROS package:

### [Repository link](https://github.com/ricardocmello/cpwalker)

The repository is public, but you'll need permission to edit things. Do not hesitate in contacting me. Feel free to make your own fork. If you're not used to `git` or Github, check out https://try.github.io/

The code is quite documented and self contained, but you should [check out the Wiki before starting](https://github.com/ricardocmello/cpwalker/wiki).

On a side note, the [original repo](https://github.com/midasama3124/cpwalker) for the cpwalker is currently outdated.

## CPWalker compute hardware
We're using two RPis running ROS to control the robot. One of them is called PiMaster (the one which should be running the ROS master) while the other is the PiWorker. There's a network setup linking both so ROS can work properly ([check out the Wiki](https://github.com/ricardocmello/cpwalker/wiki/CPWalker-internal-network)). According to the Wiki, you have two ways to access those devices: by using your LAN or the robot's own WiFi hostpot.
	
	Hotspot:
		The hotspot will give you direct access to the PiWorker.
		Name: CPWalker ---- Pwd: [REMOVED]
		After connecting to the hotspot, you can access the PiWorker via 'ssh pi@192.168.4.1' and typing the password. Note that your computer will receive an IP on the range 192.168.4.X and that you won't lose Internet connection if (and that's a big if) the PiMaster has Internet connection via the lab's LAN. That takes us to the next point.
	
	Via LAN:
		The PiWorker is currently configured to access the lab's 'gNec' WiFi and thus will be given an IP 192.168.1.Y (note the diferent ranges: .4.X and .1.Y). As [documented in the Wiki](https://github.com/ricardocmello/cpwalker/wiki/CPWalker-internal-network), you should change the '/etc/wpa_supplicant/wpa_supplicant.conf' file to add other networks.
		You may have difficulty in finding out the IP given by the router. You can either download an app on your smartphone to scan the LAN and find the Pi, you can use your PC to find the Pi's IP (google 'find out IP raspberry headless'), or you can directly access the PiMaster via ssh from the PiWorker, what leads us to the next topic.

	Via the other device:
		Since you already have ssh access to one the the Pis, you can ssh into the other Pi using the local LAN established by the cable linking both devices. The IPs are static and set to be 172.16.30.2 and .3.

	In case nothing works, you can always plug a monitor and keyboard to fix things.

### Workflow suggestion:
	
There is a shortcut on the Desktop named `Terminator.sh`. If you double click it, it will open a preconfigured terminator window with several terminals in it already grouped to ease the work of ssh'ing into the Pis. If you're not familiar with terminator, I can't recommend it enough. Checkout the shortcuts, such as `ALT+G` and `ALT+O`, which will save you a lot of time. 

I've been developing code using the Visual Studio Code, which I find great, but this sort of things is always a matter of personal preferences. There is a directory `~/car/ROS_development`, in which I try to concentrate the in-development code, including the cpwalker package. That means you may not find the cpwalker package in this computer's ROS workspace. Keep in mind that, after coding, you can use the `rsync` command to update the package on both Pis. After testing the code (or making substantial changes), remember to push to Github. 

Remember, when on a terminal, `CTRL+r` is your friend. It will help you search for commands you've used in the past. The `TAB` completion feature is also your friend. Good luck with everything! 

