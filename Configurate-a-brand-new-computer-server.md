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

[root@cu09 ~]# ls
anaconda-ks.cfg  install.log  install.log.syslog

[root@cu09 /]# service firewalld stop
firewalld: unrecognized service
[root@cu09 /]# ^C
[root@cu09 /]# service fail2ban stop
fail2ban: unrecognized service
[root@cu09 /]# service ntpd start
Starting ntpd:                                             [  OK  ]
[root@cu09 /]# service enable^C
[root@cu09 /]# systemctl
-bash: systemctl: command not found
[root@cu09 /]# ^C
[root@cu09 /]# serv^C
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
[root@cu09 /]# ssh io
ssh: Could not resolve hostname io: No address associated with hostname
[root@cu09 /]# ssh io01
ssh: Could not resolve hostname io01: Name or service not known
[root@cu09 /]# ssh io01^C
[root@cu09 /]# ssh io01
ssh: Could not resolve hostname io01: Name or service not known
[root@cu09 /]# ssh cu01
ssh: Could not resolve hostname cu01: Name or service not known
[root@cu09 /]# cat ^C
[root@cu09 /]# pingf go^C
[root@cu09 /]# ping google.com
PING google.com (172.217.163.238) 56(84) bytes of data.
64 bytes from hkg12s18-in-f14.1e100.net (172.217.163.238): icmp_seq=1 ttl=57 time
^C
--- google.com ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 780ms
rtt min/avg/max/mdev = 3.061/3.061/3.061/0.000 ms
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
[root@gateway .ssh]# cat /etc/hosts^C
[root@gateway .ssh]# ls
authorized_keys  id_dsa  id_dsa.pub  known_hosts
[root@gateway .ssh]# sc^C
[root@gateway .ssh]# ssh mu01
Last login: Fri Nov 30 11:07:24 2018 from gateway
===============================================================

        __________ ______________________ _____
        \______   \\_   _____/\__    ___//  _  \
         |    |  _/ |    __)_   |    |  /  /_\  \
         |    |   \ |        \  |    | /    |    \
         |______  //_______  /  |____| \____|__  /
                \/         \/                  \/

Tutorial, guides, documentation, problem report, feature request

> https://github.com/kftsehk/phy-clusters

(Publicly accessible during evaluation period)

Please leave a star/watch to let me know you are here =)
For improvements and suggestions, email: kftse@phy.cuhk.edu.hk

===============================================================

Note: Intel compiler and MPI ("intel_parallel_studio_xe_2015")
can be loaded using module

> https://github.com/kftsehk/phy-clusters/wiki/Environment-modules

===============================================================

Other things you can't find, email admins
  Computing officer:
  - M. W. Chan (mwchan@phy.cuhk.edu.hk)
  Postgraduates:
  - K. F. Tse (kftse@phy.cuhk.edu.hk)
  - Z. Cao (zcao@phy.cuhk.edu.hk)
  - C. H. Tse (chtse@phy.cuhk.edu.hk)

Reservation Schedule

HBLi Group      Every Sunday 0:0 - Monday 23:59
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
[root@mu01 ~]# vim /root/.ssh/known_hosts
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
[root@cu09 ~]# df
Filesystem                   1K-blocks    Used  Available Use% Mounted on
/dev/mapper/vg_cu09-lv_root   51606140 2487364   46497336   6% /
tmpfs                         66000656       0   66000656   0% /dev/shm
/dev/sda2                       495844   39124     431120   9% /boot
/dev/sda1                       204580     260     204320   1% /boot/efi
/dev/mapper/vg_cu09-lv_home 1866416580  200256 1771407852   1% /home
[root@cu09 ~]# ^C
[root@cu09 ~]# logout
Connection to cu09 closed.
[root@mu01 ~]# su kftse
(vasp) [kftse@mu01 root]$ ssh cu09
kftse@cu09's password:

(vasp) [kftse@mu01 root]$ ^C
(vasp) [kftse@mu01 root]$ exit
[root@mu01 ~]# ssh cu09
Last login: Mon Dec 10 17:39:41 2018 from mu01
[root@cu09 ~]# su kftse
su: user kftse does not exist
[root@cu09 ~]# scp cu01:/etc/ssh/sshd_config /etc/ssh/sshd_config
sshd_config
[root@cu09 ~]# service ssh restart
ssh: unrecognized service
[root@cu09 ~]# service sshd restart
Stopping sshd:                                             [  OK  ]
Starting sshd:                                             [  OK  ]
[root@cu09 ~]# ks ^C
[root@cu09 ~]# ls /etc/
Display all 232 possibilities? (y or n)
[root@cu09 ~]# ls /etc/yum
yum/         yum.conf     yum.repos.d/
[root@cu09 ~]# ls /etc/yum/
pluginconf.d/        protected.d/         vars/                version-groups.con
[root@cu09 ~]# ls /etc/yum
yum/         yum.conf     yum.repos.d/
[root@cu09 ~]# ls /etc/yum.
yum.conf     yum.repos.d/
[root@cu09 ~]# ls /etc/yum.
yum.conf     yum.repos.d/
[root@cu09 ~]# ls /etc/yum.repos.d/r
redhat.repo       rhel-source.repo
[root@cu09 ~]# ls /etc/yum.repos.d/r
redhat.repo       rhel-source.repo
[root@cu09 ~]# ls /etc/yum.repos.d/^C
[root@cu09 ~]# ssh cu01
Last login: Wed Nov  7 09:33:40 2018 from mu01
[root@cu01 ~]# ls /etc/yum.repos.d/
epel.repo  epel-testing.repo  nalimilan-julia-epel-7.repo  rhel-source.repo
[root@cu01 ~]# ^C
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
[root@cu01 ~]# yum ^C
[root@cu01 ~]# yum up^C
[root@cu01 ~]# yum
Loaded plugins: aliases, changelog, downloadonly, kabi, presto, product-id, refre
              : versionlock
