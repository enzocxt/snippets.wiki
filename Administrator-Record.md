## Create User
```
tao@r2d2:~$ sudo useradd venv
[sudo] password for tao: 
tao@r2d2:~$ sudo passwd venv
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
# Set home directory for it and add groups:
tao@r2d2:~$ sudo usermod -d /home/envs -g users venv
```