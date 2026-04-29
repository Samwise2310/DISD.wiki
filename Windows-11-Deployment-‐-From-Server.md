# Windows 11 Deployment - From Deployment Server

### In this guide we will walk through the steps to deploy Windows 11 from the Deployment Server


## 1. Booting into BIOS
<img width="1318" height="880" alt="Screenshot 2026-04-29 144719" src="https://github.com/user-attachments/assets/f175c9dd-3e26-4cdb-b8bc-7a07c548789a" />
1.1: Boot the computer into BIOS (f12 or delete key for most computers) <br>
1.2: Go to Boot Options <br> 
1.3: Choose the PXE Boot over IPv4

***

## 2. Boot Manager
<img width="1119" height="782" alt="Screenshot 2026-04-29 144906" src="https://github.com/user-attachments/assets/5f4002c9-7e74-427f-bac8-fde3ce011ddf" />
<br> 2.1: When prompted to "Press ENTER for network boot service" press enter quickly.

***


## 3. Microsoft Deployment Toolkit
<img width="1181" height="786" alt="Screenshot 2026-04-29 145049" src="https://github.com/user-attachments/assets/c9e28038-9eeb-4ef8-ae3f-2a529905441a" />
<br> 3.1: Choose "Run the Deployment Wizard to install a new Operating System <br>
3.2: (Please note, on a laptop the mouse may not work and you may need to navigate through the options with your keyboard, or plug in a USB mouse)

***

## 4. User Credentials
<img width="1189" height="777" alt="Screenshot 2026-04-29 145213" src="https://github.com/user-attachments/assets/37891409-d6a6-42b3-b0a7-46933e07c932" />
<br> 4.1: Enter your login credentials (Username & Password) and then enter the domain: DISD-AD.LOCAL <br>
4.2: Press OK

***

## 5. Task Sequence
<img width="1201" height="775" alt="Screenshot 2026-04-29 145319" src="https://github.com/user-attachments/assets/b06510eb-8a45-4b20-97fa-44f795e3e847" />
<br> 5.1: Select the operating system you would like to install <br>
5.2: Press Next

***

## 6. Computer Details
<img width="1170" height="772" alt="Screenshot 2026-04-29 145415" src="https://github.com/user-attachments/assets/a98f5e1e-0356-4a11-85e5-6771eadac3f0" />
<br> 6.1: Enter the name of the computer <br>
6.2: Leave "Domain to join:" as it is - "DISD-AD.LOCAL" <br>
6.3: Choose the drop down for "Organizational Unit" and select the correct OU for the device. <br>
<img width="1189" height="777" alt="Screenshot 2026-04-29 150344" src="https://github.com/user-attachments/assets/77424ed1-09aa-438b-98b6-c1abb2248ffa" />
<br> 6.4: Once you have named the device and chosen an OU leave the rest of the settings alone - PLEASE DO NOT TOUCH THEM <br>
6.5: Press Next!

***

## 7. Applications
<img width="1168" height="774" alt="Screenshot 2026-04-29 151956" src="https://github.com/user-attachments/assets/c95e296c-d3aa-4874-95a0-93453a8868b9" />
<br> 7.1: Choose the applications you would like to install. <br>
7.2: Please note: Some applications are not allowed on student machines. Please be careful when selecting applications. <br>
7.3: Press Next

***

## 8. Finish
<br> 8.1 The computer will proceed with installation. From this point on you shouldn't have to do anything. You can expect to see the computer go through the installation process, it will then launch windows and bring up the "Installation Progress" dialog box. After some time it will bring up a warning that says the computer is going to reboot in 60 seconds. This means the base installation is finished and the computer will then restart and pull the requested applications from the PDQ Deployment Server (This will not require any further steps on your part). 
<img width="1174" height="782" alt="Screenshot 2026-04-29 152209" src="https://github.com/user-attachments/assets/648c06e1-6fda-4d79-bb8b-c2878383bef5" />
<img width="941" height="634" alt="Screenshot 2026-04-29 155758" src="https://github.com/user-attachments/assets/ff92cb15-1ac8-4c75-865c-55747fa60dd2" />
<img width="943" height="615" alt="Screenshot 2026-04-29 155857" src="https://github.com/user-attachments/assets/24a906aa-0c1b-4ca5-91f4-4df072f8d071" />

***

## 8.1a: Sit back, relax, and go enjoy your summer (LOL)
![alt](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExYXVpMG12MWhxaTF6N2g3dTlzZ2VmbTR3MGV1Nmt6MHptYXk0MXpkaCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/VbnUQpnihPSIgIXuZv/giphy.gif)
![alt](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExZzN5am9wcWE1Yjk4OXJnbzRsMDUycmp3Mmt0anBkamNpMzFjeXEyNCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/WpLulXQaBngialcg5j/giphy.gif)

***