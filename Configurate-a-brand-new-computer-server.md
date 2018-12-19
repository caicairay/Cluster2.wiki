```bash
[root@gateway .ssh]# ssh cu09
root@cu09's password:
Last login: Tue Dec 11 01:31:28 2018 from 11.11.11.200

[root@cu09 ~]# logout
Connection to cu09 closed.

[root@gateway .ssh]# scp -r /root/.ssh cu09:/root/.ssh
root@cu09's password:
authorized_keys
known_hosts
id_dsa
id_dsa.pub

[root@gateway .ssh]# scp /root/.ssh/* cu09:/root/.ssh
root@cu09's password:
authorized_keys
id_dsa
id_dsa.pub
known_hosts
[root@gateway .ssh]# ssh cu09
Last login: Tue Dec 11 01:32:41 2018 from 11.11.11.200

```

root ssh into cu09 do not need password

```bash
[root@cu09 /]# service firewalld stop
firewalld: unrecognized service
[root@cu09 /]# service fail2ban stop
fail2ban: unrecognized service
```
Try to stop firewall, but failed

```bash
[root@cu09 /]# service ntpd start
Starting ntpd:                                             [  OK  ]

[root@cu09 /]# chkconfig ntpd on
[root@cu09 /]# chkconfig | grep ntpd
ntpd            0:off   1:off   2:on    3:on    4:on    5:on    6:off
ntpdate         0:off   1:off   2:off   3:off   4:off   5:off   6:off
```
Start ntpd service to sync time

```bash 
[root@cu09 /]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

[root@cu09 /]# logout
Connection to cu09 closed.

[root@gateway .ssh]# ssh mu01
Last login: Fri Nov 30 11:07:24 2018 from gateway

[root@mu01 ~]# scp /etc/hosts cu09:/etc/hosts
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that the RSA host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
5f:2a:de:29:11:cb:2d:3f:62:da:35:fa:e7:74:d3:4b.
Please contact your system administrator.
Add correct host key in /root/.ssh/known_hosts to get rid of this message.
Offending key in /root/.ssh/known_hosts:10
RSA host key for cu09 has changed and you have requested strict checking.
Host key verification failed.
lost connection

[root@mu01 ~]# scp /etc/hosts cu09:/etc/hosts
The authenticity of host 'cu09 (11.11.11.9)' can't be established.
RSA key fingerprint is 5f:2a:de:29:11:cb:2d:3f:62:da:35:fa:e7:74:d3:4b.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'cu09,11.11.11.9' (RSA) to the list of known hosts.
hosts
[root@mu01 ~]# ssh cu09
Last login: Tue Dec 11 01:33:38 2018 from 11.11.11.200
[root@cu09 ~]# ping cu01
PING cu01 (11.11.11.1) 56(84) bytes of data.
64 bytes from cu01 (11.11.11.1): icmp_seq=1 ttl=64 time=0.850 ms
64 bytes from cu01 (11.11.11.1): icmp_seq=2 ttl=64 time=0.098 ms
64 bytes from cu01 (11.11.11.1): icmp_seq=3 ttl=64 time=0.106 ms
^C
--- cu01 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2270ms
rtt min/avg/max/mdev = 0.098/0.351/0.850/0.352 ms
```
cu09 recognize the local domain name now by copying /etc/hosts

