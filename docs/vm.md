# Bitcraze VM 
Why use the VM?<br>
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
```bash
Username: bitcraze
Password: crazyflie 
```
##### Getting installed projects up to date: 
- Update all projects by running the shortcut “update all projects” from the ubuntu desktop 

##### Change to swedish keyboard layout: 
In terminal, run: 
```bash
gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'se')]" 
sudo localectl set-x11-keymap se 
```
#### To start CF-client (in VM): 
Either start using the shortcut on desktop, or in terminal: 
python3 –m cfclient.gui 

#### Python Code Development
- Start a terminal
- Navigate to Home\Projects\crazyflie-lib-python

To start vscode in the folder
```
code .
```
- In the examples folder you can find scripts that demonstrate the drones different capabilities.

- To run a navigation-script on the drone, navigate into examples/autonomy
- Edit the file 'motion_commander_demo.py'
- Make sure to use your drone's own channel is set as the URI. For example 'radio://0/50/2M/E7E7E7E7E7'
- In terminal, run:
```
python3 motion_commander_demo.py
```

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

##### Download latest firmware for Crazyflie 2.X: 
https://github.com/bitcraze/bitcraze-vm/releases/ 