Welcome to the ZFS-root-filesystem-ubuntu wiki!
# System Requirements
* 64-bit Ubuntu 16.04 boot/install CD/USB/DVD, full installer not server, netboot or alternative
* 16Gb+ drive that is or can be completely wiped
* 4GB memory recommended

#STEP 0 :Check before installation
When you do "sudo apt-get update" you have problem with streamcli you have to do this in cli : "sudo apt-get upgrade"
Do a "rm /dev/disk/by-id/*" to clean the device ID
Make sure to install "gparted" and make a refresh to reload the device ID
you can check with ls /dev/disk/by-id/ -la
#STEP 1 : Prepare The Install Environment
launch gparted and create a new partition table and choose gpt on all of your disk which you want to add in zfs
#STEP 2 :installation of zfs on the live/cd
We choose raidz2 but you can take whatever you want but if do mirror you have to choose in the kernel which it should took for the boot ...
```
sudo su
apt-add-repository universe
apt-get update
apt-get install zfs-initramfs
zpool create -o ashift=12 -O atime=off -O compression=lz4 -O normalization=formD t5500 raidz2 /dev/disk/by-id/ata-TOSHIBA_DT01ACA200_46GR399KAS /dev/disk/by-id/ata-TOSHIBA_DT01ACA200_46NG799AS /dev/disk/by-id/ata-TOSHIBA_DT01ACA200_46NG599LAS
zfs create -V 10G t5500/tmp

```
