# This guide will walk you through how resolve an issue with the Dell Pro Slim QCS1250 Desktops when connecting to the IFPs.

1. Login as Administrator
2. Go to Add or Remove Programs (Apps>Installed Apps)
4. Search "Intel"
5. Remove the "Intel Graphics Command Center" (This is a deprecated version of the "Intel Graphics Software" and can cause some issues, so it is best to remove it before moving on to the next steps)
<img width="1212" height="946" alt="uninstall_intelGraphicsCommandCenter_withOverlay" src="https://github.com/user-attachments/assets/96cf574f-beb5-4c33-b834-a5146321307f"/>


6. Make sure the IFP is turned on a set to the correct input
7. Launch the "Intel Graphics Software"
<img width="791" height="799" alt="launch_intelGraphicsSoftware_withOverlay" src="https://github.com/user-attachments/assets/b79dea5c-1d07-4119-af2b-182f7aeebfd4" />

8. Go to the 'Displays' tab on the left side of the program (1 on image 3)
9. Choose the IFP (Should be display 2, you can 'Identify' to verify which monitor) (2 on image 3)
10. Scroll down and change the color format to YCBR_420 (3 on image 3)
<img width="1305" height="977" alt="Screenshot 2025-07-30 210522" src="https://github.com/user-attachments/assets/4b659889-6d41-4e85-9448-7999bf539a74" />

# Desktop should start displaying to the IFP!

******
# If the computer does not have the "[Intel Graphics Software](https://apps.microsoft.com/detail/9P8K5G2MWW6Z?hl=en-us&gl=US&ocid=pdpshare)" then you can go to the Microsoft Store to install it. 

******
# If you need to setup/calibrate the touch of the IFP visit [this guide](https://github.com/Samwise2310/DISD/wiki/Setting-up-touch-input-on-an-IFP). 