This system is not registered to Red Hat Subscription Management. You can use sub
Loading support for Red Hat kernel ABI
You need to give some command
Usage: yum [options] COMMAND

List of Commands:

alias          Adds or lists aliases
changelog      Display changelog data, since a specified time, on a group of pack
check          Check for problems in the rpmdb
check-update   Check for available package updates
clean          Remove cached data
deplist        List a package's dependencies
distribution-synchronization Synchronize installed packages to the latest availab
downgrade      downgrade a package
erase          Remove a package or packages from your system
groupinfo      Display details about a package group
groupinstall   Install the packages in a group on your system
grouplist      List available package groups
groupremove    Remove the packages in a group from your system
help           Display a helpful usage message
history        Display, or use, the transaction history
info           Display details about a package or group of packages
install        Install a package or packages on your system
list           List a package or groups of packages
load-transaction load a saved transaction from filename
makecache      Generate the metadata cache
provides       Find what package provides the given value
reinstall      reinstall a package
repolist       Display the configured software repositories
resolvedep     Determine which package provides the given dependency
search         Search package details for the given string
shell          Run an interactive yum shell
update         Update a package or packages on your system
update-minimal Works like update, but goes to the 'newest' package match which fi
updateinfo     Acts on repository update information
upgrade        Update packages taking obsoletes into account
verify-all     Verify packages and display data on bad verifications
verify-multilib Verify packages and display data on bad verifications
verify-rpm     Verify packages and display data on bad verifications
version        Display a version for the machine and/or available repos.
versionlock    Control package version locks.


Options:
  -h, --help            show this help message and exit
  -t, --tolerant        be tolerant of errors
  -C, --cacheonly       run entirely from system cache, don't update cache
  -c [config file], --config=[config file]
                        config file location
  -R [minutes], --randomwait=[minutes]
                        maximum command wait time
  -d [debug level], --debuglevel=[debug level]
                        debugging output level
  --showduplicates      show duplicates, in repos, in list/search commands
  -e [error level], --errorlevel=[error level]
                        error output level
  --rpmverbosity=[debug level name]
                        debugging output level for rpm
  -q, --quiet           quiet operation
  -v, --verbose         verbose operation
  -y, --assumeyes       answer yes for all questions
  --version             show Yum version and exit
  --installroot=[path]  set install root
  --enablerepo=[repo]   enable one or more repositories (wildcards allowed)
  --disablerepo=[repo]  disable one or more repositories (wildcards allowed)
  -x [package], --exclude=[package]
                        exclude package(s) by name or glob
  --disableexcludes=[repo]
                        disable exclude from main, for a repo or for
                        everything
  --obsoletes           enable obsoletes processing during updates
  --noplugins           disable Yum plugins
  --nogpgcheck          disable gpg signature checking
  --disableplugin=[plugin]
                        disable plugins by name
  --enableplugin=[plugin]
                        enable plugins by name
  --skip-broken         skip packages with depsolving problems
  --color=COLOR         control whether color is used
  --releasever=RELEASEVER
                        set value of $releasever in yum config and repo files
  --setopt=SETOPTS      set arbitrary config and repo options
  --disablepresto       disable Presto plugin and don't download any deltarpms

  Plugin Options:
    --changelog         Show changelog delta of updated packages
    --downloadonly      don't update, just download
    --downloaddir=DLDIR
                        specifies an alternate directory to store packages
    --security          Include security relevant packages
    --bugfixes          Include bugfix relevant packages
    --cve=CVE           Include packages needed to fix the given CVE
    --bz=BZ             Include packages needed to fix the given BZ
    --sec-severity=SEVERITY
                        Include security relevant packages, of this severity
    --advisory=ADVISORY
                        Include packages needed to fix the given advisory
    --tmprepo=[url]     enable one or more repositories from URLs
    --tmprepo-keep-created
                        keep created direcotry based tmp. repos.
    --verify-filenames=VERIFY_FILENAMES
                        Only verify files matching this
    --verify-configuration-files=VERIFY_CONFIGURATION_FILES
                        Verify files tagged as configuration files
