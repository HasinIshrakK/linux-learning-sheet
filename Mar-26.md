# Commands & Explanations

### nano
This is for a small text editor within the terminal

### ~/.bashrc
This file runs whenever you open terminal

### alias
You can add your aliases in ~/.bashrc or you can say shortcut versions of long codes like ```alias update="sudo apt update"```. Whenever you run ```update``` in terminal it will run ```sudo apt update```.

### source
If you edited using ```nano ~/.bashrc```, then after exiting you will need to run ```source ~/.bashrc``` to apply the changes

### /etc
This is the directory which contains most of the things in linux

### cat
This stands for 'concatenate'. It shows the contents of a file

### /etc/hosts
If you write ```cat /etc/hosts```, it will show you your ip addresses.

### ip addr
This is to check your ip addresses. ```enp1s0``` stands for Ethernet|Port1|Slot0, ```wlp2s0``` is for Wireless.

### journalctl -f
This is to check your logs. It shows even if you open a tab, insert USB, turn on wifi and most of the things.

### top
This is to see status of CPU, ram etc. ```load average``` shows the thread usage of last 5 mins, 10 mins and 15 mins.

### htop
This isn't default. You may need to install it. It shows mostly the same as ```top```, but with colors. And the 0,1,2,3 etc. actually stands for the threads of your processor.

### dmesg -w
```sudo dmesg -w``` works more likely ```journalctl -f```. ```dmesg``` stands for Diagnostic messages and mainly messages from drivers.