```bash
[root@cu09 ~]# logout
Connection to cu09 closed.
[root@mu01 ~]# su kftse
(vasp) [kftse@mu01 root]$ ssh cu09
kftse@cu09's password:

(vasp) [kftse@mu01 root]$ exit
```
normal user still need password
```bash
[root@mu01 ~]# ssh cu09
Last login: Mon Dec 10 17:39:41 2018 from mu01

[root@cu09 ~]# scp cu01:/etc/ssh/sshd_config /etc/ssh/sshd_config
sshd_config

[root@cu09 ~]# service sshd restart
Stopping sshd:                                             [  OK  ]
Starting sshd:                                             [  OK  ]

[root@cu09 ~]# scp cu01:/etc/yum.repos.d/{e,n}* /etc/yum.repos.d/
epel.repo
epel-testing.repo
nalimilan-julia-epel-7.repo

[root@cu09 ~]# yum search torque
...
GPG key retrieval failed: [Errno 14] Could not open/read file:///etc/pki/rpm-gpg/

[root@cu09 ~]# scp cu01:/etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6 /etc/pki/rpm-gpg/
RPM-GPG-KEY-EPEL-6
[root@cu09 ~]# yum install torque-mom
...
Install       5 Package(s)

Total size: 605 k
Installed size: 1.4 M
Is this ok [y/N]: y
Downloading Packages:
warning: rpmts_HdrFromFdno: Header V3 RSA/SHA256 Signature, key ID 0608b895: NOKE
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6
Importing GPG key 0x0608B895:
 Userid: "EPEL (6) <epel@fedoraproject.org>"
 From  : /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6
Is this ok [y/N]: n

Didn't install any keys

[root@cu09 ~]# rm /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6
rm: remove regular file `/etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6'? y

[root@cu09 ~]# wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-
--2018-12-10 17:51:35--  http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-relea
Resolving dl.fedoraproject.org... 209.132.181.25, 209.132.181.24, 209.132.181.23
Connecting to dl.fedoraproject.org|209.132.181.25|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 14540 (14K) [application/x-rpm]
Saving to: “epel-release-6-8.noarch.rpm”

