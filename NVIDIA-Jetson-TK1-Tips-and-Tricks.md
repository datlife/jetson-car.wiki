## Install necessary packages:

```shell
# `These repositories should already be in place, but check to make sure`
sudo apt-add-repository universe
sudo apt-add-repository multiverse
sudo apt-get update

# Assuming this is a development machine, we do not need shopping tips

gsettings set com.canonical.Unity.Lenses disabled-scopes "['more_suggestions-amazon.scope', \
    'more_suggestions-u1ms.scope', 'more_suggestions-populartracks.scope', 'music-musicstore.scope', \
    'more_suggestions-ebay.scope', 'more_suggestions-ubuntushop.scope', 'more_suggestions-skimlinks.scope']"

# Install Git and bash-completion
sudo apt-get install git bash-completion command-not-found aptitude -y

# Enable USB 3.0; usb_port_owner_info=2 indicates USB 3.0
sudo sed -i 's/usb_port_owner_info=0/usb_port_owner_info=2/' /boot/extlinux/extlinux.conf

# Disable USB auto-suspend
sudo sed -i '$s/$/ usbcore.autosuspend=-1/'  /boot/extlinux/extlinux.conf
```

## Enable Max Performance
NVIDIA disabled CPU max performance for power saving feature. This will unlock that

* Create script to unlock CPU performance
```shell
sudo vim /usr/local/bin/max_perf.sh
```
* Copy this code into the file
```shell
#!/bin/sh
# Set CPU to full performance on NVIDIA Jetson TK1 Development Kit
if [ $(id -u) != 0 ]; then
   echo "This script requires root permissions"
   echo "$ sudo "$0""
   exit
fi
 
# To obtain full performance on the CPU 
# eg: for performance measurements or benchmarking or when you don't care about power draw
# you can disable CPU scaling and force the 4 main CPU cores to always run at max performance until reboot:
 
echo 0 > /sys/devices/system/cpu/cpuquiet/tegra_cpuquiet/enable
echo 1 > /sys/devices/system/cpu/cpu0/online
echo 1 > /sys/devices/system/cpu/cpu1/online
echo 1 > /sys/devices/system/cpu/cpu2/online
echo 1 > /sys/devices/system/cpu/cpu3/online
echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# Clock the GPUs to max speed
echo 852000000 > /sys/kernel/debug/clock/override.gbus/rate
echo 1 > /sys/kernel/debug/clock/override.gbus/state

```

* Add to the startup script:
```shell
sudo vim etc/rc.local
```
* Copy and save the change
```shell
#!/bin/sh -e
# rc.local
#
# Make sure that the script will "exit 0" on success or any other value on error.
#
# In order to enable or disable this script just change the execution bits.
#

# Turn up the CPU and GPU for max performance
/usr/local/bin/max_perf.sh

exit 0
```