[root@cu01 ~]# ^C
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
[root@cu01 ~]# nano /var/lib/torque/
aux/             checkpoint/      mom_logs/        mom_priv/        pbs_environme
[root@cu01 ~]# nano /var/lib/torque/
aux/             checkpoint/      mom_logs/        mom_priv/        pbs_environme
[root@cu01 ~]# nano /var/lib/torque/server_name
[root@cu01 ~]# nano /var/lib/torque/
aux/             checkpoint/      mom_logs/        mom_priv/        pbs_environme
[root@cu01 ~]# nano /var/lib/torque/mom_priv/
config      jobs/       mom.layout  mom.lock
[root@cu01 ~]# nano /var/lib/torque/mom_priv/config
[root@cu01 ~]# nano /var/lib/torque/mom_priv/
config      jobs/       mom.layout  mom.lock
[root@cu01 ~]# nano /var/lib/torque/mom_priv/mom.layout
[root@cu01 ~]# scp cu01:/var/lib/torque/server_name /var/lib/torque/server_name
server_name
[root@cu01 ~]# scp cu01:/var/lib/torque/mom_priv/config /var/lib/torque/mom_priv/
config
[root@cu01 ~]# scp cu01:/var/lib/torque/mom_priv/mom.layout /var/lib/torque/mom_p
mom.layout
[root@cu01 ~]# ls
anaconda-ks.cfg  install.log  install.log.syslog  MLNX_OFED_LINUX-2.3-2.0.1-rhel6
[root@cu01 ~]# scp cu01:/var/lib/torque/se^Cer_name /var/lib/torque/server_name
[root@cu01 ~]# ^C
[root@cu01 ~]# ls
anaconda-ks.cfg  install.log  install.log.syslog  MLNX_OFED_LINUX-2.3-2.0.1-rhel6
[root@cu01 ~]# cd /var/lib/
aide/             DeviceKit-power/  htdig/            logrotate.status  opencrypt
alternatives/     dhclient/         imap/             mailman/          openhpi/
amanda/           dhcpd/            ipa/              misc/             PackageKi
arpwatch/         dirsrv/           ipa-client/       mlocate/          Pegasus/
authconfig/       dnsmasq/          iptraf/           mrtg/             pgsql/
bluetooth/        dovecot/          iscsi/            munge/            php/
cas/              fprint/           isns/             mysql/            plymouth/
certmonger/       games/            ldap/             net-snmp/         polkit-1/
cs/               gdm/              libuuid/          NetworkManager/   postfix/
dav/              hp/               libvirt/          nfs/              prelink/
dbus/             hsqldb/           lldpad/           ntp/              pulse/
[root@cu01 ~]# cd /var/lib/torque/
aux/             checkpoint/      mom_logs/        mom_priv/        pbs_environme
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
[root@cu01 mom_priv]# ^C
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
[root@cu09 ~]# yum search t^C
[root@cu09 ~]# yum search torque
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
epel/metalink
epel
epel/primary
epel
nalimilan-julia
nalimilan-julia/primary_db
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
[root@cu09 ~]# yum install torque-mom
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
Setting up Install Process
Resolving Dependencies
--> Running transaction check
---> Package torque-mom.x86_64 0:4.2.10-9.el6 will be installed
--> Processing Dependency: torque-libs = 4.2.10-9.el6 for package: torque-mom-4.2
--> Processing Dependency: munge for package: torque-mom-4.2.10-9.el6.x86_64
--> Processing Dependency: libtorque.so.2()(64bit) for package: torque-mom-4.2.10
--> Processing Dependency: libmunge.so.2()(64bit) for package: torque-mom-4.2.10-
--> Running transaction check
---> Package munge.x86_64 0:0.5.10-1.el6 will be installed
---> Package munge-libs.x86_64 0:0.5.10-1.el6 will be installed
---> Package torque-libs.x86_64 0:4.2.10-9.el6 will be installed
--> Processing Dependency: torque = 4.2.10-9.el6 for package: torque-libs-4.2.10-
--> Running transaction check
---> Package torque.x86_64 0:4.2.10-9.el6 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=================================================================================
 Package                               Arch                             Version
=================================================================================
Installing:
 torque-mom                            x86_64                           4.2.10-9.
Installing for dependencies:
 munge                                 x86_64                           0.5.10-1.
 munge-libs                            x86_64                           0.5.10-1.
 torque                                x86_64                           4.2.10-9.
 torque-libs                           x86_64                           4.2.10-9.

Transaction Summary
=================================================================================
Install       5 Package(s)

Total download size: 605 k
Installed size: 1.4 M
Is this ok [y/N]: y
Downloading Packages:
(1/5): munge-0.5.10-1.el6.x86_64.rpm
(2/5): munge-libs-0.5.10-1.el6.x86_64.rpm
(3/5): torque-4.2.10-9.el6.x86_64.rpm
(4/5): torque-libs-4.2.10-9.el6.x86_64.rpm
(5/5): torque-mom-4.2.10-9.el6.x86_64.rpm
---------------------------------------------------------------------------------
Total
warning: rpmts_HdrFromFdno: Header V3 RSA/SHA256 Signature, key ID 0608b895: NOKE
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6