100%[============================================================================

2018-12-10 17:51:36 (79.7 KB/s) - “epel-release-6-8.noarch.rpm” saved [14540/1454

[root@cu09 ~]#  rpm -ivh epel-release-6-8.noarch.rpm
warning: epel-release-6-8.noarch.rpm: Header V3 RSA/SHA256 Signature, key ID 0608
Preparing...                ########################################### [100%]
   1:epel-release           ########################################### [100%]

[root@cu09 ~]# yum install torque-mom
...
Install       5 Package(s)

Total size: 605 k
Installed size: 1.4 M
Is this ok [y/N]: y
Downloading Packages:
warning: rpmts_HdrFromFdno: Header V3 RSA/SHA256 Signature, key ID 0608b895: NOKE
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6
Importing GPG key 0x0608B895:
 Userid : EPEL (6) <epel@fedoraproject.org>
 Package: epel-release-6-8.noarch (installed)
 From   : /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6
Is this ok [y/N]: y
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction
Warning: RPMDB altered outside of yum.
  Installing : munge-libs-0.5.10-1.el6.x86_64
  Installing : munge-0.5.10-1.el6.x86_64
  Installing : torque-libs-4.2.10-9.el6.x86_64
  Installing : torque-4.2.10-9.el6.x86_64
  Installing : torque-mom-4.2.10-9.el6.x86_64
  Verifying  : torque-mom-4.2.10-9.el6.x86_64
  Verifying  : torque-4.2.10-9.el6.x86_64
  Verifying  : torque-libs-4.2.10-9.el6.x86_64
  Verifying  : munge-libs-0.5.10-1.el6.x86_64
  Verifying  : munge-0.5.10-1.el6.x86_64

Installed:
  torque-mom.x86_64 0:4.2.10-9.el6

Dependency Installed:
  munge.x86_64 0:0.5.10-1.el6       munge-libs.x86_64 0:0.5.10-1.el6       torque

Complete!

[root@cu09 ~]# cd /var/lib/torque/
[root@cu09 torque]# cd mom_priv/
[root@cu09 mom_priv]# service pbs_mom start
Starting TORQUE Mom: pbs_mom: LOG_ERROR::No such file or directory (2) in read_lav/mom.layout

pbs_mom: LOG_ERROR::setup_nodeboards, Could not read layout file!

                                                           [FAILED]

[root@cu09 mom_priv]# scp cu01:/var/lib/torque/mom_priv/config ./
config
[root@cu09 mom_priv]# scp cu01:/var/lib/torque/mom_priv/mom.layout ./
mom.layout

[root@cu09 mom_priv]# service pbs_mom start
Starting TORQUE Mom:                                       [  OK  ]
[root@cu09 mom_priv]# chkconfig pbs_mom on

[root@cu09 mom_priv]# chkconfig | grep pbs_mom
pbs_mom         0:off   1:off   2:on    3:on    4:on    5:on    6:off
```
Install pbs_mom

```bash
[root@cu09 mom_priv]# scp cu01:/root/MLNX*.gz ~/
MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64.gz
[root@cu09 mom_priv]# cd ~

[root@cu09 ~]# tar zxf MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64.gz
[root@cu09 ~]# cd MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64

[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# tar zxf MLNX_OFED_LINUX-2.3

[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ./mlnx_create_yum_repo.sh
...
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ./mlnxofedinstall
Logs dir: /tmp/MLNX_OFED_LINUX-2.3-2.0.1.5759.logs
Error: One or more required packages for installing MLNX_OFED are missing.
Please install the missing packages using your Linux distribution Package Managem
Run:
yum install tcl gcc-gfortran tk
```
Failed to install infiniband software

```bash
[root@cu09 ~]# cd /etc/
[root@cu09 etc]# cat fstab

#
# /etc/fstab
# Created by anaconda on Mon Dec  3 19:21:28 2018
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
/dev/mapper/vg_cu09-lv_root /                       ext4    defaults        1 1
UUID=07d4a6aa-90af-423e-8bc3-37b96cfd8836 /boot                   ext4    default
UUID=025E-A2DB          /boot/efi               vfat    umask=0077,shortname=winn
/dev/mapper/vg_cu09-lv_home /home                   ext4    defaults        1 2
/dev/mapper/vg_cu09-lv_swap swap                    swap    defaults        0 0
tmpfs                   /dev/shm                tmpfs   defaults        0 0
devpts                  /dev/pts                devpts  gid=5,mode=620  0 0
sysfs                   /sys                    sysfs   defaults        0 0
proc                    /proc                   proc    defaults        0 0
[root@cu09 etc]# ssh cu01 cat /etc/fstab

#
# /etc/fstab
# Created by anaconda on Mon Jun  1 17:25:05 2015
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
UUID=5d24732e-df35-46e6-8570-1408d34b25f7 /                       ext4    default
UUID=11b71997-e95c-4195-be5f-35a01c6e2ce8 /boot                   ext4    default
UUID=662fec13-fcdb-4dd0-8f49-44b625e7d12a swap                    swap    default
tmpfs                   /dev/shm                tmpfs   defaults        0 0
devpts                  /dev/pts                devpts  gid=5,mode=620  0 0
sysfs                   /sys                    sysfs   defaults        0 0
proc                    /proc                   proc    defaults        0 0
mu01:/opt /opt nfs defaults 0 0
io01:/public /home nfs defaults 0 0
[root@cu09 etc]# nano /etc/fstab

[root@cu09 /]# service nfs restart
Shutting down NFS daemon:                                  [FAILED]
Shutting down NFS mountd:                                  [FAILED]
Shutting down NFS quotas:                                  [FAILED]
Shutting down RPC idmapd:                                  [FAILED]
Starting NFS services:                                     [  OK  ]
Starting NFS quotas:                                       [  OK  ]
Starting NFS mountd:                                       [  OK  ]
Starting NFS daemon:                                       [  OK  ]
Starting RPC idmapd:                                       [  OK  ]
[root@cu09 /]# df
Filesystem                   1K-blocks    Used  Available Use% Mounted on
/dev/mapper/vg_cu09-lv_root   51606140 2813636   46171064   6% /
tmpfs                         66000656       0   66000656   0% /dev/shm
/dev/sda2                       495844   39124     431120   9% /boot
/dev/sda1                       204580     260     204320   1% /boot/efi
/dev/mapper/vg_cu09-lv_home 1866416580  200256 1771407852   1% /home
[root@cu09 /]# service nfs restart
Shutting down NFS daemon:                                  [  OK  ]
Shutting down NFS mountd:                                  [  OK  ]
Shutting down NFS quotas:                                  [  OK  ]
Shutting down RPC idmapd:                                  [  OK  ]
Starting NFS services:                                     [  OK  ]
Starting NFS quotas:                                       [  OK  ]
Starting NFS mountd:                                       [  OK  ]
Starting NFS daemon:                                       [  OK  ]
Starting RPC idmapd:                                       [  OK  ]
[root@cu09 /]# service nfs reload
[root@cu09 /]# service nfs restart
Shutting down NFS daemon:                                  [  OK  ]
Shutting down NFS mountd:                                  [  OK  ]
Shutting down NFS quotas:                                  [  OK  ]
Shutting down RPC idmapd:                                  [  OK  ]
Starting NFS services:                                     [  OK  ]
Starting NFS quotas:                                       [  OK  ]
Starting NFS mountd:                                       [  OK  ]
Starting NFS daemon:                                       [  OK  ]
Starting RPC idmapd:                                       [  OK  ]
[root@cu09 /]# df
Filesystem                   1K-blocks    Used  Available Use% Mounted on
/dev/mapper/vg_cu09-lv_root   51606140 2813636   46171064   6% /
tmpfs                         66000656       0   66000656   0% /dev/shm
/dev/sda2                       495844   39124     431120   9% /boot
/dev/sda1                       204580     260     204320   1% /boot/efi
/dev/mapper/vg_cu09-lv_home 1866416580  200256 1771407852   1% /home
[root@cu09 /]# reboot
...
The system is going down for reboot NOW!

[root@mu01 ~]# ssh cu09
Last login: Mon Dec 10 17:40:30 2018 from mu01
[root@cu09 ~]# df
Filesystem                    1K-blocks        Used   Available Use% Mounted on
/dev/mapper/vg_cu09-lv_root    51606140     2811696    46173004   6% /
tmpfs                          66000656           0    66000656   0% /dev/shm
/dev/sda2                        495844       39124      431120   9% /boot
/dev/sda1                        204580         260      204320   1% /boot/efi
/dev/mapper/vg_cu09-lv_home 85940250624 74418948096 11521302528  87% /home
mu01:/opt                     222819328    93529088   117971968  45% /opt
io01:/public                85940250624 74418948096 11521302528  87% /home
```
setup nfs

```bash
[root@cu09 ~]# yum install ypbind rpcbind
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.
Setting up Install Process
Nothing to do

[root@cu09 ~]# ssh cu01 ypdomainname
TS10K

[root@cu09 ~]# ypdomainname TS10K
[root@cu09 ~]# ssh cu01 cat /etc/sysconfig/network
HOSTNAME=localhost.localdomain
NETWORKING=yes
NISDOMAIN=TS10K
[root@cu09 ~]# cat /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=cu09

[root@cu09 ~]# scp cu01:/etc/sysconfig/network /etc/sysconfig/network
network                                        100%   62     0.1KB/s   00:00
[root@cu09 ~]# service network restart
...

[root@cu09 ~]# authconfig --enablenis --nisdomain=TS10K --nisserver=mu01 --update
Starting rpcbind:                                          [  OK  ]
Starting NIS service:                                      [  OK  ]
Binding NIS service:                                       [  OK  ]
[root@cu09 ~]# authconfig --enablenis --nisdomain=TS10K --nisserver=mu01 --update
[root@cu09 ~]# chkconfig rpcbind on
[root@cu09 ~]# chkconfig ypbind on

[root@cu09 ~]# ypwhich
mu01
```
setup NIS