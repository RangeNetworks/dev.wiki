Use this page to setup a development environment that is identical to those used internally at Range Networks. We are working to support other development environments setups in the future but this one is guaranteed to work.

## Install Base Operating System

If you're already running Ubuntu Desktop or Server 32-bit 12.04, you can skip this section.

1. download Ubuntu Server 32-bit 12.04.4 LTS [from here](http://sunsite.rediris.es/mirror/ubuntu-releases/precise/ubuntu-12.04.4-server-i386.iso)
1. boot the .iso on a fresh machine (VMWare virtual machines are also often used)
1. select "English" for language
1. press F4
1. select "Install a minimal system" from install type
1. select "Install Ubuntu Server" from main menu
1. select your language
1. select your country
1. use keyboard layout auto-detection or select the country and layout
1. enter a hostname
1. enter "openbts" for "full name for the new user"
1. enter "openbts" for "username for your account"
1. enter and confirm a password for the openbts account
1. select "no" to "Encrypt your home directory?"
1. select "Guided - Use Entire Disk" for "Partitioning method"
1. select/confirm the disk you'd like to use
1. select "yes" to "Write the changes to disks?"
1. enter nothing for "HTTP Proxy" and select continue
1. select "No automatic updates"
1. toggle OpenSSH on in "Software selection"
1. select "continue"
1. select "yes" to "Install the GRUB boot loader on a hard disk"
1. select "continue" to "Finish the installation"

## Installing a Modern Git

The OpenBTS project utilizes several new features in Git. To make sure your client is compatible (e.g. newer than 1.8.2), perform the following.

    $ sudo add-apt-repository ppa:git-core/ppa
    (press enter to continue)
    $ sudo apt-get update
    $ sudo apt-get install git

Once you have git installed, most of the remaining installation process is automated via scripts.

## Onward!

Now that you have a development environment prepared, move on to [[downloading the source|Downloading-the-Source]].