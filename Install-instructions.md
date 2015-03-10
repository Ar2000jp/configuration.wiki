Install instructions for the quick & dirty edx port to Ubuntu 14.04 armhf for the Cubietruck.

Download the files from here: https://drive.google.com/folderview?id=0BxQIiW1ISgsqfklxZTFhWE9qSmx0dDFDUkxFelJtTk9uczFHcU5iMVdVdkZFOFRTM3diWHc&usp=sharing

Steps:
- dd trusty-hdd-sd.img image to a 64MB+ SD Card.
- Make a primary ext4 partition on the Cubie HDD. It must appear as /dev/sda1 on the Cubie.
- Extract rootfsDump.tar.bz2 to the partition you created.

The following steps are to be performed on the Cubie's HDD:
- Setup /etc/network/interfaces
- Remove /tmp entry from fstab
- Setup 2GB swapfile

Do these after rebooting into the new OS:
- Copy firstrun.sh to the Cubie and do "sudo sh ./firstrun.sh"
- Copy your SSH keys. edX switches to key auth only.
- Add ppa keys:  
     sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C7917B12  
     sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E1DF1F24
- Add ppas:  
     sudo su  
     cat > /etc/apt/sources.list.d/edx-ppas.list <<EOF  
     deb http://ppa.launchpad.net/chris-lea/node.js/ubuntu trusty main  
     deb-src http://ppa.launchpad.net/chris-lea/node.js/ubuntu trusty main  
     
     deb http://ppa.launchpad.net/git-core/ppa/ubuntu trusty main  
     deb-src http://ppa.launchpad.net/git-core/ppa/ubuntu trusty main  
     EOF

- sudo apt-get install mongodb
- sudo apt-get purge apache2
- Follow these instructions: https://github.com/edx/configuration/wiki/edX-Ubuntu-12.04-64-bit-Installation , but using this repo: git@github.com:Ar2000jp/configuration.git & the ar/cubie-port-devel branch, and use the edx_cubie.yml or edx_cubie_min.yml playbook.

- After several hours (~7 hours on mine), the installation should be finished.
