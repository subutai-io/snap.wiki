If you are trying to install a snap package as described [here](https://github.com/subutai-io/snap/wiki/Installation-of-Subutai-snap-package), and getting the following error:

![image](https://user-images.githubusercontent.com/8612618/30246575-493b7a7a-9620-11e7-9017-a619144108e3.png)

There is a list of potential problems that prevent you from success installation: 
1. Your VM is not connected to the Internet;
   * make sure that network configuration of your VM is correct.
2. You are using bridged connection via Wi-Fi;
   * If you also have DUPs in `ping` similar to this:

   ![image](https://user-images.githubusercontent.com/8612618/30246624-475f50b8-9621-11e7-9146-83e7c2550b0a.png)

   * To fix this use method provided [here](https://github.com/subutai-io/snap/wiki/What-should-I-do-if-I-see-DUP-packets-during-ping-command%3F)

After these changes installation should go successfully. 

<!--
PARENT_PATH: /User Guides
ORIGIN: github
-->