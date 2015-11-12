

### Fedora 12
```
 sudo yum install yum-plugin-fastestmirror
 sudo rpm -ivh http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-stable.noarch.rpm
 sudo rpm -ivh http://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-stable.noarch.rpm
 sudo yum update firefox thunderbird pidgin gimp mysql mysql-* openoffice.org-* 
 yum install VirtualBox-OSE VirtualBox-OSE-guest kmod-VirtualBox-OSE
 # Download codec http://www.mplayerhq.hu/MPlayer/releases/codecs/all-20100303.tar.bz2
 sudo mkdir -p /usr/lib/codecs
 sudo tar -jxvf all-20100303.tar.bz2 --strip-components 1 -C /usr/lib/codecs/
 # for DVD playing
 sudo rpm -ivh http://rpm.livna.org/livna-release.rpm
 sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-livna
 sudo yum install libdvdcss
 sudo yum install xmms xmms-mp3 xmms-faad2 xmms-pulse xmms-skins rhythmbox gstreamer gstreamer-plugins-ugly gstreamer-plugins-bad gstreamer-ffmpeg amarok xine-lib-extras-freeworld mplayer mplayer-gui gecko-mediaplayer mencoder xine-ui xine-lib-extras xine-lib-extras-freeworld vlc dia istanbul gtk-recordmydesktop latex2rtf texmaker latex2rtf texlive-science texlive-* gparted ffmpeg mysql-query-browser mysql-administrator gtkpod smplayer p7zip unrar
 sudo yum install audacious audacious-plugins-freeworld*
 # for MS font, download http://www.mjmwired.net/resources/files/msttcore-fonts-2.0-3.noarch.rpm
 sudo rpm -ivh msttcore-fonts-2.0-3.noarch.rpm
 # more guide  at http://www.mjmwired.net/resources/mjm-fedora-f12.html http://www.dnmouse.org/guides.html http://www.if-not-true-then-false.com/
 # or use Autoten 
 # For F11:
 # sudo rpm --import http://dnmouse.org/RPM-GPG-KEY-dnmouse
 # sudo rpm -Uvh http://dnmouse.org/autoten-4.1-8.fc11.noarch.rpm
 # For F10:
 # sudo rpm --import http://dnmouse.org/RPM-GPG-KEY-dnmouse
 # sudo rpm -Uvh  http://dnmouse.org/autoten-4-1.fc11.noarch.rpm 
```