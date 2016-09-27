# VM setup for BioinfWorkshop
###### From Bioinfo ACAD 2015

## Build Master VM
*Access and security - Keypairs/import keypair*

On nectar website, select *image and snapshot, Ubuntu 12.04...* ("ACAD_BioWorkshop15_Master" - 118.138.243.26)

Login using keypair in *~/ownCloud/(shared)/BioinfoWorkshop/2015/0_NectarVM/BioinfWorkshop.key*

or

*acad:/localscratch/shared_nectar/BioinfWorkshop.key*

ssh ubuntu@IPADDRESS

`ssh -i ~/ownCloud/BioinfoWorkshop/2015/0_NectarVM/BioinfWorkshop.key ubuntu@118.138.243.26`

Set ubuntu password

`echo -e "ubuntu:ACADrocks" | sudo chpasswd`

or

`sudo passwd`

### Install pip, git, a perl script for the master script and pssh (parallel ssh scp slurp)
```
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install python-dev
sudo apt-get install -y python-pip git libxml-twig-perl pssh
sudo pip install python-glanceclient
sudo pip install python-novaclient
sudo pip install python-swiftclient
sudo apt-get install screen
```
### Get openrc file (automatic variable setup)
From the nectar website: *Access and Security/API Access/Download Open Stack RC file* (from BIG-SA project if necessary = BIG-SA-openrc.sh)

Download all instantiation files + openrc credentials

`scp -r ~/ownCloud/BioinfoWorkshop/2015/0_NectarVM/VM_Instantiation ubuntu@118.138.243.26:/home/ubuntu/`

In MasterVM

`source /home/ubuntu/VM_Instantiation/BIG-SA-openrc.sh`

Password Ju (reset password under NectarCloud website, Name/Setting - next to sign out)
>ZjIzODI1ZGFhNjgzMzZi

Check with

`nova list`


## Master Launcher
```
cd VM_Instantiation
chmod +x *
```

Master script to launch VMs in parallel

Open master_launcher.sh and modify accordingly. e.g.:

>NECTAR_IMAGE_NAME='ACAD_BioWorkshop15_Snap1'
>VM_NAME_PREFIX='ACAD_BioWorkshop15-'
>CELL='monash-01'
>KEYPAIR_NAME='BioinfWorkshop'
>NUMBER_OF_VMS=3
>STARTING_FROM_NUMBER=1
>FLAVOR_SIZE='m1.medium'
>TEMPLATE_NX_SESSION_FILE='./template.nxs'
>POST_INSTANTIATION_SCRIPT='post_instantiation_script.sh'

run master script

`./master_launcher.sh`

copy .nxs files to distribute to local machines

`scp ubuntu@118.138.243.26:/home/ubuntu/VM_Instantiation/ACAD*.nxs ~/ownCloud/BioinfoWorkshop/2015/0_NectarVM/VMs/`


# Parallel ssh (pssh)
### List home directory of all VMs on the terminal
```
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ls /
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ls /
```
### Install something on all VMs
`parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no sudo apt-get install -y gitg`
### Copy a file on all VMs and check it is there
```
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ACAD.jpg /home/trainee/Desktop/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ls /home/trainee/Desktop
```


# Re-instantiate all VMs
On NectarCloud webpage: *terminate all instances*

in *~/ownCloud/BioinfoWorkshop/2015/0_NectarVM/VMs*: remove all .nxs files

