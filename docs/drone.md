# Edge Machine Learning Documentation

Notes:<br>
Seems like there is a conflict between lighthouse-deck and ai-deck, they share UART channels with STM MCU <br>
No conflict between flow-deck and AI-deck. 

##### Changing channels on drone: 
- Make sure there are no other drones nearby (You might need to leave the building)
- In CFCLIENT, there should only be one drone in the dropdown “Select an interface” 
- After succesful connection, go into connect/configure 2.x 
- Change channel to another integer (Avoid channels around 80)
- Save, disconnect, restart the drone, and reconnect 
- The drone should now have a new channel-number in interface dropdown 

##### Test-code for the drones:
Our first testflight was done using the python script named motion_commander_demo.py [motion_commander_demo.py](code/motion_commander_demo.py). It has a modified URI  which is the unique address of our drone (#10), and a simplified takeoff and land procedure.
Running the code from the virual machine introduced a significant delay before the drone reacted to the instructions, but it successfully took off and hovered a decimenter above ground for a few seconds, before landing.