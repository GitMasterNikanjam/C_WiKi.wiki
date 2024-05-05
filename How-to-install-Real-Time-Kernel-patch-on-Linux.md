Install Ubuntu on Real hardware.   
Download a kernel from this link:  
https://mirrors.edge.kernel.org/pub/linux/kernel/     
Download a patch for real time from link:    
https://wiki.linuxfoundation.org/realtime/start

create a directory in home dir with

```bash
mkdir ~/kernel
```
and switch into it with
```bash
cd ~/kernel
```
We can go with a browser to https://mirrors.edge.kernel.org/pub/linux/kernel and see if the version is there. You can download it from the site and move it manually from /Downloads to the /kernel folder, or download it using wget by right clicking the link using “copy link location”. Example:   
```bash
wget https://mirrors.edge.kernel.org/pub/linux/kernel/v5.x/linux-x.x.x.tar.gz
```   
unpack it with
```bash
tar -xzf linux-5.4.78.tar.gz
```
download rt_preempt patch matching the Kernel version we just downloaded over at http://cdn.kernel.org/pub/linux/kernel/projects/rt   
```bash
wget http://cdn.kernel.org/pub/linux/kernel/projects/rt/5.4/older/patch-5.4.78-rt44.patch.gz
```
unpack it with     

```bash
gunzip patch-x.x.x-rtxx.patch.gz
```
Then switch into the linux directory with
```bash
cd linux-x.x.x/
```
and patch the kernel with the realtime patch
```bash
patch -p1 < ../patch-x.x.x-rtx.patch
```
We simply want to use the config of our Ubuntu installation, so we get the Ubuntu config with

```bash
cp /boot/config-x.x.x-x-generic .config
```
Open Software & Updates. in the Ubuntu Software menu tick the ‘Source code’ box

We need some tools to build kernel, install them with
```bash
sudo apt-get build-dep linux
sudo apt-get install libncurses-dev flex bison openssl libssl-dev dkms libelf-dev libudev-dev libpci-dev libiberty-dev autoconf fakeroot
sudo apt install build-essential git libssl-dev libelf-dev
```
To enable all Ubuntu configurations, we simply use

```bash
yes '' | make oldconfig
```
Then we need to enable rt_preempt in the kernel. We call

```bash
make menuconfig
```
and set the following

```bash
# Enable CONFIG_PREEMPT_RT
 -> General Setup
  -> Preemption Model (Fully Preemptible Kernel (Real-Time))
   (X) Fully Preemptible Kernel (Real-Time)

# Enable CONFIG_HIGH_RES_TIMERS
 -> General setup
  -> Timers subsystem
   [*] High Resolution Timer Support

# Enable CONFIG_NO_HZ_FULL
 -> General setup
  -> Timers subsystem
   -> Timer tick handling (Full dynticks system (tickless))
    (X) Full dynticks system (tickless)

# Set CONFIG_HZ_1000 (note: this is no longer in the General Setup menu, go back twice)
 -> Processor type and features
  -> Timer frequency (1000 HZ)
   (X) 1000 HZ

# Set CPU_FREQ_DEFAULT_GOV_PERFORMANCE [=y]
 ->  Power management and ACPI options
  -> CPU Frequency scaling
   -> CPU Frequency scaling (CPU_FREQ [=y])
    -> Default CPUFreq governor (<choice> [=y])
     (X) performance
```
Save and exit menuconfig. Now we’re going to build the kernel which will take quite some time. (10-30min on a modern cpu)
```bash
make -j `nproc` deb-pkg
```
After the build is finished check the debian packages

```bash
ls ../*deb
../linux-headers-5.4.78-rt41_5.4.78-rt44-1_amd64.deb  ../linux-image-5.4.78-rt44-dbg_5.4.78-rt44-1_amd64.deb
../linux-image-5.4.78-rt41_5.4.78-rt44-1_amd64.deb    ../linux-libc-dev_5.4.78-rt44-1_amd64.deb
```
Then we install all kernel debian packages

```bash
sudo dpkg -i ../*.deb
```
Now the real time kernel should be installed. Reboot the system and check the new kernel version

```bash
sudo reboot
uname -a
Linux ros2host 5.4.78-rt44 #1 SMP PREEMPT_RT Fri Nov 6 10:37:59 CET 2020 x86_64 xx
```
# [Error in compiling/installing RealTime Kernel on Ubuntu](https://askubuntu.com/questions/1327749/error-in-compiling-installing-realtime-kernel-on-ubuntu-20-04-2-lts)
If you see this error:  
```bash
make[2]: *** [debian/rules:6: build] Errore 2
dpkg-buildpackage: Errore: debian/rules build subprocess returned exit status 2
make[1]: *** [scripts/Makefile.package:77: deb-pkg] Errore 2
make: *** [Makefile:1464: deb-pkg] Errore 2
```
You can change your config file .config

CONFIG_SYSTEM_TRUSTED_KEYS="debian/canonical-certs.pem"   

to   

CONFIG_SYSTEM_TRUSTED_KEYS=""   