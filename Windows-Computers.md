# Folders
\\disd-pdqsrv\distribution$
\\disd-ad1\netlogon

## To Install Securly Certificate
Securly.com/SSL


## PC is not in AD (Active Directory)
Usually there will be a Domain Error message on the Login screen 
To fix this issue:
You need to know the Admin Password for the machine
In Laps type in the computer name EX. 12345DHS248 or 12345*
Go to machine that's having the issue
Login with Username- .\Administrator and LAPS PW 
R Click on Windows Icon  
Select System
Advanced System Settings
Computer Name
Change                 
Select workgroup and type WORKGROUP in the box.
Select OK
It will want to Restart, allow the machine to Restart
Once machine is on log back in using the LAPS Password
R Click on Windows Icon
Select System
Advanced System Settings
Computer Name
Change 
Select Domain and enter DISD-AD.LOCAL
Select OK
The machine will restart again and should be good to go.
If the computer will not allow you to put it back into AD, you’ll need to contact Network Admin (Ageo) for them to manually remove it. After that it should allow you to restart it to add it back into AD.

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

 

                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
