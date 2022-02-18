The goal of this lab is to be able to boot into single-user mode in Kali, and change the password of the root account. 

To accomplish this, I had to first boot into single user mode.

BOOTING INTO SINGLE USER MODE:
- turn on the kali system.
- Wait until you reach a menu that shows your boot options. There should be two options: "Kali GNU/Linux" and "Advanced options for Kali FNU/Linux".
- In order to reach the area where we can edit the commands that we boot with so we can boot in single user mode, hover over the first option that is "Kali GNU/Linux". Then, hit "e" on the keyboard. 
- In the window with the boot commands, find the line that says "ro quiet splash" towards the bottom of the window. We want to edit this to instead say "ro quiet splash single init=/bin/bash". Once you have changed to this, hit F10 on the keyboard or Ctrl+X. This will boot your system using the command we have just edited which will force single user mode. 
- Once you are in single user mode, which should bring you to a non-GUI shell.
![image](https://user-images.githubusercontent.com/43732437/154718086-7c499b79-b577-4b68-81cf-a8b6f63ff703.png)

- We then want to use the command "mount -rw -o remount /" to allow for changes such as changing the root password.

- then, change the root user's password like would normally be done, using "passwd".

- After changing the password, user "sync" and "umount /" to save the changes that have been made. 

Power cycle the system and root password is now changed. 
