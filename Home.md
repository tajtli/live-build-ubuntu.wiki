Welcome to Live Build Ubuntu Wiki!

```sh
 3130  mkdir lb
 3131  cd lb
 3132  lb config noauto   --clean   --ignore-system-defaults   --mode ubuntu   --archive-areas "main universe restricted multiverse"   --apt-recommends false   --bootappend-live "boot=casper splash quiet --"   --parent-mirror-bootstrap http://archive.ubuntu.com/ubuntu   --parent-mirror-chroot http://archive.ubuntu.com/ubuntu   --parent-mirror-chroot-security http://security.ubuntu.com/ubuntu   --parent-mirror-binary http://archive.ubuntu.com/ubuntu   --parent-mirror-binary-security http://security.ubuntu.com/ubuntu   --mirror-bootstrap http://archive.ubuntu.com/ubuntu   --mirror-chroot http://archive.ubuntu.com/ubuntu   --mirror-chroot-security http://security.ubuntu.com/ubuntu   --mirror-binary http://archive.ubuntu.com/ubuntu   --mirror-binary-security http://security.ubuntu.com/ubuntu   --firmware-chroot false   --firmware-binary false   --linux-flavours ""   --linux-packages linux   --debian-installer live   --apt-indices false   --backports true --initramfs auto   --zsync false   --binary-images iso-hybrid    --architecture amd64   --keyring-packages ubuntu-keyring --apt-options "--yes --force-yes --option APT::Install-Recommends=true" \
 3133  sed -i 's/precise/xenial/g' config/bootstrap
 3134  sed -i 's/precise/xenial/g' config/build
 3135  sed -i 's/precise/xenial/g' config/binary
 3136  grep -r precise .
 3137  sudo lb build
```