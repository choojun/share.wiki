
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

### Convert Bin/Cue Images to ISO Image using Linux Command
```
bchunk IMAGE.bin IMAGE.cue IMAGE.iso
```
### Convert Nero Images to ISO Image using Linux Command
```
nrg2iso image.nrg image.iso 
```
### Convert DMG image to ISO image or burn into DVD
Use dmg2img, rename the file extension from IMG to ISO, and Brasero will recognise the image and let you to burn the disc. 
