```
git clone https://github.com/lukeshortcloud/winesapos.git
cd winesapos/scripts/
WINESAPOS_DISTRO= steamos
WINESAPOS_BUILD_IN_VM_ONLY= false
WINESAPOS_ENABLE_PORTABLE_STORAGE= true
WINESAPOS_DE= plasma
WINESAPOS_USER_NAME= guestsneezeos
WINESAPOS_SUDO_NO_PASSWORD= true
WINESAPOS_IMAGE_TYPE= minimal
sudo -E bash winesapos-install.sh
```

Basic Script for GuestSneezeOS (winesapOS base)