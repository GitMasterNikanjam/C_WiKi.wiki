To configure network settings in Ubuntu via the command line, you can use the `netplan` utility. Here's how to set it up:

### 1. Locate the Netplan Configuration File
Netplan configuration files are located in `/etc/netplan/`. Typically, you'll find a YAML file there, such as `01-netcfg.yaml` or `50-cloud-init.yaml`. You can list the files using:

```bash
ls /etc/netplan/
```

### 2. Edit the Netplan Configuration File
Open the file with a text editor, for example:

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

### 3. Configure Static IP or DHCP

#### Example 1: Static IP Configuration

For a static IP configuration (e.g., on `enp4s0`), your file might look like:

```yaml
network:
  version: 2
  ethernets:
    enp4s0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
    enp5s0:
      dhcp4: yes
```

#### Example 2: DHCP Configuration

If you want to configure an interface to use DHCP (e.g., on `enp5s0`), the configuration would be:

```yaml
network:
  version: 2
  ethernets:
    enp5s0:
      dhcp4: yes
```

### 4. Apply the Configuration

After editing, apply the changes using:

```bash
sudo netplan apply
```

### 5. Verify the Configuration

You can check the status of your network interfaces with:

```bash
ip addr show
```

Or to test connectivity, try pinging an external site:

```bash
ping 8.8.8.8
```

By following these steps, you can easily configure your network interfaces to use either static IP addresses or DHCP on an Ubuntu system.  

---------------------------------

# Error: 
```cpp
sudo netplan apply

** (generate:1073): WARNING **: 11:42:32.597: gateway4 has been deprecated, use default routes instead.
See the 'Default routes' section of the documentation for more details.

** (process:1072): WARNING **: 11:42:33.099: gateway4 has been deprecated, use default routes instead.
See the 'Default routes' section of the documentation for more details.

** (process:1072): WARNING **: 11:42:33.541: gateway4 has been deprecated, use default routes instead.
See the 'Default routes' section of the documentation for more details.

** (process:1072): WARNING **: 11:42:33.542: gateway4 has been deprecated, use default routes instead.
See the 'Default routes' section of the documentation for more details.   
```  
The warnings you’re seeing indicate that the `gateway4` option is deprecated in Netplan and you should use the `routes` section instead to define default routes. Here’s how to modify your configuration to comply with the new approach:

### Example of Updated Static IP Configuration

Modify your Netplan configuration to use the `routes` section:

```yaml
network:
  version: 2
  ethernets:
    enp4s0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
    enp5s0:
      dhcp4: yes
```

### Explanation:
- **`routes`**: This replaces `gateway4`. You define a route with `to: default` to indicate that it's the default route, and `via` specifies the gateway IP address.

### Applying the Configuration
After making these changes, save the file and apply the configuration again:

```bash
sudo netplan apply
```

### Verifying the Configuration
Check the network settings to ensure they have been applied correctly:

```bash
ip route show
```

This should now reflect the updated routing configuration without the deprecation warnings.  

--------------

If only two of your Ethernet ports are showing up when you run `ifconfig`, there are a few possible reasons and steps to troubleshoot:

### 1. Check for Hardware Recognition
Ensure that the system recognizes all Ethernet ports. Run:

```bash
lspci | grep -i ethernet
```

This command lists all Ethernet controllers detected by the system. If you see all four ports listed here, they are recognized at the hardware level.

### 2. Check Network Interfaces
You can also check the network interfaces using:

```bash
ip link show
```

This will list all network interfaces, including any that might not be configured. Look for the interfaces named `enp4s0`, `enp5s0`, `enp6s0`, `enp7s0`, or similar.

### 3. Verify Driver Installation
If some ports are not showing, it could be a driver issue. Check the system logs for any messages related to network devices:

```bash
dmesg | grep -i ethernet
```

This will show any relevant logs that might indicate issues loading drivers for the Ethernet ports.

### 4. Check for Missing Configuration
If you see the ports listed but they aren't configured, ensure that your Netplan configuration includes all interfaces you want to set up. If not, you may need to edit the configuration file at `/etc/netplan/`.

### 5. Reboot
If you've recently installed drivers or made changes to the system, a reboot can sometimes resolve issues with device recognition.

### 6. Install Additional Drivers
If the Ethernet ports are not recognized at all (not listed in `lspci`), you may need to install additional drivers. Check the manufacturer's website for any necessary drivers.

### Example Commands Recap
Here's a recap of the commands you can use:

```bash
lspci | grep -i ethernet
ip link show
dmesg | grep -i ethernet
```

### Summary
By following these steps, you should be able to identify why only two of your Ethernet ports are showing up and take appropriate actions to resolve the issue. If you need further assistance, feel free to provide additional details on what you find!  

-----------------

if you configure your network settings using Netplan and apply those changes with `sudo netplan apply`, the configuration will persist across reboots. Netplan saves the settings in the configuration file (typically located in `/etc/netplan/`), and the system applies those settings during the boot process.

### Steps to Ensure Persistence:
1. **Configure the Network**: Make sure you've correctly set up your network interfaces in the Netplan configuration file (e.g., `01-netcfg.yaml`).

2. **Apply the Configuration**: After editing the file, use the command:
   ```bash
   sudo netplan apply
   ```
   This command applies the changes immediately.

3. **Reboot**: You can safely reboot your system using:
   ```bash
   sudo reboot
   ```
   
4. **Verify After Reboot**: Once the system has restarted, you can verify that the configurations are still in place by using:
   ```bash
   ip link show
   ```

If everything is set up correctly in your configuration file, the network interfaces should come up with the desired settings after a reboot. If you face any issues after rebooting, feel free to reach out for further assistance!   