in MasterVM */home/ubuntu/VM_Instantiation/*

`rm ACAD-BioWorkshop15* post_instantiation_script.sh hostname2ip.txt`

Modify and Re-run master_launcher.sh


# Other notes

#### Martin's data
```
#parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/Tutorials_Data/1_MartinKircher/install_references.sh /opt/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline bash /opt/install_references.sh
```

#### Paul's tutorial
```
#parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/Tutorials_Data/2_PaulStothard/tutorial_part_A_version20151104b /mnt/
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/Tutorials_Data/2_PaulStothard/tutorial_part_B_version20151104 /home/trainee/Desktop/
```

## Master VM V2
>ACAD_BioWorkshop15_Master_V2

```
ssh -i ~/ownCloud/BioinfoWorkshop/2015/0_NectarVM/BioinfWorkshop.key ubuntu@146.118.99.45
scp -r ~/ownCloud/BioinfoWorkshop/2015/0_NectarVM/VM_Instantiation ubuntu@146.118.99.45:/home/ubuntu/
```
#### copy .nxs files to distribute to local machines
`scp ubuntu@146.118.99.45:/home/ubuntu/VM_Instantiation/ACAD*.nxs ~/ownCloud/BioinfoWorkshop/2015/0_NectarVM/VMs_V2/`

#### copy tutorials and data on Master VM V2
'scp -r ~/ownCloud/BioinfoWorkshop/2015/1_MartinKircher ubuntu@146.118.99.45:/home/ubuntu/Tutorials_Data'

#### ACAD_BW15_V2-001
>115.146.87.75

```
ssh -i ~/ownCloud/BioinfoWorkshop/2015/0_NectarVM/BioinfWorkshop.key ubuntu@115.146.87.75
ssh trainee@115.146.87.75
```
##### Test first two VMs:
'parallel-ssh -t -1 --hosts <(cut -f2 Test2VMs_IP.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ls /home/trainee'


### Martin's tutorial
#### Material form owncloud to Master VM V2
'scp -r ~/ownCloud/BioinfoWorkshop/2015/1_MartinKircher/FTP ubuntu@146.118.99.45:/home/ubuntu/Tutorials_Data/1_MartinKircher/'

#### make Monday folder as symlink from /mnt/
```
#parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mkdir -p /mnt/Monday/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /mnt/Mon /home/trainee/Desktop/
```
#### Distributing material to VMs
'parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/Tutorials_Data/1_MartinKircher/FTP/* /mnt/Mon/'


#### Change permission of /mnt/ (failed on VM 3 and 9 down... reboot)
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo chmod 777 /mnt
#### Martin's data (failed on VM 3 and 9 down... reboot)
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline wget http://krishna.gs.washington.edu/members/mkircher/materials/NGS_Adelaide_2015/files.tgz -P /mnt/Mon/data

#### Also on VM 3 and 9 after reboot
parallel-ssh -t -1 --hosts <(cut -f2 VM3and9_IP.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo chmod 777 /mnt
parallel-ssh -t -1 --hosts <(cut -f2 VM3and9_IP.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline wget http://krishna.gs.washington.edu/members/mkircher/materials/NGS_Adelaide_2015/files.tgz -P /mnt/Mon/data

#### Untar and move folders...
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no tar -xzf /mnt/Mon/data/files.tgz -C /mnt/Mon/data/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no mv /mnt/Mon/data/NGS_workshop_2015/Reference_Genomes /mnt/Mon/data/NGS_workshop_2015/Reference_Genomes_PRE
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no mv /mnt/Mon/data/NGS_workshop_2015/* /mnt/Mon/data/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no rm -r /mnt/Mon/data/NGS_workshop_2015
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no cp -r /mnt/Mon/data/Reference_Genomes_PRE/SORT1 /mnt/Mon/data/Reference_Genomes/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no mv /mnt/Mon/data/Reference_Genomes_PRE /mnt/Mon/data/LEGACY_Reference_Genomes


#### Download and run "install_references.sh"
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/Tutorials_Data/1_MartinKircher/install_references.sh /home/trainee
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline bash /home/trainee/install_references.sh
#### install_references_V2
scp -r ~/ownCloud/BioinfoWorkshop/2015/1_MartinKircher/install_references_V2.sh ubuntu@146.118.99.45:/home/ubuntu/Tutorials_Data/1_MartinKircher
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/Tutorials_Data/1_MartinKircher/install_references_V2.sh /home/trainee
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline bash /home/trainee/install_references_V2.sh

#### indexes for reference from cluster
from acad2 in /localscratch/Refs/BWA_BT2_index_martin

scp indexes.tgz ubuntu@146.118.99.45:/mnt/

from Master VM V2 - only IPs 1 to 31 (option --par 70 should increase the default 32 parallel ssh...)
#parallel-scp -t -1 --hosts <(cut -f2 IP_1to31.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /mnt/indexes.tgz /mnt/Mon/data/Reference_Genomes/GRCh37/
#parallel-ssh -t -1 --hosts <(cut -f2 IP_1to31.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm /mnt/Mon/data/Reference_Genomes/GRCh37/indexes.tgz
# only IPs 32 to 57
parallel-scp -t -1 --hosts <(cut -f2 IP_32to57.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /mnt/indexes.tgz /mnt/Mon/data/Reference_Genomes/GRCh37/
# untar and mv to parent directory
parallel-ssh -t -1 --hosts <(cut -f2 IP_32to57.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no tar -xzf /mnt/Mon/data/Reference_Genomes/GRCh37/indexes.tgz -C /mnt/Mon/data/Reference_Genomes/GRCh37/
parallel-ssh -t -1 --hosts <(cut -f2 IP_32to57.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no mv /mnt/Mon/data/Reference_Genomes/GRCh37/Indexes/* /mnt/Mon/data/Reference_Genomes/GRCh37/
parallel-ssh -t -1 --hosts <(cut -f2 IP_32to57.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no rm -r /mnt/Mon/data/Reference_Genomes/GRCh37/Indexes/

# Replace hands-on html file
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm /mnt/Mon/Hands-On*
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline wget http://krishna.gs.washington.edu/members/mkircher/materials/NGS_Adelaide_2015/Hands-On.html -P /mnt/Mon/


### Paul's tutorial
# Slides
http://tinyurl.com/nclwfoq

# Get material from owncloud to master VM
scp -r ~/ownCloud/BioinfoWorkshop/2015/2_PaulStothard ubuntu@146.118.99.45:/home/ubuntu/Tutorials_Data
#wget https://www.dropbox.com/s/qpx6f13271o0fty/rnaseq_workshop.tar.gz?dl=1 -O ./rnaseq_workshop.tar.gz
wget ftp://ftp.ensembl.org/pub/release-76/fasta/sus_scrofa/dna/Sus_scrofa.Sscrofa10.2.dna.chromosome.4.fa.gz
wget ftp://ftp.ensembl.org/pub/release-76/gtf/sus_scrofa/Sus_scrofa.Sscrofa10.2.76.gtf.gz

# make Tuesday folder as symlink from /mnt/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mkdir -p /mnt/Tuesday/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /mnt/Tuesday /home/trainee/Desktop/

# Distribute material to VMs
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/Tutorials_Data/2_PaulStothard/* /mnt/Tuesday

parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline tar -xvzf /mnt/Tuesday/rnaseq_workshop.tar.gz -C /mnt/Tuesday/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm /mnt/Tuesday/rnaseq_workshop.tar.gz
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mv /mnt/Tuesday/Sus* /mnt/Tuesday/rnaseq_workshop/reference_genome/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm /mnt/Tuesday/tutorial*

parallel-ssh -p 60 -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline wget http://tinyurl.com/nclwfoq -P /mnt/Tuesday/rnaseq_workshop/ -O RNA-Seq_tutorial_presentation.pdf
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mv RNA-Seq_tutorial_presentation.pdf /mnt/Tuesday/rnaseq_workshop/RNA-Seq_tutorial_presentation.pdf


parallel-ssh -p 60 -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /mnt/Tuesday/rnaseq_workshop/ /home/trainee/rnaseq_workshop


### Remco

# Change permission of /mnt/ (only because we had to reboot some VMs)
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo chmod 777 /mnt

# make Wednesday folder as symlink from /mnt/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mkdir -p /mnt/Wednesday/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /mnt/Wednesday /home/trainee/Desktop/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /opt/beast/examples/nexus/26.nex /mnt/Wednesday
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /opt/beast/examples/nexus/29.nex /mnt/Wednesday
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /opt/beast/examples/nexus/47.nex /mnt/Wednesday
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /opt/beast/templates/StarBeast.xml /mnt/Wednesday


# Data at
https://www.cs.auckland.ac.nz/~remco/adelaide/
# Transfer data to master VM V2
scp -r ~/ownCloud/BioinfoWorkshop/2015/3_RemcoBouckaert ubuntu@146.118.99.45:/home/ubuntu/Tutorials_Data/
# Distribute material to VMs
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/Tutorials_Data/3_RemcoBouckaert/* /mnt/Wednesday
# Unzip
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline "unzip -d /mnt/Wednesday/ /mnt/Wednesday/BFD-tutorial2015.zip"
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo mv /mnt/Wednesday/BFD-tutorial2015.zip /opt
# Remove old version of the tutorial
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm /opt/StarBEASTTutorialv2.0.3.pdf


# cmd for VMs
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo cp /opt/bashrc_trainee /home/trainee/.bashrc
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo chmod 777 /home/trainee/.bashrc
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline "echo 'export LD_LIBRARY_PATH=/usr/local/lib' >> /home/trainee/.bashrc"
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline source /home/trainee/.bashrc

wget http://www.indriid.com/2014/speciesDA.jar -P ../
parallel-scp --par 70 -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ../speciesDA.jar /mnt/Wednesday/


#VM 57
scp trainee@115.146.94.173:/home/trainee/Desktop/Wednesday/sbeast.xml ./
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./sbeast.xml /mnt/Wednesday/


##### Rob
qiita.microbio.me
http://tinyurl.com/p4ud9ua

# Test on VM 2
ssh trainee@115.146.87.74
ssh ubuntu@115.146.87.74

#!/bin/bash -l
rm /home/trainee/Desktop/firefox_link.desktop

echo "[Desktop Entry]
Name=Thursday_QIITA
Type=Application
Encoding=UTF-8
Comment=Link to QIITA webpage
Exec=firefox http://qiita.microbio.me/
Icon=/usr/lib/firefox/browser/icons/mozicon128.png
Terminal=FALSE" > /home/trainee/Desktop/firefox_QIITA.desktop
chmod +x /home/trainee/Desktop/firefox_QIITA.desktop

echo "[Desktop Entry]
Name=Thursday_Notes
Type=Application
Encoding=UTF-8
Comment=Link Google doc notes for Qiita
Exec=firefox tinyurl.com/p4ud9ua
Icon=/usr/lib/firefox/browser/icons/mozicon128.png
Terminal=FALSE" > /home/trainee/Desktop/firefox_Notes.desktop
chmod +x /home/trainee/Desktop/firefox_Notes.desktop

> FirefoxDesktopShortcuts_Rob.sh in Master VM2

parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./FirefoxDesktopShortcuts_Rob.sh /opt/
parallel-ssh --par 70 -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo bash /opt/FirefoxDesktopShortcuts_Rob.sh

## WebGL is disabled in Firefox


##### Amanda

QIIME
/usr/local/bin/split_otu_table.py

# make distro packages executable
parallel-ssh --par 70 -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo chmod -R a+x /usr/local/lib/python2.7/dist-packages/
parallel-ssh --par 70 -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo pip install future
parallel-ssh --par 70 -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline sudo pip install --upgrade future

# make Friday folder as symlink from /mnt/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mkdir -p /mnt/Friday/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ln -s /mnt/Friday /home/trainee/Desktop/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline cp -r /opt/moving_pictures_tutorial-1.9.0/ /mnt/Friday/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mv /mnt/Friday/moving_pictures_tutorial-1.9.0/ /mnt/Friday/tutorial

# Tutorial cmds
scp -r ~/ownCloud/BioinfoWorkshop/2015/5_AmandaBirmingham/qiime_tutorial.txt ubuntu@146.118.99.45:/home/ubuntu/VM_Instantiation/
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /home/ubuntu/VM_Instantiation/qiime_tutorial.txt /mnt/Friday/

sudo apt-get install libcanberra-gtk3-module

##########
# VMs
##########

2	Julien
3	Amanda
57	Remco
59	Bastien
60	was ?

65	Rob
66	was 43
67	was 19
68	was ?
69	Graham/Miguel
70	Laura


##########
# OLD CMDs
##########

### Keyboard shortcuts between windows and linux
control-alt-k


# copy .nxs files to distribute to local machines
scp ubuntu@118.138.242.234:BioinfoWorkshop2014/*.nxs ~/Dropbox/BioinfoWorkshop2014/


## Nova cmds
# Flavor list for types of VMs to launch
nova flavor-list
# Zone list for what server to launch from (monash, melbourne, etc...)
nova availability-zone-list

## SWIFT
# Download test file from the VM
wget http://www.smh.com.au/ffximage/250koala,0.jpg
# upload on object storage (on BIG_SA project)
swift upload ACAD_2013 250koala,0.jpg
# Change permissions to make file publicly available via URL
swift post --read-acl='.r:*,.rlistings' ACAD_2013
# Get URL
echo "https://swift.rc.nectar.org.au:8888/v1/AUTH_${OS_TENANT_ID}/ACAD_2013/250koala,0.jpg"
(should report:"https://swift.rc.nectar.org.au:8888/v1/AUTH_33065ff5c34a4652aa2fefb292b3195a/ACAD_2013/250koala,0.jpg")
# can then wget from the URL
# Delete
swift delete ACAD_2013 250koala,0.jpg


## Parallel ssh (pssh)
# list home directory of all VMs on the terminal
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ls /
# Install something on all VMs
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user ubuntu --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no sudo apt-get install -y gitg
# copy a file on all VMs and check it is there
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no 250koala,0.jpg /home/trainee/Desktop/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline ls /home/trainee/Desktop


parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'echo "export PATH=/opt/hmmer-3.1b1-linux-intel-x86_64:/opt/hmmer-3.1b1-linux-intel-x86_64/binaries:$PATH" >> ~/.bashrc'


## Tried parallel ssh from Containers...
#echo "https://swift.rc.nectar.org.au:8888/v1/AUTH_${OS_TENANT_ID}/ACAD_Wed/"
#https://swift.rc.nectar.org.au:8888/v1/AUTH_33065ff5c34a4652aa2fefb292b3195a/ACAD_Wed/
#parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline wget https://swift.rc.nectar.org.au:8888/v1/AUTH_33065ff5c34a4652aa2fefb292b3195a/ACAD_Wed/ -P /mnt/ACAD/working_dir/Tue/
#parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm -rf /mnt/ACAD/working_dir/Tue/ /mnt/ACAD/working_dir/Wed/ /mnt/ACAD/working_dir/Thu/ /mnt/ACAD/working_dir/Fri/

## Parallel scp from Master VM

parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm -rf /mnt/ACAD/working_dir/Tue/ /mnt/ACAD/working_dir/Wed/ /mnt/ACAD/working_dir/Thu/ /mnt/ACAD/working_dir/Fri/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mv /mnt/ACAD/working_dir/Mon/ /mnt/ACAD/working_dir/Mon_Bent/
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm /mnt/ACAD/working_dir/YERS*

# in nectar-workshop-template-master/
mkdir Mon_Bent
#From local
scp SJB\ ACAD\ Cmdline\ Workshop\ 2013.pdf ubuntu@118.138.241.245:/home/ubuntu/nectar-workshop-template-master/Mon_Bent
#From nectar-workshop-template/
parallel-scp -t -1 -r --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./Mon_Bent/ /mnt/ACAD/working_dir/
#3 VMs are not uploading files, upload directly from local
scp SJB\ ACAD\ Cmdline\ Workshop\ 2013.pdf acad_trainee@118.138.241.5:/mnt/acad_trainee/ACAD/Mon_Bent/
scp SJB\ ACAD\ Cmdline\ Workshop\ 2013.pdf acad_trainee@118.138.242.210:/mnt/acad_trainee/ACAD/Mon_Bent/
scp SJB\ ACAD\ Cmdline\ Workshop\ 2013.pdf acad_trainee@118.138.242.221:/mnt/acad_trainee/ACAD/Mon_Bent/


mkdir Tue_Orlando
cd Tue_Orlando
swift download ACAD_Wed
cd ..
parallel-scp -t -1 -r --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./Tue_Orlando/ /mnt/ACAD/working_dir/
#3 VMs are not uploading files, upload directly from local
scp SLM* acad_trainee@118.138.241.5:/mnt/acad_trainee/ACAD/Tue_Orlando/
scp SLM* acad_trainee@118.138.242.210:/mnt/acad_trainee/ACAD/Tue_Orlando/
scp SLM* acad_trainee@118.138.242.221:/mnt/acad_trainee/ACAD/Tue_Orlando/


mkdir Wed_Pickrell
cd Wed_Pickrell
swift download ACAD_Tue
cd ..
parallel-scp -t -1 -r --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./Wed_Pickrell/ /mnt/ACAD/working_dir/
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./Wed_Pickrell/structure_linux_frontend.tar.gz /mnt/ACAD/working_dir/Wed_Pickrell/

parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mkdir /mnt/ACAD/working_dir/Thu_Knight



## Make all trainee folders available after the workshop
# Create tar ball of the trainee folder on all VMs with the machine hostname in file name
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'cd /home; tar zcf /tmp/`hostname`-trainee.tar.gz ./trainee'
# Copy all compressed trainee folders on API VM
parallel-slurp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /tmp/*-trainee.tar.gz ./
# create symlinks to avoid IP address folder names
ln -s ./*/*-Mon_Bent.tar.gz ./
# Upload all folders on the BIG-SA container
swift upload ACAD_2013 *-trainee.tar.gz


