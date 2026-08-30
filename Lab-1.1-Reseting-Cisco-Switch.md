
LAB 1.1 Simple Network Hardware Lab
Password reset Standard Operating Procedure (SOP)
Connect switch to workstation and open it in PuTTY
Disconnect the power cord from the switch and begin to hold the mode button
Continue to hold the mode button as the power cord is plugged back in, and continue to hold either till the SYSTEM LED turns solid green from flashing green or switch: appears in the console
In the console, type flash_init
Followed by dir flash
Command: rename: flash:config.text flash:config.old
Command: boot
Answer no when the initial configuration prompt appears
Once NVRAM message pops up, hit enter to get to ‘switch>’. Type ‘enable’ to get to privileged EXEC mode
Configure file to original name: rename flash:config.old flash:config.text
Run copy flash:config.text system:running-config
Run ‘configure terminal’ to enter config if not already there. Run ‘enable secret’ and ‘enable password’ to set passwords. Secret password is used whenever you want to run enable. Password is for the switch itself. 
SECRET: bad
PASSWORD: badpassword
Exit config mode and run ‘write memory’
YOU HAVE SUCCESSFULLY RESET YOUR PASSWORD
(Created in joint with Alexander Reinsburrow And Cameron Dugger)
