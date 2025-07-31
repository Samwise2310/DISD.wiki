# This guide will walk you through how resolve an issue with the Dell Pro Slim QCS1250 Desktops when connecting to the IFPs.

1. Login as Administrator
2. Launch the "Intel Graphics Command Center" software
<img width="500" height="525" alt="Screenshot 2025-07-30 205857" src="https://github.com/user-attachments/assets/60b24d6a-dc1a-4127-a11f-48cb428e8988" />

3. Make sure the IFP is turned on a set to the correct input
4. Go to the 'Displays' tab on the left side of the program (1 on image 2)
5. Choose the IFP (Should be display 2, you can 'Identify' to verify which monitor) (2 on image 2)
6. Scroll down and change the color format to YCBR_420 (3 on image 2)
<img width="1305" height="977" alt="Screenshot 2025-07-30 210522" src="https://github.com/user-attachments/assets/4b659889-6d41-4e85-9448-7999bf539a74" />

# Desktop should start displaying to the IFP!

******
## If this does not work, proceed with the following steps
* Go to Add or Remove Programs (Apps>Installed Apps)
* Search "Intel"
* Remove the "Intel Graphics Software" version 25.26.1602.0
<img width="1060" height="832" alt="Screenshot 2025-07-30 211837" src="https://github.com/user-attachments/assets/913e67ea-0419-4c6f-af15-382c0ba29874" />

******
# If you need to setup/calibrate the touch of the IFP visit [this guide](https://github.com/Samwise2310/DISD/wiki/Setting-up-touch-input-on-an-IFP). 