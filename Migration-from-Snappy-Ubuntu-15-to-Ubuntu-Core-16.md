If you was familiar with Subutai installation on Snappy Ubuntu 15 it will be easy to understand how to use Ubuntu Core 16.

There are several different moments in Ubuntu Core 16: 

### OVA image for VirtualBox
- We have to use new OS image for installation
- https://cdn.subut.ai:8338/kurjun/rest/raw/get?name=core.ova

### Default user now `subutai` with password `ubuntai`

### DEV, MASTER, RELEASE packages
- To support installation in 3 environment we was forced to create 3 different packages:
  - `subutai_4.0.14_amd64.snap`;
  - `subutai-dev_4.0.14-dev_amd64.snap`;
  - `subutai-master_4.0.14-master_amd64.snap`.
- Based on package names we need to use appropriate paths. For `dev`-version it will be following:
  - `/snap/subutai-dev/current/`;
  - `/var/snap/subutai-dev/current/`; 
  - `/var/snap/subutai-dev/common/lxc`.
- We are using aliases to provide single CLI interface for all packages. So you can continue use `subutai ...` commands;

### Location of the installed snap-packages
- `/snap/subutai/current/`
  - In old version of this path was located as `/apps/subutai/current/`;
  - And now this path is fully readonly. You can't change anything there.
- `/var/snap/subutai/current/`
  - This path was previosly located in `/var/lib/apps/subutai/current/`;
  - This is data path and you still can edit any data located here;
- `/var/snap/subutai/common/lxc`
  - LXC data directory moved here from `/mnt`, all containers now placed here;

### CLI
- `lxc-attach -n <Container>` command was replaced by `subutai attach <Container>`;
- Bash completion was added for the `subutai ...` commands;
- `curl` package was removed from snap. 

### Autobuild script
  - Autobuild script was changed to support new version of OS.