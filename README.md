# Edge Machnine Learning Documentation

Notes: 
Seems like there is a conflict between lighthouse-deck and ai-deck, they share UART channels with STM MCU 

No conflict between flow-deck and AI-deck. 

#### Bitcraze VM 
Useful since you get tools and projects preinstalled.
- Download and install Oracle VirtualBox
- Download bitcraze VM file (.ova) 
	https://github.com/bitcraze/bitcraze-vm/releases/ 
- Start Oracle VirtualBox and import the ova-file 

##### Increase Harddisk space in VirtualBox: 
- Go into media-tab / harddisks, Copy the old BitcrazeVM disk 
- Increase harddisk space to around 70 GB for the new vdi file 
- Go back to machine tab, and replace the old vdi file with the new in Machine/storage. 
- Enable ‘hot swappable’  
<b>Encountered some problems booting up with expanded storage. Skip for now </b>

##### Ubunto login for the VM: 
User: bitcraze 
Password: crazyflie 

##### Getting installed projects up to date: 
- Update all projects by running the shortcut “update all projects” from the ubuntu desktop 

##### Change to swedish keyboard layout: 
In terminal, run: 
- gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'se')]" 
- sudo localectl set-x11-keymap se 

#### To start CF-client (in VM): 
Either start using the shortcut on desktop, or in terminal: 
python3 –m cfclient.gui 

To start developing, startup VS code and let it install extensions by itself. 
To be continued... 

##### Download latest firmware for Crazyflie 2.X: 
https://github.com/bitcraze/bitcraze-vm/releases/ 

##### Using Crazyflie Radio dongle in VM: 
- Download Virutalbox extensionpack from oracle:
https://www.virtualbox.org/wiki/Downloads 
- In VirtualBox go to file/tools/extensions 
- Add the extension file that was downloaded 
- Plug in the radio dongle in the computer 
- Power off VM, 
- Go into settings for the VM, USB, 
- click Add new USB-filter, 
- select CrazyflieRadio in list,  

##### Changing channels on drone: 
- Make sure there are no other drones nearby 
- In CFCLIENT, there should only be one drone in the dropdown “Select an interface” 
- After succesful connection, go into connect/configure 2.x 
- Change channel to another integer 
- Save, disconnect, restart the drone, and reconnect 
- The drone should now have a new channel-number in interface dropdown 

 
 