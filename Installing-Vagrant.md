# Ubuntu

1. Download the Vagrant Debian package:
  - Go to the [Vagrant 1.3.4 download page](http://downloads.vagrantup.com/tags/v1.3.4)
  - 32-bit Ubuntu: Download "vagrant_1.3.4_i686.deb"
  - 64-bit Ubuntu: Download "vagrant_1.3.4_x86_64.deb"

2. Open the .deb file in Software Update Manager.
3. Click "Install" or "Upgrade"
4. Install NFS (required to share folders with the host machine):
```
sudo apt-get install nfs-common nfs-kernel-server
```

# Mac OS X

1. Download the disk image:
  - Go to the [Vagrant 1.3.4 download page](http://downloads.vagrantup.com/tags/v1.3.4)
  - Download "Vagrant-1.3.4.dmg"
  - Double-click "Vagrant-1.3.4.dmg"
  - The "Vagrant" disk should mount on your Desktop.

2. In the "Vagrant" disk, double-click "Vagrant.pkg" and follow the instructions.