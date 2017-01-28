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
* NVIDIA disabled CPU max performance for power saving feature. This will unlock that

```
# Add script to run at maximum performance
sudo cp max_performance.sh /usr/local/bin

# And add them to the startup script, as well as a few other tidbits
sudo cp rc.local/etc
```


