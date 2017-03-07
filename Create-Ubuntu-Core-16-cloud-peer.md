## AWS:
For example uses eu-west-1 (Ireland) region.

1) Launch Instance
2) Community AMIs
3) Enter "ubuntu-core" search field
4) Select _ubuntu-core/images/hvm-ssd/ubuntu-core-16-amd64-server-20161108 - ami-3b3c6a48_ 
![2017-03-07_08-55-22](https://cloud.githubusercontent.com/assets/1177402/23639843/fd374996-0313-11e7-830f-f192d09a2374.png)

Instance configure details:
* we are using _t2.medium_ instance type for cloud peers, by default
* instance should have 2nd storage volume - will be used for container's dir

## Subutai install instructions:
1) Install subutai from Ubuntu Store:
`snap install subutai --beta --devmode` - to install release version
`snap install subutai-master --beta --devmode` - to install master version
`snap install subutai --beta --devmode` - to install dev version
2) Init 2nd storage volume
`subutai.btrfsinit /dev/xvdb`
3) Import management container
`subutai import management`

## GCE
Now we are working with prepare core16 image for GCE.

## Notes:
For now we does not have release snap, and `snap install subutai` will install old dev version.
for tests, please use dev version.