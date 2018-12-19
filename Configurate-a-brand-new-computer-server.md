'''bash
[root@gateway .ssh]# ssh cu09
root@cu09's password:
Last login: Tue Dec 11 01:31:28 2018 from 11.11.11.200
[root@cu09 ~]# ^C
[root@cu09 ~]# logout
Connection to cu09 closed.

[root@gateway .ssh]# scp -r /root/.ssh cu09:/root/.ssh
root@cu09's password:
authorized_keys
known_hosts
id_dsa
id_dsa.pub

[root@gateway .ssh]# ssh cu09
root@cu09's password:
Last login: Tue Dec 11 01:31:43 2018 from 11.11.11.200

[root@cu09 .ssh]# logout
Connection to cu09 closed.
[root@gateway .ssh]# scp /root/.ssh/* cu09:/root/.ssh
root@cu09's password:
authorized_keys
id_dsa
id_dsa.pub
known_hosts
[root@gateway .ssh]# ssh cu09
Last login: Tue Dec 11 01:32:41 2018 from 11.11.11.200

[root@cu09 /]# service firewalld stop
firewalld: unrecognized service

[root@cu09 /]# service fail2ban stop
fail2ban: unrecognized service

[root@cu09 /]# service ntpd start
Starting ntpd:                                             [  OK  ]

[root@cu09 /]# systemctl
-bash: systemctl: command not found

[root@cu09 /]# chkconfig ntpd on
[root@cu09 /]# chkconfig
abrt-ccpp       0:off   1:off   2:off   3:on    4:off   5:on    6:off
abrtd           0:off   1:off   2:off   3:on    4:off   5:on    6:off
acpid           0:off   1:off   2:on    3:on    4:on    5:on    6:off
atd             0:off   1:off   2:off   3:on    4:on    5:on    6:off
auditd          0:off   1:off   2:on    3:on    4:on    5:on    6:off
autofs          0:off   1:off   2:off   3:on    4:on    5:on    6:off
blk-availability        0:off   1:on    2:on    3:on    4:on    5:on    6:off
certmonger      0:off   1:off   2:off   3:on    4:on    5:on    6:off
cgconfig        0:off   1:off   2:off   3:off   4:off   5:off   6:off
cgred           0:off   1:off   2:off   3:off   4:off   5:off   6:off
cpuspeed        0:off   1:on    2:on    3:on    4:on    5:on    6:off
crond           0:off   1:off   2:on    3:on    4:on    5:on    6:off
cups            0:off   1:off   2:on    3:on    4:on    5:on    6:off
haldaemon       0:off   1:off   2:off   3:on    4:on    5:on    6:off
ip6tables       0:off   1:off   2:on    3:on    4:on    5:on    6:off
iptables        0:off   1:off   2:on    3:on    4:on    5:on    6:off
irqbalance      0:off   1:off   2:off   3:on    4:on    5:on    6:off
kdump           0:off   1:off   2:off   3:on    4:on    5:on    6:off
lvm2-monitor    0:off   1:on    2:on    3:on    4:on    5:on    6:off
mcelogd         0:off   1:off   2:off   3:on    4:off   5:on    6:off
mdmonitor       0:off   1:off   2:on    3:on    4:on    5:on    6:off
messagebus      0:off   1:off   2:on    3:on    4:on    5:on    6:off
netconsole      0:off   1:off   2:off   3:off   4:off   5:off   6:off
netfs           0:off   1:off   2:off   3:on    4:on    5:on    6:off
network         0:off   1:off   2:on    3:on    4:on    5:on    6:off
nfs             0:off   1:off   2:off   3:off   4:off   5:off   6:off
nfslock         0:off   1:off   2:off   3:on    4:on    5:on    6:off
ntpd            0:off   1:off   2:on    3:on    4:on    5:on    6:off
ntpdate         0:off   1:off   2:off   3:off   4:off   5:off   6:off
numad           0:off   1:off   2:off   3:off   4:off   5:off   6:off
oddjobd         0:off   1:off   2:off   3:off   4:off   5:off   6:off
portreserve     0:off   1:off   2:on    3:on    4:on    5:on    6:off
postfix         0:off   1:off   2:on    3:on    4:on    5:on    6:off
psacct          0:off   1:off   2:off   3:off   4:off   5:off   6:off
quota_nld       0:off   1:off   2:off   3:off   4:off   5:off   6:off
rdisc           0:off   1:off   2:off   3:off   4:off   5:off   6:off
restorecond     0:off   1:off   2:off   3:off   4:off   5:off   6:off
rhnsd           0:off   1:off   2:on    3:on    4:on    5:on    6:off
rhsmcertd       0:off   1:off   2:off   3:on    4:on    5:on    6:off
rngd            0:off   1:off   2:off   3:off   4:off   5:off   6:off
rpcbind         0:off   1:off   2:on    3:on    4:on    5:on    6:off
rpcgssd         0:off   1:off   2:off   3:on    4:on    5:on    6:off
rpcsvcgssd      0:off   1:off   2:off   3:off   4:off   5:off   6:off
rsyslog         0:off   1:off   2:on    3:on    4:on    5:on    6:off
saslauthd       0:off   1:off   2:off   3:off   4:off   5:off   6:off
smartd          0:off   1:off   2:off   3:off   4:off   5:off   6:off
sshd            0:off   1:off   2:on    3:on    4:on    5:on    6:off
sssd            0:off   1:off   2:off   3:off   4:off   5:off   6:off
sysstat         0:off   1:on    2:on    3:on    4:on    5:on    6:off
udev-post       0:off   1:on    2:on    3:on    4:on    5:on    6:off
winbind         0:off   1:off   2:off   3:off   4:off   5:off   6:off
ypbind          0:off   1:off   2:off   3:off   4:off   5:off   6:off
[root@cu09 /]# chkconfig | grep ntpd
ntpd            0:off   1:off   2:on    3:on    4:on    5:on    6:off
ntpdate         0:off   1:off   2:off   3:off   4:off   5:off   6:off

[root@cu09 /]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
[root@cu09 /]# cat cu10:/etc/hosts /etc/hosts
cat: cu10:/etc/hosts: No such file or directory
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
[root@cu09 /]# scp cu10:/etc/hosts /etc/hosts
ssh: Could not resolve hostname cu10: Name or service not known
[root@cu09 /]# scp 10.10.10.10:/etc/hosts /etc/hosts
^C[root@cu09 /]# scp 10.^Cetc/hosts /etc/hosts
[root@cu09 /]# logout
Connection to cu09 closed.

[root@gateway .ssh]# ssh mu01
Last login: Fri Nov 30 11:07:24 2018 from gateway

[root@mu01 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
11.11.11.100    mu01
11.11.11.101    io01
11.11.11.200    gateway cluster2
11.11.11.1      cu01
11.11.11.2      cu02
11.11.11.3      cu03
11.11.11.4      cu04
11.11.11.5      cu05
11.11.11.6      cu06
11.11.11.7      cu07
11.11.11.8      cu08
11.11.11.9      cu09
11.11.11.10     cu10
11.11.11.11     cu11
11.11.11.12     cu12
11.11.11.13     cu13
11.11.11.14     cu14
11.11.11.15     cu15
11.11.11.16     cu16
11.11.11.17     cu17
11.11.11.18     cu18
11.11.11.19     cu19
11.11.11.20     cu20
11.11.11.21     cu21
11.11.11.22     cu22
11.11.11.23     cu23
11.11.11.24     cu24
11.11.11.25     cu25
11.11.11.26     cu26
11.11.11.27     cu27
11.11.11.28     cu28
11.11.11.29     cu29
11.11.11.30     cu30
11.11.11.31     cu31
11.11.11.32     cu32
11.11.11.33     cu33
11.11.11.34     cu34
11.11.11.35     cu35
11.11.11.36     cu36 fat01
11.11.11.37     cu37 fat02
11.11.11.38     cu38 fat03
11.11.11.39     cu39 fat04
11.11.11.40     cu40 fat05
11.11.11.41     cu41 fat06
11.11.11.42     cu42 fat07
11.11.11.43     cu43 fat08
11.11.11.44     cu44 fat09
10.10.10.100    ibmu01
10.10.10.101    ibio01
10.10.10.200    ibgateway
10.10.10.1      ibcu01
10.10.10.2      ibcu02
10.10.10.3      ibcu03
10.10.10.4      ibcu04
10.10.10.5      ibcu05
10.10.10.6      ibcu06
10.10.10.7      ibcu07
10.10.10.8      ibcu08
10.10.10.9      ibcu09
10.10.10.10     ibcu10
10.10.10.11     ibcu11
10.10.10.12     ibcu12
10.10.10.13     ibcu13
10.10.10.14     ibcu14
10.10.10.15     ibcu15
10.10.10.16     ibcu16
10.10.10.17     ibcu17
10.10.10.18     ibcu18
10.10.10.19     ibcu19
10.10.10.20     ibcu20
10.10.10.21     ibcu21
10.10.10.22     ibcu22
10.10.10.23     ibcu23
10.10.10.24     ibcu24
10.10.10.25     ibcu25
10.10.10.26     ibcu26
10.10.10.27     ibcu27
10.10.10.28     ibcu28
10.10.10.29     ibcu29
10.10.10.30     ibcu30
10.10.10.31     ibcu31
10.10.10.32     ibcu32
10.10.10.33     ibcu33
10.10.10.34     ibcu34
10.10.10.35     ibcu35
10.10.10.36     ibcu36 ibfat01
10.10.10.37     ibcu37 ibfat02
10.10.10.38     ibcu38 ibfat03
10.10.10.39     ibcu39 ibfat04
10.10.10.40     ibcu40 ibfat05
10.10.10.41     ibcu41 ibfat06
10.10.10.42     ibcu42 ibfat07
10.10.10.43     ibcu43 ibfat08
10.10.10.44     ibcu44 ibfat09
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

[root@cu09 ~]# logout
Connection to cu09 closed.
[root@mu01 ~]# su kftse
(vasp) [kftse@mu01 root]$ ssh cu09
kftse@cu09's password:

(vasp) [kftse@mu01 root]$ exit
[root@mu01 ~]# ssh cu09
Last login: Mon Dec 10 17:39:41 2018 from mu01

[root@cu09 ~]# scp cu01:/etc/ssh/sshd_config /etc/ssh/sshd_config
sshd_config

[root@cu09 ~]# service sshd restart
Stopping sshd:                                             [  OK  ]
Starting sshd:                                             [  OK  ]

[root@cu09 ~]# ssh cu01
Last login: Wed Nov  7 09:33:40 2018 from mu01
[root@cu01 ~]# ls /etc/yum.repos.d/
epel.repo  epel-testing.repo  nalimilan-julia-epel-7.repo  rhel-source.repo

[root@cu01 ~]# scp cu01:/etc/yum.repos.d/epel*.repo /etc/yum.repos.d/
epel.repo
epel-testing.repo
[root@cu01 ~]# scp cu01:/etc/yum.repos.d/nalim*.repo /etc/yum.repos.d/
nalimilan-julia-epel-7.repo
[root@cu01 ~]# yum stat
Loaded plugins: aliases, changelog, downloadonly, kabi, presto, product-id, refre
              : versionlock
This system is not registered to Red Hat Subscription Management. You can use sub
Loading support for Red Hat kernel ABI
No such command: stat. Please use /usr/bin/yum --help

[root@cu01 ~]# yum search pbs
Loaded plugins: aliases, changelog, downloadonly, kabi, presto, product-id, refre
              : versionlock
This system is not registered to Red Hat Subscription Management. You can use sub
Loading support for Red Hat kernel ABI
epel/metalink
epel
epel/primary
epel
nalimilan-julia
nalimilan-julia/primary_db
rhel-source
rhel-source/primary_db
================================================================= N/S Matched: pb
apbs-devel.i686 : Libraries and header files for the APBS package
apbs-devel.x86_64 : Libraries and header files for the APBS package
apbs-doc.x86_64 : Documentation for the APBS package
apbs-tools.x86_64 : utility programs that utilize the APBS package
globus-gram-job-manager-pbs.x86_64 : Grid Community Toolkit - PBS Job Manager Sup
globus-gram-job-manager-pbs-setup-poll.noarch : Grid Community Toolkit - PBS Job
globus-gram-job-manager-pbs-setup-seg.x86_64 : Grid Community Toolkit - PBS Job M
pbstop.x86_64 : Full-screen curses monitor for PBS
apbs.i686 : Adaptive Poisson Boltzmann Solver
apbs.x86_64 : Adaptive Poisson Boltzmann Solver
perl-PBS.x86_64 : Perl binding for the Portable Batch System client library

  Name and summary matches only, use "search all" for everything.
[root@cu01 ~]# yum search torque
Loaded plugins: aliases, changelog, downloadonly, kabi, presto, product-id, refre
              : versionlock
This system is not registered to Red Hat Subscription Management. You can use sub
Loading support for Red Hat kernel ABI
================================================================ N/S Matched: tor
pdsh-mod-torque.x86_64 : Provides support for running pdsh under Torque jobid
torque-client.x86_64 : Client part of TORQUE
torque-devel.i686 : Development tools for programs which will use the torque libr
torque-devel.x86_64 : Development tools for programs which will use the torque li
torque-docs.noarch : Documentation files for TORQUE
torque-gui.x86_64 : Graphical clients for TORQUE
torque-libs.i686 : Run-time libs for programs which will use the torque library
torque-libs.x86_64 : Run-time libs for programs which will use the torque library
torque-mom.x86_64 : Node execution daemon for TORQUE
torque-pam.i686 : PAM module for TORQUE MOM nodes
torque-pam.x86_64 : PAM module for TORQUE MOM nodes
torque-scheduler.x86_64 : Simple fifo scheduler for TORQUE
torque-server.x86_64 : The main part of TORQUE
torque.x86_64 : Tera-scale Open-source Resource and QUEue manager
torque-drmaa.i686 : Run time files for the drmaa interface
torque-drmaa.x86_64 : Run time files for the drmaa interface
torque-drmaa-devel.i686 : Development files for the drmaa interface.
torque-drmaa-devel.x86_64 : Development files for the drmaa interface.

  Name and summary matches only, use "search all" for everything.
[root@cu01 ~]# yum install torque-mom
Loaded plugins: aliases, changelog, downloadonly, kabi, presto, product-id, refre
              : versionlock
This system is not registered to Red Hat Subscription Management. You can use sub
Loading support for Red Hat kernel ABI
Setting up Install Process
Package torque-mom-4.2.10-9.el6.x86_64 already installed and latest version
Nothing to do
[root@cu01 ~]# service pbs_mom restart
Shutting down TORQUE Mom: shutdown request successful on localhost
                                                           [  OK  ]
Starting TORQUE Mom:                                       [  OK  ]
[root@cu01 ~]# nano /var/
account/      cvs/          ftp/          kerberos/     lock/         mpi-selecto
cache/        db/           games/        lib/          log/          named/
crash/        empty/        gdm/          local/        mail/         nis/

[root@cu01 ~]# scp cu01:/var/lib/torque/server_name /var/lib/torque/server_name
server_name
[root@cu01 ~]# scp cu01:/var/lib/torque/mom_priv/config /var/lib/torque/mom_priv/
config
[root@cu01 ~]# scp cu01:/var/lib/torque/mom_priv/mom.layout /var/lib/torque/mom_p
mom.layout
[root@cu01 ~]# ls
anaconda-ks.cfg  install.log  install.log.syslog  MLNX_OFED_LINUX-2.3-2.0.1-rhel6
[root@cu01 ~]# scp cu01:/var/lib/torque/se^Cer_name /var/lib/torque/server_name

[root@cu01 ~]# cd /var/lib/torque/
[root@cu01 torque]# ls
aux  checkpoint  mom_logs  mom_priv  pbs_environment  server_name  spool  undeliv
[root@cu01 torque]# cat server_name
localhost
[root@cu01 torque]# cd mom_priv/
[root@cu01 mom_priv]# ls
config  jobs  mom.layout  mom.lock
[root@cu01 mom_priv]# cat config
# Configuration for pbs_mom.
$pbsserver mu01

[root@cu01 mom_priv]# cat mom.layout
nodes=0,1

[root@cu01 mom_priv]# logout
Connection to cu01 closed.
[root@cu09 ~]# scp cu01:/etc/ /etc/yum
yum/         yum.conf     yum.repos.d/
[root@cu09 ~]# scp cu01:/etc/ /etc/yum.repos.d/r
redhat.repo       rhel-source.repo
[root@cu09 ~]# scp cu01:/etc/ /etc/yum.repos.d/r
redhat.repo       rhel-source.repo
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

[root@cu09 mom_priv]# ssh cu01
Last login: Mon Dec 10 17:42:18 2018 from cu09

[root@cu01 ~]# cat /etc/redhat-release
Red Hat Enterprise Linux Server release 6.5 (Santiago)

[root@cu01 ~]# logout
Connection to cu01 closed.

[root@cu09 mom_priv]# cat /etc/redhat-release
Red Hat Enterprise Linux Server release 6.5 (Santiago)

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
[root@cu09 /]# df
Filesystem                   1K-blocks    Used  Available Use% Mounted on
/dev/mapper/vg_cu09-lv_root   51606140 2813636   46171064   6% /
tmpfs                         66000656       0   66000656   0% /dev/shm
/dev/sda2                       495844   39124     431120   9% /boot
/dev/sda1                       204580     260     204320   1% /boot/efi
/dev/mapper/vg_cu09-lv_home 1866416580  200256 1771407852   1% /home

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
'''