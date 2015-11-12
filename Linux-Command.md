
### Replace colon to dash for files
```
find . -name "*:*" -exec rename 's|:|-|g' {} \;
```

### Delete the finding's result
```
find . -name *.java | xargs rm
```

### Create iso
for target directory
```
mkisofs -RJ -o image.iso /burndirectory/
```
for target CD or DVD in sr0, check your drive number with command: sudo lshw -class disk
```
sudo cat /dev/sr0 > /home/mitch/example.iso
```

### Burn iso
check available devices
```
wodim --devices
```
perform the burning process
```
cdrecord -v -dao dev=/dev/scd0 Fedora-13-x86_64-DVD.iso
```

### Mount non-device files
```
 #-t iso9660 means to mount it according to the ISO format. Think of it as TAR for disks.
 #-r is indeed equivalent to -o ro: readonly.
 # -o loop means to mount it as a loop device: a device contained within a device.
 sudo mount -r -t iso9660 -o loop image_name.iso /media/iso/
 file myImage.dmg
 sudo mount -t hfs -o loop myImage.dmg /macdisk
 sudo umount -l /media/iso
```

### Creating ISO Image
#### From Bin/Cue Images 
```
bchunk IMAGE.bin IMAGE.cue IMAGE.iso
```
#### From Nero Images 
```
nrg2iso image.nrg image.iso 
```
#### From DMG image
Use dmg2img, rename the file extension from IMG to ISO, and Brasero will recognise the image and let you to burn the disc. 


### Enable auto-login in Fedora
```
 # at file gdm.conf
 [daemon]
 TimedLoginEnable=true
 TimedLogin=choojun
 TimedLoginDelay=3
 # or at file /etc/gdm/gdm.schemas
     <schema>
       <key>daemon/AutomaticLoginEnable</key>
       <signature>b</signature>
       <default>false</default>
     </schema>
     <schema>
       <key>daemon/AutomaticLogin</key>
       <signature>s</signature>
       <default></default>
     </schema>
     <schema>
       <key>daemon/TimedLoginEnable</key>
       <signature>b</signature>
       <default>true</default>
     </schema>
     <schema>
       <key>daemon/TimedLogin</key>
       <signature>s</signature>
       <default>choojun</default>
     </schema>
     <schema>
       <key>daemon/TimedLoginDelay</key>
       <signature>i</signature>
       <default>3</default>
     </schema>
```

### Cron Job in Linux
```
 # list existing job
 crontab -l
 # edit existing jon
 crontab -e
```

### File compressing
```
 tar -cjvf 111.tar.bz2 111/
 tar -czvf 111.tar.gz 111/
 gzip -d 222.gz
 gzip -d 333.Z
```

### Zombie Process
```
 see all zombie process
 ps aux | awk '{ print $8 " " $2 }' | grep -w Z
 kill all zombie process
 kill -HUP `ps -A -ostat,ppid | grep -e '^[Zz]' | awk '{print $2}'`
```

### Disable IPv6 in Ubuntu 12.04
```
 # add below lines into /etc/sysctl.conf
 net.ipv6.conf.all.disable_ipv6 = 1
 net.ipv6.conf.default.disable_ipv6 = 1
 net.ipv6.conf.lo.disable_ipv6 = 1
 # restart the service
 sudo sysctl -p
```