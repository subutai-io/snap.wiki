There are a [number](https://snapcraft.io/) of Linux distributions support snap packages.  

Here is a short description for common installation of Subutai snap package on the system with snapd. 

## Hardware requirements 
* CPU: Core i3 or higher
* HDD: 8GB or more
* HDD2: 8GB or more (80GB+ recommended) **(Could be partition)** 
* MEMORY: 2GB or more (8GB+ recommended)
* NICS: 1

> NOTE: The second hard disk or partition will be used for container storage. 

## OS requirements 
1) It's highly recommended to use a freshly installed operating system;
2) The operating system should have installed and updated snapd;
3) All system components should be updated to the latest available version, including kernel and system libs;
4) Try to avoid installing any additional component to the system;
5) Make sure that required network ports (listed in the next section) are not used in the system;
6) System should have connection to the Internet;
7) A DHCP service should be present in the LAN.

## Required network ports
* udp/53 - Internal DNS server;
* udp/67 - Internal DHCP server;
* tcp/80 - Virtual web services;
* tcp/443 - Secure virtual web services; 
* udp/1900 - Service discovery;
* udp/6881 - P2P deamon;
* tcp/8086 - Database storage for metrics; 
* tcp/8443 - Subutai Console web interface;
* tcp/8444 - Subutai Console Bi-Directional SSL interconnection; 

## Installation snap package 
The host should be connected to the Internet. 

And you just need to execute the single command: `$ sudo snap install subutai --beta --devmode`

Snapd will download snap package and install it. 

You can make sure that package installed and check version using the following command: 

```
ubuntu@acer:~$ snap list
Name          Version       Rev   Developer   Notes
core          16-2.27.5     2774  canonical   core
subutai       5.0.2         183               devmode
ubuntu-image  0.12+real1    44    canonical   devmode
```

## Initialization of storage volume for Subutai
Subutai require BTRFS volume to be mounted to store templates containers. 

You can use the following command to perform all required actions for that:

`$ sudo /snap/subutai/current/bin/btrfsinit /dev/sdb`

Make sure that you have changed disk `/dev/sdb` to any extra disk that you are planning to use. 

After this action Subutai is ready to work container. 

## Installation management server
Since subutai snap package is installed you can import management console to make this host act as a peer:

`$ sudo subutai import management`

![image](https://user-images.githubusercontent.com/8612618/30246204-b43be686-9614-11e7-9861-c3481953564e.png)

An output of this command should guide you have access to Subutai console.

And Subutai peer is ready to use now.

## List of tested operating systems
* Ubuntu Core 16.04;
* Ubuntu Server 16.04;
* Ubuntu Server 17.04; 
* Mint 18.2.

You can try to use any operating system with snapd install, but we never tested it. 

If you can figure out special cases on it, please let us know to include it to the documentation. 