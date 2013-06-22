# Welcome to the pve-monitor wiki!

## Presentation
pve-monitor is a nagios plugin to monitor proxmox VE clusters. It permits a comprehensive monitoring of your services by using PVE API to get cluster status.

Feel free to fork / contribute / report bugs ;-)

## Features
    - centralised configuration
    - nodes monitoring
    - storages monitoring
    - openvz vms monitoring
    - qemus vms monitoring
    - nothing to install on monitored resources !

## Installation
pve-monitor uses proxmox-ve-api-perl Perl module. For the moment, use my fork as the original contains an infinite loop which prevents it to work. I'll edit this page as soon as the original one is fixed.

### 1 Install needed software

For Debian | Ubuntu
```bash
apt-get install git libjson-perl libwww-perl libio-socket-ssl-perl
```

### 2 Install proxmox-ve-api-perl Perl Module
```bash
git clone git://github.com/dpiquet/proxmox-ve-api-perl.git
cp -R proxmox-ve-api-perl/lib/Net/Proxmox /usr/lib/perl5/Net/
```

### 3 Install pve-monitor

```bash
git clone git://github.com/dpiquet/pve-monitor.git
cp pve-monitor/pve-monitor.pl /usr/lib/nagios/plugins/
```

## Define a cluster in Nagios

First, define the command:

Add a file pve-monitor.cfg to /etc/nagios-plugins/config/:

```bash
define command{
        command_name    check_pve_cluster_nodes
        command_line    /usr/bin/perl /usr/lib/nagios/plugins/pve-monitor.pl --conf /etc/nagios3/pve-monitor.conf --nodes
        }

# 'check_pve_cluster_openvz command definition
define command{
        command_name    check_pve_cluster_openvz
        command_line    /usr/bin/perl /usr/lib/nagios/plugins/pve-monitor.pl --conf /etc/nagios3/pve-monitor.conf --openvz
        }

# 'check_pve_cluster_qemu command definition
define command{
        command_name    check_pve_cluster_qemu
        command_line    /usr/bin/perl /usr/lib/nagios/plugins/pve-monitor.pl --conf /etc/nagios3/pve-monitor.conf --qemu
        }

# 'check_pve_cluster_storage command definition
define command{
        command_name    check_pve_cluster_storage
        command_line    /usr/bin/perl /usr/lib/nagios/plugins/pve-monitor.pl --conf /etc/nagios3/pve-monitor.conf --storage
        }
```