GPG key retrieval failed: [Errno 14] Could not open/read file:///etc/pki/rpm-gpg/
[root@cu09 ~]# yum install torque-mom
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
Setting up Install Process
Resolving Dependencies
--> Running transaction check
---> Package torque-mom.x86_64 0:4.2.10-9.el6 will be installed
--> Processing Dependency: torque-libs = 4.2.10-9.el6 for package: torque-mom-4.2
--> Processing Dependency: munge for package: torque-mom-4.2.10-9.el6.x86_64
--> Processing Dependency: libtorque.so.2()(64bit) for package: torque-mom-4.2.10
--> Processing Dependency: libmunge.so.2()(64bit) for package: torque-mom-4.2.10-
--> Running transaction check
---> Package munge.x86_64 0:0.5.10-1.el6 will be installed
---> Package munge-libs.x86_64 0:0.5.10-1.el6 will be installed
---> Package torque-libs.x86_64 0:4.2.10-9.el6 will be installed
--> Processing Dependency: torque = 4.2.10-9.el6 for package: torque-libs-4.2.10-
--> Running transaction check
---> Package torque.x86_64 0:4.2.10-9.el6 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=================================================================================
 Package                               Arch                             Version
=================================================================================
Installing:
 torque-mom                            x86_64                           4.2.10-9.
Installing for dependencies:
 munge                                 x86_64                           0.5.10-1.
 munge-libs                            x86_64                           0.5.10-1.
 torque                                x86_64                           4.2.10-9.
 torque-libs                           x86_64                           4.2.10-9.

Transaction Summary
=================================================================================
Install       5 Package(s)

Total size: 605 k
Installed size: 1.4 M
Is this ok [y/N]: y
Downloading Packages:
warning: rpmts_HdrFromFdno: Header V3 RSA/SHA256 Signature, key ID 0608b895: NOKE
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6


GPG key retrieval failed: [Errno 14] Could not open/read file:///etc/pki/rpm-gpg/
[root@cu09 ~]# scp cu01:/etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6 /etc/pki/rpm-gpg/
RPM-GPG-KEY-EPEL-6
[root@cu09 ~]# yum install torque-mom
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
Setting up Install Process
Resolving Dependencies
--> Running transaction check
---> Package torque-mom.x86_64 0:4.2.10-9.el6 will be installed
--> Processing Dependency: torque-libs = 4.2.10-9.el6 for package: torque-mom-4.2
--> Processing Dependency: munge for package: torque-mom-4.2.10-9.el6.x86_64
--> Processing Dependency: libtorque.so.2()(64bit) for package: torque-mom-4.2.10
--> Processing Dependency: libmunge.so.2()(64bit) for package: torque-mom-4.2.10-
--> Running transaction check
---> Package munge.x86_64 0:0.5.10-1.el6 will be installed
---> Package munge-libs.x86_64 0:0.5.10-1.el6 will be installed
---> Package torque-libs.x86_64 0:4.2.10-9.el6 will be installed
--> Processing Dependency: torque = 4.2.10-9.el6 for package: torque-libs-4.2.10-
--> Running transaction check
---> Package torque.x86_64 0:4.2.10-9.el6 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=================================================================================
 Package                               Arch                             Version
=================================================================================
Installing:
 torque-mom                            x86_64                           4.2.10-9.
Installing for dependencies:
 munge                                 x86_64                           0.5.10-1.
 munge-libs                            x86_64                           0.5.10-1.
 torque                                x86_64                           4.2.10-9.
 torque-libs                           x86_64                           4.2.10-9.

Transaction Summary
=================================================================================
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
[root@cu09 ~]# ls
anaconda-ks.cfg  install.log  install.log.syslog
[root@cu09 ~]# rm /etc/pki/
CA/          ca-trust/    entitlement/ java/        nssdb/       product/     rpm
[root@cu09 ~]# rm /etc/pki/rpm-gpg/RPM-GPG-KEY-
RPM-GPG-KEY-EPEL-6                 RPM-GPG-KEY-redhat-legacy-former   RPM-GPG-KEY
RPM-GPG-KEY-redhat-beta            RPM-GPG-KEY-redhat-legacy-release  RPM-GPG-KEY
[root@cu09 ~]# rm /etc/pki/rpm-gpg/RPM-GPG-KEY-
RPM-GPG-KEY-EPEL-6                 RPM-GPG-KEY-redhat-legacy-former   RPM-GPG-KEY
RPM-GPG-KEY-redhat-beta            RPM-GPG-KEY-redhat-legacy-release  RPM-GPG-KEY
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
[root@cu09 ~]# ^C
[root@cu09 ~]# ls
anaconda-ks.cfg  epel-release-6-8.noarch.rpm  install.log  install.log.syslog
[root@cu09 ~]# yum install torque-mom
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
Setting up Install Process
Resolving Dependencies
--> Running transaction check
---> Package torque-mom.x86_64 0:4.2.10-9.el6 will be installed
--> Processing Dependency: torque-libs = 4.2.10-9.el6 for package: torque-mom-4.2
--> Processing Dependency: munge for package: torque-mom-4.2.10-9.el6.x86_64
--> Processing Dependency: libtorque.so.2()(64bit) for package: torque-mom-4.2.10
--> Processing Dependency: libmunge.so.2()(64bit) for package: torque-mom-4.2.10-
--> Running transaction check
---> Package munge.x86_64 0:0.5.10-1.el6 will be installed
---> Package munge-libs.x86_64 0:0.5.10-1.el6 will be installed
---> Package torque-libs.x86_64 0:4.2.10-9.el6 will be installed
--> Processing Dependency: torque = 4.2.10-9.el6 for package: torque-libs-4.2.10-
--> Running transaction check
---> Package torque.x86_64 0:4.2.10-9.el6 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

