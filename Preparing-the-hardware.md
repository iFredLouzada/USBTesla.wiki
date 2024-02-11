<h2>Preparing the Raspberry Pi</h2>

<p>Download and install Raspberry Pi Imager to your computer - https://www.raspberrypi.com/software/ </p>
<img width="688" alt="pi1" src="https://github.com/iFredLouzada/USBTesla/assets/1254565/c286cef3-3865-4e26-8e26-22bde1d82728">
<p>Launch Raspberry Pi Imager</p>
<p>Plug your Micro SD card into your computer's card reader.</p>
<p>Click 'Choose device' and scroll to select 'Raspberry Pi Zero' (this covers Zero, Zero W, and Zero WH).</p>
<img width="687" alt="p2" src="https://github.com/iFredLouzada/USBTesla/assets/1254565/775ce1b3-7dbc-48a9-ac8e-75aa599a9385">
<p>Click 'Choose OS'. </p>
<p>Click Raspberry Pi OS (Other) and then 'Raspberry Pi OS Legacy 32 bit lite' – no need for a graphical interface and extra software.</p>
<img width="688" alt="p3" src="https://github.com/iFredLouzada/USBTesla/assets/1254565/7b45b4da-12b4-499a-83b4-163b25c8fcaf">
<img width="687" alt="p4" src="https://github.com/iFredLouzada/USBTesla/assets/1254565/54c71283-6d13-4c35-a68f-069962c8aaec">
<p>Click on 'Storage' and carefully select your MicroSD card from the list. Watch out for the USB symbol indicating an external device. Choose wisely to avoid any mishaps!</p>
<img width="690" alt="p5" src="https://github.com/iFredLouzada/USBTesla/assets/1254565/17ae5029-a785-4d8e-b8f6-8e94b2171885">
<p>After clicking NEXT, the Imager will ask if you want to customize the OS. Hit 'EDIT Settings'</p>
<img width="688" alt="Screenshot 2024-01-23 at 7 43 24 PM" src="https://github.com/iFredLouzada/USBTesla/assets/1254565/a0163ff0-ec9f-4deb-b57c-17519e08d470">
<p>Hostname: Name it something simple like 'USBTesla' for easy access later.</p>
<p>Username and Password: The defaults are “pi” and “raspberry”, but feel free to set your own for added security.</p>
<p>Wireless LAN Details: Enter your Wi-Fi's SSID and password. Set the Wireless LAN country (mine's CA) and adjust the locale settings to match your timezone and keyboard input.</p>
<img width="543" alt="Screenshot 2024-01-23 at 7 43 51 PM" src="https://github.com/iFredLouzada/USBTesla/assets/1254565/1e99c4be-1b9a-4116-96c6-86f20b48cc29">
<p>Select the Services tab and ensure SSH is enabled</p> 
<img width="547" alt="Screenshot 2024-01-23 at 7 43 59 PM" src="https://github.com/iFredLouzada/USBTesla/assets/1254565/bc03a659-6aff-4d0a-983b-eb36ddcf8896">
<p>Hit 'SAVE' once you're done.</p>
<p>Confirm and Install: Click YES to confirm your custom settings. A warning will pop up about erasing the MicroSD card. Proceed with YES, and the Imager will work its magic. When it's done, it'll let you know it's time to remove the MicroSD card.</p>