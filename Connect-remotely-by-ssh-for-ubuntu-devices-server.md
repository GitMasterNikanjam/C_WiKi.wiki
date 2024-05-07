To use SSH to connect from a Windows PC to a Ubuntu PC, you can follow these steps:   

1- Install an SSH client on Windows: There are several SSH clients available for Windows, such as PuTTY, MobaXterm, or Windows Subsystem for Linux (WSL) if you prefer a more integrated approach.    
2- Install SSH server on Ubuntu: If the SSH server is not already installed on the Ubuntu PC, you can install it by running the following command in the terminal:   
```bash
sudo apt-get install openssh-server
```
3- Find the IP address of the Ubuntu PC: You'll need to know the IP address of the Ubuntu PC to connect to it. You can find this by running ifconfig or ip addr show in the terminal on the Ubuntu PC.    
4- Connect from Windows to Ubuntu using SSH client: Open your SSH client on Windows and enter the IP address of the Ubuntu PC. If you're using PuTTY, for example, enter the IP address in the "Host Name" field, leave the port as 22 (default for SSH), and click "Open". If it's your first time connecting, you may be prompted to accept the SSH key of the Ubuntu PC.    
5- Enter credentials: Once connected, you'll be prompted to enter your username and password for the Ubuntu PC.   
6- Explore and use Ubuntu from Windows: Once authenticated, you'll have command-line access to the Ubuntu PC from your Windows machine. You can execute commands, transfer files using SCP, or perform any other tasks you need.    
Remember to keep your SSH connections secure by using strong passwords or, ideally, SSH keys for authentication. Also, be cautious about opening SSH ports on your firewall and only allow connections from trusted IP addresses if possible.