### MONDAY
parallel-ssh -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'cd /mnt/acad_trainee/ACAD/; tar zcf ~/`hostname`-Mon_Bent.tar.gz ./Mon_Bent'
parallel-slurp -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /mnt/acad_trainee/*-Mon_Bent.tar.gz ./
parallel-ssh -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'rm /mnt/acad_trainee/`hostname`-Mon_Bent.tar.gz'

mv ./118*/*-Mon_Bent.tar.gz ./SlurpMon_Bent/
rm -r 118.*

swift upload ACADBioInfoWorkshop2013 ./1_MondaySession/*-Mon_Bent.tar.gz
swift post --read-acl='.r:*,.rlistings' ACADBioInfoWorkshop2013
echo "https://swift.rc.nectar.org.au:8888/v1/AUTH_${OS_TENANT_ID}/ACADBioInfoWorkshop2013"

# Public URL - Each attendee needs to modify VM number (acad-2013-0XX)
https://swift.rc.nectar.org.au:8888/v1/AUTH_33065ff5c34a4652aa2fefb292b3195a/ACADBioInfoWorkshop2013/1_MondaySession/acad-2013-0XX-Mon_Bent.tar.gz


### TUESDAY
#parallel-ssh -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'cd /mnt/acad_trainee/ACAD/; tar zcf ~/`hostname`-Tue_Orlando.tar.gz ./Tue_Orlando'
#sudo parallel-slurp -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /mnt/acad_trainee/*-Tue_Orlando.tar.gz /mnt/
#parallel-ssh -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'rm /mnt/acad_trainee/`hostname`-Tue_Orlando.tar.gz'
## Tue folder too big after the session - put the original files online...
tar zcf Tue_Orlando.tar.gz ./Tue_Orlando/

mkdir ./2_TuesdaySession/
mv Tue_Orlando.tar.gz ./2_TuesdaySession/
#rm -r 118.*

swift upload ACADBioInfoWorkshop2013 ./2_TuesdaySession/Tue_Orlando.tar.gz
# Public URL
https://swift.rc.nectar.org.au:8888/v1/AUTH_33065ff5c34a4652aa2fefb292b3195a/ACADBioInfoWorkshop2013/2_TuesdaySession/Tue_Orlando.tar.gz


### WEDNESDAY
parallel-ssh -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'cd /mnt/acad_trainee/ACAD/; tar zcf ~/`hostname`-Wed_Pickrell.tar.gz ./Wed_Pickrell'
parallel-slurp -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no /mnt/acad_trainee/*-Wed_Pickrell.tar.gz ./
parallel-ssh -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'rm /mnt/acad_trainee/`hostname`-Wed_Pickrell.tar.gz'

mkdir ./3_WednesdaySession/
mv ./118*/*-Wed_Pickrell.tar.gz ./3_WednesdaySession/
rm -r 118.*

