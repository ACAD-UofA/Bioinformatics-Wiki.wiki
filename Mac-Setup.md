# Mounting server filesystems for direct access on a workstation
### Install SSHFS
Install both FUSE For Mac and SSHFS from: https://osxfuse.github.io/

### Make a directory to mount the cluster on
```bash
mkdir ~/ACAD2
```

### Mount using the following command
```bash
# To mount:
sshfs acad2:/localscratch/ ~/ACAD2 -o idmap=user,cache=no,volname=ACAD2

# To unmount
umount ACAD2
```

### Alternatively create a function in ~/.bash_profile
```bash 
mntACAD2() {
sshfs acad2:/localscratch/$1 ~/ACAD2 -o idmap=user,cache=no,volname=ACAD2
}
export -f mntACAD2
# Then just call mntACAD2 (like an alias)
```
