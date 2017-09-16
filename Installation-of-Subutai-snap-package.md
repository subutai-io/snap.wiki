> **Heads up!** 
> ---------
> If you want a quick and easy desktop installation inside a virtual machine using VirtualBox try the [Launcher from the website](https://subutai.io/installation.html). It's not the most efficient way to try Subutai, and the launchers are beta. They're a bit buggy thanks to VirtualBox. But it's good for those who don't have the knowledge or time to deal with these details.

There are a [number](https://snapcraft.io/) of Linux distributions that support snap packages. Here we guide you through installing the Subutai snap package on systems with snapd. 

## Hardware requirements 
* CPU: Core i3 or higher
* HDD: 8GB or more
* HDD2: 8GB or more (80GB+ recommended) **(Could be partition)** 
* MEMORY: 2GB or more (8GB+ recommended)
* NICS: 1

> NOTE: The second hard disk (HDD2) will be used for container storage. It can also be a partition or LV on the first drive. 

## OS requirements 
1) It's highly recommended to use a freshly installed operating system
2) The operating system should have installed and updated snapd
3) All system components should be updated to the latest available version, including kernel and system libs
4) Try to avoid installing any additional component to the system
5) Make sure that required network ports (listed in the next section) are not used in the system
6) System should have connection to the Internet
7) A DHCP service should be present in the LAN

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

### WARNING: Network Manager and dnsmasq

Check specifically for DNS port 53 availability:

> netstat -lnp | grep ":53 "

Desktop flavors of distributions usually always have dnsmasq installed. Network Manager configures it automatically. Mint and Ubuntu Desktop systems have this problem. Dnsmasq needs to be disabled, shutdown and port 53 freed to allow the Subutai snap's DNS service to run.

Follow the following HOWTO for Ubuntu Desktop [How to disable systemd-resolved in Ubuntu?](https://askubuntu.com/questions/907246/how-to-disable-systemd-resolved-in-ubuntu)

This guide forgets to tell you to `killall dnsmasq`. Otherwise instances remain bound to port 53 and your installation will fail. dnsmasq will not start on reboot.

## Installing the snap package

The host should be connected to the Internet, be systemd based, and have snapd installed. If snapd is not installed, you'll need to figure out how for your distribution. The Ubuntu Distribution flavors all come with snapd installed as of 16.04.3. The snapd can be installed for following distributions using these commands:

* Mint, Debian: `sudo apt-get install snapd`
* Fedora 24: `sudo dnf install snapd; sudo systemctl enable --now snapd.socket`

### Snap Installation Command

And you just need to execute the single command: 

```
$ sudo snap install subutai --beta --devmode
```

Snapd will download the Subutai snap package and install it. After installation check that the package is installed and its version using the following command: 

```
ubuntu@acer:~$ snap list
Name          Version       Rev   Developer   Notes
core          16-2.27.5     2774  canonical   core
subutai       5.0.2         183               devmode
ubuntu-image  0.12+real1    44    canonical   devmode
```

### WARNING: P2P Daemon Conflicts

The Subutai Snap contains the p2p daemon. Do **NOT** install p2p via a package on the same system. They will conflict with one another. If the system is headed (a desktop distribution) and you want to use it to access your environments, then skip the p2p package installation, and only install the tray package. The tray will automatically adjust to use the snap p2p binary to talk to the daemon in client mode.

### Known problems with the installation
If you faced a problem with installing the snap package, please check details [here](https://github.com/subutai-io/snap/wiki/Installation-of-snap-package-failed-on-VM).

On Mint you might have to log in and back out in a shell to see the subutai binary on your path.

## Initialization of BTRFS storage volume for Subutai
Subutai requires a BTRFS volume to be mounted to store containers and templates for containers. 

Use the following command to add a BTRFS storage volume:

`$ sudo /snap/subutai/current/bin/btrfsinit /dev/sdb`

Make sure to use the appropriate disk device `/dev/sdb`, which can also be a partition or logical volume.  

You now have a Subutai *Resource Host* (RH). You can start importing and running containers on it. You can add this RH to another peer or turn this RH into a peer itself. 

To convert this RH into a peer see the next section.

## Subutai Management Server (Peer) Installation

Now that the Subutai snap package is installed, and you have an active RH, you can import the management server and console template to convert this host into a peer:

`$ sudo subutai import management`

![image](https://user-images.githubusercontent.com/8612618/30246204-b43be686-9614-11e7-9861-c3481953564e.png)

The command will output the Subutai Management Console's access URL.

You Subutai Peer is ready to use now. Follow the [post installation guide](https://localhost) to get going.

## List of already tested operating systems:

* Ubuntu Core 16.04
* Ubuntu Server 16.04.3, 17.04
* Ubuntu Desktop 16.04.3, 17.04
* Debian Stretch
* Mint 18.2

Let us know what your experiences are on other operating systems that support snapd. We will update our documentation! Please note any special cases.