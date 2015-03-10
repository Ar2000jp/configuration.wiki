Install instructions for the quick & dirty edx port to Ubuntu 14.04 armhf.

dd image to a 64MB+ SD Card.
Setup /etc/network/interfaces
Remove /tmp from fstab
Setup 2GB swapfile
Copy your SSH keys

sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C7917B12
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E1DF1F24

cat > /etc/apt/sources.list.d/edx-ppas.list <<EOF
deb http://ppa.launchpad.net/chris-lea/node.js/ubuntu trusty main 
deb-src http://ppa.launchpad.net/chris-lea/node.js/ubuntu trusty main

deb http://ppa.launchpad.net/git-core/ppa/ubuntu trusty main 
deb-src http://ppa.launchpad.net/git-core/ppa/ubuntu trusty main
EOF

sudo apt-get install mongodb
sudo apt-get purge apache2

Follow these instructions, but using my repo, and edx_cubie.yml:
https://github.com/edx/configuration/wiki/edX-Ubuntu-12.04-64-bit-Installation