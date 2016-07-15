# Steps

```bash
gpart show
gpart add -t freebsd -b $START -s $SIZE ada0 # -t freebsd-ufs doesn't seem to work on MBR
newfs -U /dev/ada0s4
mkdir /17
echo "/dev/ufs/ada0s4          /17           ufs     rw              2       2" >> /etc/fstab
mount /17
chmod 777 /17 # Optional.
```

# Reference

* http://daemon-notes.com/articles/system/part-fs/gpt
* http://serverfault.com/questions/355323/freebsd-error-creating-new-slice-using-gpart
* man gpart(8)