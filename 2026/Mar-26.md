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

***

### which
This command searches for any executable files.

### ```-a``` or ```-all```
This command is useful for ```which``` to show all the executable files with the following name. [```which``` only shows the first result].

### --skip-alias
This is to skip aliases of the file you are searching.

### type
This is to know that what the following word is known as. Like if we alias something as a word and write that word after ```type```, it will show that the word is aliased.

### whereis
This command shows the binary, source file and man (_aka mannual_) pages for the following command.

### -w
This is to say that wait or follow that won't close this operation like we used in `dmesg -w`.

### ctrl t + ctrl z in nano
If your run this in `nano`, the nano will run in background and return you to terminal

---

### chmod
This command is to edit the file or directory permission. This command follows a three digit number afterwards like `chmod 700 something.js`.
- The digits are the sum of permissions:
  * Read: for just viewing permission the value is 4
  * Write: for editing the value is 2
  * Execute: to execute the file the value is 1
+ The digits's positions refer to that the permission is for:
   + First digit: it is for the owner
   + Second digit: it is for groups
   + Third digit: it is for other users

So basically the `700` of the example refers that the owner can read, write and execute (4+2+1=7). But no group (0+0+0) or user other than the file or dir owner (0+0+0) can do anything.

### pgrep
This is to know any running process or app's PID (*aka Process ID*). `pgrep` name came from combining two commands `ps` & `grep`.

---

### ps
This stands for *proceess status*. It shows some statuses as follow:
  - R: running or currently runnable
  - S: sleeping- idle
  - D: uninterruptible sleep- waiting for I/O and can't be interrupted by a signal
  - Z: terminated, but the parent process is still holding onto it
  - T: stopped

---

### df
This is basically *Disk Free*. And we run it as `df -h` where `-h` makes the numbers *Human-readable*.

### du
This is for *Disk Usage*. And don't run it without `-s`.

### -sh
This is the combination of `-s` & `-h`. `-s` is to make *summary* and `-h` is to make the numbers *Human-readable*.

### `.` & `*`
`.` is to indicate the current folder. `*` is to indicate all the items.


- ### We use `du -sh *` for showing all of the folder's disk usage. And `du -sh .` shows us the total size of the current disk.

---

### mkdir
This command is to create a *directory* or folder. Obviously you need to name it. [Maybe this command also runs in *windows*].

### touch
This is to create a file.

### code
This is to open the asked file in *Visual Studio Code*. If you write `code .`, it will open the current directory in VS code.

### rm
This command is for deleting and refers to *remove*.