=================================================================================
 Package                               Arch                             Version
=================================================================================
Installing:
 torque-mom                            x86_64                           4.2.10-9.
Installing for dependencies:
 munge                                 x86_64                           0.5.10-1.
 munge-libs                            x86_64                           0.5.10-1.
 torque                                x86_64                           4.2.10-9.
 torque-libs                           x86_64                           4.2.10-9.

Transaction Summary
=================================================================================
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
[root@cu09 ~]# yum install torque-mom
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
Setting up Install Process
Package torque-mom-4.2.10-9.el6.x86_64 already installed and latest version
Nothing to do
[root@cu09 ~]# ^C
[root@cu09 ~]# cd /var/
account/  crash/    db/       games/    local/    log/      nis/      preserve/ s
cache/    cvs/      empty/    lib/      lock/     mail/     opt/      run/      t
[root@cu09 ~]# cd /var/lib/
alternatives/     dbus/             ipa-client/       munge/            polkit-1/
authconfig/       dhclient/         logrotate.status  nfs/              postfix/
cas/              fprint/           misc/             ntp/              prelink/
certmonger/       games/            mlocate/          plymouth/         random-se
[root@cu09 ~]# cd /var/lib/torque/
aux/             checkpoint/      mom_logs/        mom_priv/        pbs_environme
[root@cu09 ~]# cd /var/lib/torque/
[root@cu09 torque]# ls
aux  checkpoint  mom_logs  mom_priv  pbs_environment  server_name  spool  undeliv
[root@cu09 torque]# cd mom_priv/
[root@cu09 mom_priv]# ls
config  jobs
[root@cu09 mom_priv]# scp cu01^C
[root@cu09 mom_priv]# service pbs_mom start
Starting TORQUE Mom: pbs_mom: LOG_ERROR::No such file or directory (2) in read_lav/mom.layout

pbs_mom: LOG_ERROR::setup_nodeboards, Could not read layout file!

                                                           [FAILED]
