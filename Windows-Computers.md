# Folders
` \\disd-pdqsrv\distribution$ ` <br>
` \\disd-ad1\netlogon `

## To Install Securly Certificate
` Securly.com/SSL `


## PC is not in AD (Active Directory)
Usually there will be a Domain Error message on the Login screen 
### To fix this issue:
You will need to un-register and then re-register the machine to the Domain.

### You need:
* To know the Admin Password for the machine
* In Laps type in the computer name EX. 12345DHS248 or 12345*
* Go to machine that's having the issue
* Login with Username- .\Administrator and LAPS PW 
* Right-Click on Windows Icon  
* Select System
* Advanced System Settings
* Computer Name
* Change <br>
![Screenshot 2025-01-13 164357_02](https://github.com/user-attachments/assets/986cc040-2475-4075-ad83-e6746eb6f6cd)
* Select workgroup and type WORKGROUP in the box. <br>
![Screenshot 2025-01-13 164707](https://github.com/user-attachments/assets/eb8773c9-fa5d-44b0-9e72-c8352aa94145)
* Select OK
* Restart the machine.
* Once machine is on, log back in using the LAPS Password
* Right-Click on Windows Icon
* Select System
* Advanced System Settings
* Computer Name
* Change <br>
![Screenshot 2025-01-13 164357_02](https://github.com/user-attachments/assets/986cc040-2475-4075-ad83-e6746eb6f6cd)
* Select Domain and enter DISD-AD.LOCAL <br>
![Screenshot 2025-01-13 164841](https://github.com/user-attachments/assets/0c1f5dec-4a75-4f9a-8ad1-881765e39afe)
* Select OK
* The machine will restart again and should be good to go.
* If the computer will not allow you to put it back into AD, you’ll need to contact Network Admin (Ageo) for them to manually remove it. After that it should allow you to restart it to add it back into AD.

If this happens to a Laptop, you will need to hardwire the laptop to complete this.      



## Imaging a PC  
F12 on Bootup
Choose BIOS Setup
Under General, Boot Sequence, Boot List Options click the UEFI option 
Under System Configuration, Integrated NIC make sure Enabled w/PXE is selected and Check the Enable UEFI Network Stack box.
Apply
Ok 
Exit
F12 on Bootup
Onboard NIC (IPV 4)
Enter for Network boot
Choose Deployment Toolkit
Enter Credentials
First name.Last name
Password
Domain- DISD-ad.local
Choose Deploy Windows 10 Pro 21H2
Computer name: 12345DHS248  (White tag number, campus, room number)
Choose: Account Pics: DHS
	    Microsoft 2016
	    Google Chrome
               Adobe
Now you wait until it’s completed.

 

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