swift upload ACADBioInfoWorkshop2013 ./3_WednesdaySession/*-Wed_Pickrell.tar.gz
# Public URL - Each attendee needs to modify VM number (acad-2013-0XX)
https://swift.rc.nectar.org.au:8888/v1/AUTH_33065ff5c34a4652aa2fefb292b3195a/ACADBioInfoWorkshop2013/3_WednesdaySession/acad-2013-0XX-Wed_Pickrell.tar.gz


### THURSDAY
tar zcf Thu_Knight.tar.gz ./Thu_Knight/

mkdir ./4_ThursdaySession/
mv Thu_Knight.tar.gz ./4_ThursdaySession/

swift upload ACADBioInfoWorkshop2013 ./4_ThursdaySession/Thu_Knight.tar.gz
# Public URL
https://swift.rc.nectar.org.au:8888/v1/AUTH_33065ff5c34a4652aa2fefb292b3195a/ACADBioInfoWorkshop2013/4_ThursdaySession/Thu_Knight.tar.gz


### PRESENTATIONS
tar zcf Presentations.tar.gz ./Presentations/
mkdir ./5_Presentations/
mv Presentations.tar.gz ./5_Presentations/
swift upload ACADBioInfoWorkshop2013 ./5_Presentations/Presentations.tar.gz
# Public URL
https://swift.rc.nectar.org.au:8888/v1/AUTH_33065ff5c34a4652aa2fefb292b3195a/ACADBioInfoWorkshop2013/5_Presentations/Presentations.tar.gz





### IP address ranges for ITS
# Could you open port 22
115.146.92.0/22 (that's 115.146.92.0 to 115.146.95.255) (melbourne-np  Cell)
115.146.84.0/22 (that's 115.146.84.0 to 115.146.87.255) (melbourne-qh2 Cell)
118.138.240.0/21 (that's 118.138.240.0 to 118.138.247.255) (monash Cell)
130.102.154.0/23 (that's 130.102.154.0 to 130.102.155.255) (qld Cell)








### Open Stack Password
# Julien:
YmJmNjA2Zjk2YzdlYTVh

#Bastien:
ZmExM2NhYWQ1YzIwZDhl

#Jimmy:
Y2EwOGI5OTEzM2EzY2Qx

### ssh public keys
# BioinfWorkshop
ssh-rsa AAAAB3NzaC1yc2EAAAABIwAAAQEA0y3I734g+8d+RdcpRqG0o49zA7SgiG+V//JfjX03uCuRJFPO+YT7wA0oYzyCl1bX4tBLbBGqGCi/krV/XCzQ/hLPz1Nz15P2oryF+skAPn7gNEMQ2/H2QVfAv7QWP/3MrrrYCKmJSZ6mWoJndiU4NeOmq9nlGNz4AW/SrTATnF/XG5vDNkLRRzPcayuaRV3+8qM/R/JXNjhDho94TIGNGT837D/ALxZhe2Hqj4d1oH21udUey8aM+HabeZVAN0VH1+GfdsALIpIYTdFy5SXWc5k18PwfCiBf4+APeaQPjf+1cFScQHak8MHt0rEdWbCr8aZZ7Ji+9ChLfEZZnxSPPQ== jsoubrier@acad.ersa.edu.au


# Jimmy
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDbgzsoAF7h2iUQEaIFYec7uoHQ6M2gDMqYSRNSWCsYA8E4U+Ls9X4GnlayNV7cFWg9wmgG/xSSm+MdrSScOLGSO0TAm11b6CoK6QddJz2P64/iKZ3AEFYWerXWX0AZOWfx5XloOOJCRR3SVGuyuN8r93mCiGk7fxSLPwfaY2xuFgDZ8fZ0GtCVZwvrnN66Zmu1u5TxqE0HN+5YgnW2VUSE+Fto4bzxK2nZ0Z+dyo9WzbWlDWi9yCSBwEBCQA2N0fEUozipa3RkYXUoBOjJTrCqxLa+suD6lRsgEocdwqGNddrwER51WPxq1HM+m1MO/kDaxAvnGRm/FBSODlgWsY/z jbreen@JB-Work-MBP2013.local

#Bastien MacBookPro
#ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCcEFZJ5tluMKCUF4kGRRKkUEzUekV/gcEp253kg3/MkLhCrPaIRuZSajCtaGGSTTV4EgWG319chY/LdGgjVGNhQlls6/zMp70V25mWkQgESgVTW/DuSJPTR7OlTm5gYPJZ89pm64/XhCYuw7qi8AVr6kCr5jamXyy63H6ASfg3JF6gdTNDg5fkCRtdBjRdQxq04PZ+tOwBYWuSodWnHx1yumFaIZj3xFXdLtpf9PHBvfcAQ1ooRlBySdTCDUJlvAnfnmI+B4EMJkX6qYPai8R16TD64uQrRxvwCcUzqds8p+pt7RGoVFYrCXWS6qxr8HYRPgc9UrCvH0epCua8NQ1t bastien@Bastien-Llamass-MacBook-Pro.local

# Julien ACADAir1
#ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDw2oz5KmXq1WHi0lAX1vKlSZ2msGzTLHzDNb1Hm1xFPpHqIRZFPcE1lnRsxU7YKhKAV6Az4aa4FWn4EleoF3HkZsV/rKrihiei5KRgNc3XQN+KrYnzydEAnbFcNl4gUaYguP6pSv+TUi8oKrjI/4j7SAVfEHpthwo1VeXEL/p9+EucIphGAsAKgdL1c95AhYsXlgO2/K2HGhcAKunyRpPPkuQ45sjJSHTHdTJvxnqHLjSIAENyKr0KPhVue75MMRpUcVfUBmJwixZa0Pism6RMIjErlVJM0Cg1Ma3vLxtx6HRb+kuELFvxIQ739RM4JSOZhsv2XLfZfD4d59YNTKLx ACADAir1@staff-215-053.wireless.adelaide.edu.au

## Kieren
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDsTZf0SzKG4KtIaoS9CKgsfbc80eW8lgs59sQaC7FFPK6gki53WJGvNgEXKRmoav4PLg8CyoQzHyx8cmBkiHsxx7qnZQsbQT9jz50P9gA65S8op1sAKuBG28qmzev47fCAxVhqwQI3r+ECouVwSDS6CjaJvBW57/uI9t/HxlFxlo5b5feZcW7FDG2372IuFhkAd1IBafrYLGDkp8b7kCn8okAmQXg7sUHPFZadXzli01E1YmwjgM4vbHF+9dB7sdzoS7RBF3S3MO9+o91xR1Uirf0KSmzc0+yJv3KZ6TU6BkufRnQ6O+YWG4JojfHSmELiGCZXn/kDH8nlnlLHk94V Kieren@staff-215-195.wireless.adelaide.edu.au





##### From Nathan's workshop
### To get credentials from nectar and source it directly to local machine
Download https://dashboard.rc.nectar.org.au/project/access_and_security/
-> Download OpenStack RC File
##Reset password on Nectar
https://dashboard.rc.nectar.org.au/settings/password/
New nectar password
N2Y4NmM1MjkxMjcwMWQ4
##Terminal
source pt-1128-openrc.sh

### Glance (to install new image on Nectar through cmd line)
##Terminal
sudo pip install python-glanceclient

## Get linux image to install
http://cloud-images.ubuntu.com/
/saucy
/current
saucy-server-cloudimg-amd64-disk1.img

glance
glance image-list

glance image-create --name="MyUbuntuSaucy" --is-public=false --container=bare --disk-format=qcow2 < ~/Desktop/saucy-server-cloudimg-amd64-disk1.img

# copy ID
glance image-show 41a0c97b-6892-4c89-b85d-3a562dcf81eb
glance image-list | grep "MyUbuntuSaucy"

### Swift (object storage)
sudo pip install python-swiftclient
swift post MyFirstContainer
swift list
swift upload MyFirstContainer TestFile.txt
swift list MyFirstContainer
swift download MyFirstContainer

### Nova (compute service to launch VM in cmd line)
sudo pip install python-novaclient
nova list
# to unmount VM
nova delete af402b43-18f3-471e-9d1c-04f719bf2546
# Available physical nodes
nova availability-zone-list
# Available security
nova secgroup-list
nova keypair-list
nova flavor-list
## To provision a VM
# to get ID of image to launch
glance image-list | grep Saucy
(or on the Nectar Dashboard)
nova boot --image 41a0c97b-6892-4c89-b85d-3a562dcf81eb --key-name Ju_218_cts --security-groups ssh --availability-zone melbourne --flavor m1.medium MySecondVM


### Manually generate 'hostname2ip.txt' (change "ACAD-QIIME" to relevant VM name prefix
nova list --name "^ACAD-QIIME-[0-9]+$" --status ACTIVE | perl -ne 'print "$1\t$2\n" if /('ACAD-QIIME-'\d+).+?(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})/' > hostname2ip.txt

### Manually generate NX session files
xargs -L 1 -a <(awk '{gsub(/[=,_]/, "-", $1); print " --host ", $2, " --output ", $1".nxs"}' < hostname2ip.txt) \
  perl ./nx_template2session_file.pl \
    --template "./template.nxs" \
    --username "acad_trainee" \
    --password "trainee"






### Crap
parallel-scp -t -1 -r --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./Wed_Pickrell /mnt/acad_trainee/Wed_Pickrell
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline mv /mnt/acad_trainee/Wed_Pickrell /mnt/acad_trainee/ACAD/Wed_Pickrell

parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline rm -r /mnt/acad_trainee/ACAD/Wed*

scp ./TestFile_1.txt acad_trainee@118.138.241.5:/mnt/acad_trainee
scp ./TestFile_1.txt acad_trainee@118.138.241.5:/mnt/acad_trainee/


activate.sh (on dropbox) to /mnt/ACAD/qiime/qiime_software/
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./activate.sh /
parallel-ssh -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline echo "Ju"

scp ./activate.sh acad_trainee@118.138.241.217:/mnt/ACAD/qiime/qiime_software/



parallel-ssh -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no --inline 'rm ~/acad-2013*'
parallel-scp -t -1 -r --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./additional_ipython_notebooks /mnt/acad_trainee/ACAD/Thu_Knight

parallel-scp -t -1 --hosts <(cut -f2 NONQIIME_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./Thu_Knight/illumina_overview_tutorial.ipynb /mnt/acad_trainee/ACAD/Thu_Knight

parallel-scp -t -1 -r --hosts <(cut -f2 New_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./Thu_NewSession/ /mnt/acad_trainee/ACAD/Thu_Knight

parallel-scp -t -1 --hosts <(cut -f2 New_hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./TestFile_1.txt /mnt/acad_trainee/
parallel-scp -t -1 --hosts <(cut -f2 hostname2ip.txt) --user acad_trainee --askpass -O UserKnownHostsFile=/dev/null -O StrictHostKeyChecking=no ./TestFile_1.txt /mnt/acad_trainee/


nova list --name "^ACAD-2013-[0-9]+$" --status ACTIVE | perl -ne 'print "$1\t$2\n" if /('ACAD-2013-'\d+).+?(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})/' > hostname2ip.txt
