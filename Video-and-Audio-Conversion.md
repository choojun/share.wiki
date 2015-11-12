Install mplayer,mencoder into your linux. Create a file, named as avi2mpg with the following lines. It was tested in Fedora 9.
```
 usage="usage: avi2mpg <avi_path>"
 if [ $# = 0 ]
 then
 /bin/echo 1>&2 "$usage"
 exit 1
 fi
 base=`echo "$1" | sed -e 's/\.avi$//' -e 's/\.AVI$//'`
 mencoder -oac copy -ovc lavc -lavcopts vcodec=mpeg4 -o $base.mpg $1
```