[root@cu09 mom_priv]# service pbs_mom start^C
[root@cu09 mom_priv]# scp cu01:/var/lib/
alternatives/     dbus/             ipa-client/       munge/            polkit-1/
authconfig/       dhclient/         logrotate.status  nfs/              postfix/
cas/              fprint/           misc/             ntp/              prelink/
certmonger/       games/            mlocate/          plymouth/         random-se
[root@cu09 mom_priv]# scp cu01:/var/lib/
alternatives/     dbus/             ipa-client/       munge/            polkit-1/
authconfig/       dhclient/         logrotate.status  nfs/              postfix/
cas/              fprint/           misc/             ntp/              prelink/
certmonger/       games/            mlocate/          plymouth/         random-se
[root@cu09 mom_priv]# scp cu01:/var/lib/torque/
aux/             checkpoint/      mom_logs/        mom_priv/        pbs_environme
[root@cu09 mom_priv]# scp cu01:/var/lib/torque/mom_priv/
config    jobs/     mom.lock
[root@cu09 mom_priv]# scp cu01:/var/lib/torque/mom_priv/config ./
config
[root@cu09 mom_priv]# scp cu01:/var/lib/torque/mom_priv/mom.layout ./
mom.layout
[root@cu09 mom_priv]# ls
config  jobs  mom.layout  mom.lock
[root@cu09 mom_priv]# service pbs_mom start
Starting TORQUE Mom:                                       [  OK  ]
[root@cu09 mom_priv]# chkconfig pbs_mom on
[root@cu09 mom_priv]# service pbs_mom start^C
[root@cu09 mom_priv]# chkconfig | grep pbs_mom
pbs_mom         0:off   1:off   2:on    3:on    4:on    5:on    6:off
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ^C
[root@cu09 mom_priv]# ssh cu01
Last login: Mon Dec 10 17:42:18 2018 from cu09
[root@cu01 ~]# ls
anaconda-ks.cfg  install.log  install.log.syslog  MLNX_OFED_LINUX-2.3-2.0.1-rhel6
[root@cu01 ~]# cat /etc/re
readahead.conf    reader.conf.d/    redhat-release    request-key.conf  resolv.co
reader.conf       redhat-lsb/       reposd.conf       request-key.d/
[root@cu01 ~]# cat /etc/re
readahead.conf    reader.conf.d/    redhat-release    request-key.conf  resolv.co
reader.conf       redhat-lsb/       reposd.conf       request-key.d/
[root@cu01 ~]# cat /etc/redhat-release
Red Hat Enterprise Linux Server release 6.5 (Santiago)
[root@cu01 ~]# s^C
[root@cu01 ~]# logout
Connection to cu01 closed.
[root@cu09 mom_priv]# ssh cu01^C
[root@cu09 mom_priv]# cat /etc/redhat-release
Red Hat Enterprise Linux Server release 6.5 (Santiago)
[root@cu09 mom_priv]# ssh cu01^C
[root@cu09 mom_priv]# scp cu01:/root/MLNX*.gz ~/
MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64.gz
[root@cu09 mom_priv]# cd ~
[root@cu09 ~]# ls
anaconda-ks.cfg  epel-release-6-8.noarch.rpm  install.log  install.log.syslog  ML
[root@cu09 ~]# tar zxf MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64.gz
[root@cu09 ~]# cd MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ls
distro  firmware                    mlnx_create_yum_repo.sh  repodata
docs    mlnx_add_kernel_support.sh  mlnxofedinstall          RPM-GPG-KEY-Mellanox
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# mlnxofe^C
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ./mlnxofedinstall --help

 Usage: ./mlnxofedinstall [OPTIONS]

 Options
           -c|--config <packages config_file> Example of the configuration file
                                              can be found under docs
           -n|--net <network config_file> Example of the network configuration fi
                                          can be found under docs
           -k|--kernel-version <kernel version> Use provided kernel version inste
           -p|--print-available       Print available packages for current platfo
                                      And create corresponding ofed.conf file
           -U|--update                Update installed version.
           --with-32bit               Install 32-bit libraries
           --without-32bit            Skip 32-bit libraries installation (Default
           --without-depcheck         Skip Distro's libraries check
           --distro                   Set Distro name for the running OS (e.g: rh
           --without-fw-update        Skip firmware update
           --fw-update-only           Update firmware. Skip driver installation
           --force-fw-update          Force firmware update
           --force                    Force installation
           --all|--hpc|--basic|--msm  Install all, hpc, basic or Mellanox Subnet
                                      correspondingly
           --vma|--vma-vpi            Install packages required by VMA to support
           --vma-eth                  Install packages required by VMA to work ov
           --with-vma                 Set configuration for VMA use (to be used w
           --guest                    Install packages required by guest os
           --hypervisor               Install packages required by hypervisor os
           -v|-vv|-vvv                Set verbosity level
           --umad-dev-rw              Grant non root users read/write permission
           --umad-dev-na              Prevent from non root users read/write acce
           --enable-affinity          Run mlnx_affinity script upon boot
           --disable-affinity         Disable mlnx_affinity script (Default)
           --enable-mlnx_tune         Enable Running the mlnx_tune utility
           --enable-sriov             Burn SR-IOV enabled firmware
                                      - Note: Enable/Disable of SRIOV in a non-vo
                                              and/or tool will override this flag
           --add-kernel-support       Add kernel support (Run mlnx_add_kernel_sup
           --post-start-delay <sec>   Set openibd POST_START_DELAY parameter in s
           --skip-distro-check        Do not check MLNX_OFED vs Distro matching
           -q                         Set quiet - no messages will be printed
           --without-<package>        Do not install package
           --with-<package>           Force installing package

           --with-fabric-collector    Install fabric-collector package.

[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# tar zxf MLNX_OFED_LINUX-2.3
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ls
distro  firmware                    mlnx_create_yum_repo.sh  repodata
docs    mlnx_add_kernel_support.sh  mlnxofedinstall          RPM-GPG-KEY-Mellanox
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ./mlnx_create_yum_repo.sh

        Usage: mlnx_create_yum_repo.sh -m|--mlnx_ofed <path to MLNX_OFED director

        Options:
                [-k|--kernel] <kernel version>       Kernel version to use
                                                        - Default is the current
                [--comps] <path to comps.xml>        Custom XML file which define
                                                        - Default is to build com
                [--with-hpc]                         Include HPC packages in MLNX
                [-v|--verbose]                       Verbose
                [-y|--yes]                           Answer "yes" to all question

[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ./mlnxofedinstall
Logs dir: /tmp/MLNX_OFED_LINUX-2.3-2.0.1.5759.logs
Error: One or more required packages for installing MLNX_OFED are missing.
Please install the missing packages using your Linux distribution Package Managem
Run:
yum install tcl gcc-gfortran tk
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# yum install tcl gcc-gfortra
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
Setting up Install Process
No package tcl available.
No package gcc-gfortran available.
No package tk available.
Error: Nothing to do
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ^C
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# yum search tcl
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
================================================================= N/S Matched: tc
hamlib-tcl.x86_64 : Hamlib radio control library TCL binding
itcl.i686 : Object oriented extensions to Tcl and Tk
itcl.x86_64 : Object oriented extensions to Tcl and Tk
itcl-devel.i686 : Development headers and libraries for linking against itcl
itcl-devel.x86_64 : Development headers and libraries for linking against itcl
jimtcl.i686 : A small embeddable Tcl interpreter
jimtcl.x86_64 : A small embeddable Tcl interpreter
jimtcl-devel.i686 : Development files for jimtcl
jimtcl-devel.x86_64 : Development files for jimtcl
ogdi-tcl.x86_64 : TCL wrapper for OGDI
sqlite2-tcl.x86_64 : Tcl bindings for sqlite
tcl-mysqltcl.x86_64 : MySQL interface for Tcl
tcl-signal.x86_64 : This extension adds dynamically loadable signal handling to T
tcl-tclreadline.i686 : GNU Readline extension for Tcl/Tk
tcl-tclreadline.x86_64 : GNU Readline extension for Tcl/Tk
tcl-tclreadline-devel.i686 : Development files for the tclreadline library
tcl-tclreadline-devel.x86_64 : Development files for the tclreadline library
tcl-tcludp.x86_64 : Tcl extension for UDP support
tcl-togl-devel.i686 : Development files for tcl-togl
tcl-togl-devel.x86_64 : Development files for tcl-togl
tcl-xapian.x86_64 : Files needed for developing TCL scripts which use Xapian
tcllib.noarch : The standard Tcl library
vtk-tcl.i686 : Tcl bindings for VTK
vtk-tcl.x86_64 : Tcl bindings for VTK
xpa-tcl.x86_64 : The XPA messaging system TCL interface
blt.x86_64 : Widget extension to the Tcl/Tk scripting language
erlang-gs.x86_64 : A library for Tcl/Tk support in Erlang
iwidgets.noarch : A set of useful widgets based on itcl and itk
maxima-gui.x86_64 : Tcl/Tk GUI interface for maxima
partclone.x86_64 : Utility to clone and restore a partition
python-dictclient.noarch : Python client for DICT protocol
tcl-tktreectrl.x86_64 : Multi-column hierarchical listbox widget for Tk
tcl-togl.i686 : A Tk OpenGL widget
tcl-togl.x86_64 : A Tk OpenGL widget
tkcon.noarch : Tcl GUI console

  Name and summary matches only, use "search all" for everything.
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# yum install tcl gcc-gfortra
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ./mlnxofedinstall
Logs dir: /tmp/MLNX_OFED_LINUX-2.3-2.0.1.6591.logs
Error: One or more required packages for installing MLNX_OFED are missing.
Please install the missing packages using your Linux distribution Package Managem
Run:
yum install tcl gcc-gfortran tk
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# gfortran
-bash: gfortran: command not found
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# yum search gfortran
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use sub
=============================================================== N/S Matched: gfor
cernlib-packlib-gfortran.x86_64 : I/O, network and other utilities from the cernl
libgfortran.x86_64 : Fortran runtime
mingw32-gcc-gfortran.x86_64 : MinGW Windows cross-compiler for FORTRAN for the wi
mingw64-gcc-gfortran.x86_64 : MinGW Windows cross-compiler for FORTRAN for the wi
patchy-gfortran.x86_64 : The patchy utilities
paw-gfortran.x86_64 : A program for the analysis and presentation of data

  Name and summary matches only, use "search all" for everything.
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# yum search gfortran^C
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ls
distro  firmware                    mlnx_create_yum_repo.sh  repodata
docs    mlnx_add_kernel_support.sh  mlnxofedinstall          RPM-GPG-KEY-Mellanox
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ^C
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ssh ~
ssh: Could not resolve hostname /root: Name or service not known
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# ls
distro  firmware                    mlnx_create_yum_repo.sh  repodata
docs    mlnx_add_kernel_support.sh  mlnxofedinstall          RPM-GPG-KEY-Mellanox
[root@cu09 MLNX_OFED_LINUX-2.3-2.0.1-rhel6.5-x86_64]# cd ~
[root@cu09 ~]# ls
anaconda-ks.cfg              install.log         MLNX_OFED_LINUX-2.3-2.0.1-rhel6.
epel-release-6-8.noarch.rpm  install.log.syslog  MLNX_OFED_LINUX-2.3-2.0.1-rhel6.
[root@cu09 ~]# cd /etc/fstab
-bash: cd: /etc/fstab: Not a directory
[root@cu09 ~]# lsc^C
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
[root@cu09 etc]# ls
abrt                       default                  init.d          motd
acpi                       depmod.d                 inittab         mtab
adjtime                    dhcp                     inputrc         multipath
aliases                    DIR_COLORS               ipa             munge
aliases.db                 DIR_COLORS.256color      iproute2        my.cnf
alsa                       DIR_COLORS.lightbgcolor  issue           nanorc
alternatives               dracut.conf              issue.net       netconfig
anacrontab                 dracut.conf.d            java            NetworkManage
asound.conf                drirc                    jvm             networks
at.deny                    elinks.conf              jvm-commmon     nfsmount.conf
audisp                     environment              kdump-adv-conf  nsswitch.conf
audit                      ethers                   kdump.conf      ntp
autofs_ldap_auth.conf      event.d                  krb5.conf       ntp.conf
auto.master                exports                  latrace.conf    numad.conf
auto.misc                  favicon.png              latrace.d       oddjob
auto.net                   filesystems              ld.so.cache     oddjobd.conf
auto.smb                   fonts                    ld.so.conf      oddjobd.conf.
bash_completion.d          foomatic                 ld.so.conf.d    openldap
bashrc                     fprintd.conf             libaudit.conf   opt
blkid                      fstab                    libreport       pam.d
cas.conf                   gai.conf                 libuser.conf    pango
certmonger                 gcrypt                   localtime       passwd
cgconfig.conf              ghostscript              login.defs      passwd-
cgrules.conf               gnupg                    logrotate.conf  pcmcia
cgsnapshot_blacklist.conf  group                    logrotate.d     pinforc
chkconfig.d                group-                   lsb-release     pkcs11
ConsoleKit                 grub.conf                lsb-release.d   pki
cron.d                     grub.conf.rpmsave        ltrace.conf     plymouth
cron.daily                 gshadow                  lvm             pm
cron.deny                  gshadow-                 magic           pm-utils-hd-a
cron.hourly                gssapi_mech.conf         mailcap         polkit-1
cron.monthly               gtk-2.0                  mail.rc         popt.d
crontab                    hal                      makedev.d       portreserve
cron.weekly                host.conf                man.config      postfix
crypttab                   hosts                    maven           ppp
csh.cshrc                  hosts.allow              mcelog          prelink.cache
csh.login                  hosts.deny               mime.types      prelink.conf
cups                       idmapd.conf              mke2fs.conf     prelink.conf.
dbus-1                     init                     modprobe.d      printcap
[root@cu09 etc]# cd /etc/
[root@cu09 etc]# ls /home/
lost+found
[root@cu09 etc]# cd ../
[root@cu09 /]# ls
bin  boot  cgroup  dev  etc  home  lib  lib64  lost+found  media  misc  mnt  net
[root@cu09 /]# cd ^C
[root@cu09 /]# ls /home/
lost+found
[root@cu09 /]# ^C
[root@cu09 /]# ser^C
[root@cu09 /]# service mountd restart
mountd: unrecognized service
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
[root@cu09 /]# service nfs
Usage: nfs {start|stop|status|restart|reload|force-reload|condrestart|try-restart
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

Broadcast message from root@cu09
        (/dev/pts/0) at 18:01 ...

The system is going down for reboot NOW!
[root@cu09 /]# Connection to cu09 closed by remote host.
Connection to cu09 closed.
[root@mu01 ~]# ssh cu09
ssh: connect to host cu09 port 22: No route to host
[root@mu01 ~]# ssh cu09
ssh: connect to host cu09 port 22: No route to host
[root@mu01 ~]# ssh cu09
ssh: connect to host cu09 port 22: No route to host
[root@mu01 ~]# ssh cu09
ssh: connect to host cu09 port 22: No route to host
[root@mu01 ~]# ssh cu09
ssh: connect to host cu09 port 22: No route to host
[root@mu01 ~]# ssh cu09
^[[Assh: connect to host cu09 port 22: No route to host
[root@mu01 ~]# ssh cu09
ssh: connect to host cu09 port 22: No route to host
[root@mu01 ~]# ssh cu09
ssh: connect to host cu09 port 22: No route to host
[root@mu01 ~]# ssh cu09
ssh: connect to host cu09 port 22: No route to host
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
[root@cu09 ~]# ls /home
bxi                                 groupjfwang  htaleung  kschu     ppc19002  pp
chfong                              gyding       hwxu      kwchung   ppc19003  pp
chlau                               hannuksela   hyng      linpack   ppc19004  pp
chtse                               hbli         jlli      lytitia   ppc19005  pp
ckchan                              hchen        jxchen    lzhang    ppc19006  pp
ckcheong                            help         jyzhu     mwchan    ppc19007  pp
cksin                               hhwang       jzzhang   nnli      ppc19008  pp
EXPIRED_ACCOUNTS_RECLAIM_YOUR_DATA  hjjiang      kftse     pkleung   ppc19009  pp
gfteng                              hlliu        kjbao     ppc19001  ppc19010  pp
[root@cu09 ~]# ^C
[root@cu09 ~]# ^C
[root@cu09 ~]# yum install ypbind rpcbind
Loaded plugins: product-id, security, subscription-manager
This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.
Setting up Install Process
Nothing to do
[root@cu09 ~]# ypdomainname
(none)
[root@cu09 ~]# ypdomainname ^C
[root@cu09 ~]# ssh cu01 ypdomainname
TS10K
[root@cu09 ~]# ssh cu01 ^C
[root@cu09 ~]# ypdomainname TS10K
[root@cu09 ~]# ssh cu01 cat /etc/sysconfig/network
HOSTNAME=localhost.localdomain
NETWORKING=yes
NISDOMAIN=TS10K
[root@cu09 ~]# ypdomainname TS10K^C
[root@cu09 ~]# cat /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=cu09
[root@cu09 ~]# scp cu01:/etc/sysconfig/network /etc/sysconfig/network
network                                        100%   62     0.1KB/s   00:00
[root@cu09 ~]# service network restart
Shutting down interface eth0:                              [  OK  ]
Shutting down loopback interface:                          [  OK  ]
Bringing up loopback interface:                            [  OK  ]
Bringing up interface eth0:  Determining if ip address 11.11.11.9 is already in use for device eth0...
                                                           [  OK  ]
[root@cu09 ~]# authconfig --enablenis --nisdomain=TS10K --nisserver=mu01 --update
Starting rpcbind:                                          [  OK  ]
Starting NIS service:                                      [  OK  ]
Binding NIS service:                                       [  OK  ]
[root@cu09 ~]# authconfig --enablenis --nisdomain=TS10K --nisserver=mu01 --update
[root@cu09 ~]# chkconfig rpcbind on
[root@cu09 ~]# chkconfig ypbind on
[root@cu09 ~]# su kftse
bash: module: command not found
bash: conda: command not found
[kftse@cu09 root]$ ^C
[kftse@cu09 root]$ exit
[root@cu09 ~]# ypwhich
mu01
[root@cu09 ~]# ypcat ^C
[root@cu09 ~]# su kftse
bash: module: command not found
bash: conda: command not found
[kftse@cu09 root]$ ^C
[kftse@cu09 root]$ exit
[root@cu09 ~]#
'''