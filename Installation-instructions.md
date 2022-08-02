## SETUP LAPTOP   
### Goal: get a typical Windows 10 environment running on the laptop
1. This step, and parts of the rest of the installation instructions, require an internet connection
2. Follow the on-screen instructions to setup Windows 
3. It will ask for an existing Microsoft Account or to create one; I don't think there's a way around having to enter this. Later on, once the computer is setup, you can visit the Account Settings and "convert to local account" to decouple the computer from the Microsoft Account. In this same area the password can be removed so that the computer can be logged in to without a password.

## INSTALL XAMPP
### Goal: install a webserver on the laptop
1. Open Microsoft Edge, google search for "XAMPP" .. click the first result
2. On the XAMPP page, click the "XAMPP for Windows" download -- let automatically download
3. Windows won't let the app install on its own, due to the default "S mode" .. follow the on-screen instructions
   to download the disable S mode app from the Microsoft Store (you may need to click 'learn more >' to get to the disable S mode app).. once it is downloaded, S mode will be turned off 
4. Back in Microsoft Edge, click on Edge's upper-right menu, then Downloads .. double click on the XAMPP download
5. Follow the XAMPP installer instructions
6. At some point Windows will pop up a screen asking for Firewall settings for XAMPP .. click both checkboxes ON (private
   and public) then click "Allow Access" .. AND/OR .. XAMPP will display an alert that User Account Control (UAC) is on and needs to be turned off. If this latter message, make a note of this to come back to.
7. Once installed, XAMPP will automatically open its control panel .. go ahead and close this
8. Click to open an Explorer window (in the taskbar), then navigate to "This PC" -> "Local Disk (C:)" -> "xampp"
9. Click to open the "php" folder, then find and open "php.ini" (it should open in Notepad) .. Windows may be hiding file extension (e.g., ".ini") so that the files only show up as "php". If this is the case, click on the "php" file that says "Configuration file" as its type .. Once editing the file, enter "Ctrl-F" (find) and search for "post_max_size" which will be on a line on its own and should have a default value of "post_max_size=8M" .. change this to "post_max_size=256M" .. then, do the same for "upload_max_filesize" changing its value to "upload_max_filesize=256M" .. save the file and close
10. Back in the Explorer window, go back one folder (to the "xampp" folder) then right-click on "xampp_control.exe" (if ".exe" is hidden, right-click on the Application) and click "Run as administrator" .. this will re-open the control panel in administrator mode
11. With administrator mode active, there will be checkboxes on the far left that can be clicked on (green) and off (red), to run their programs as services ... click the checkboxes next to Apache and MySQL to ON (run as a service)
12. Close the control panel and restart windows
13. Once restarted, head back to Edge then type in "localhost" into the browser bar, this will now bring up the Xampp info page. If it doesn't, it means that Apache and MySQL aren't running as a service from the previous steps: INSTRUCTIONS COMING SOON.
14. Due to some inconsistencies with Microsoft Edge, it's best to move forward with Chrome. You can google search for 'chrome' and download it, and set it as the default browser.

## INSTALL QUESTIONNAIRE SOFTWARE
### Goal: Install the Questionnaire software so that it is available at "localhost" in the web browser
1. Open up an Explorer window then in the left-side menu click "This PC" > "Local Disk (C:)" > "xampp"
2. Inside the "xampp" folder will be a "htdocs" folder, open this up, delete everything inside of it, then copy the contents of the USB drive into it. The result should be that the "htdocs" folder has three folders inside of it: "dashboard", "questionnaire", and "uploads", and two files, "index.php" and "ourdataindigenous.sql"
3. Right-click the "uploads" folder and click "Create shortcut", then move the new shortcut folder to the desktop (this will make it easier to get to the uploads folder later on, for example to find the ZIP file that the export feature produces)
4. In Chrome, head to http://localhost/phpmyadmin
5. In phpMyAdmin, click the "Databases" tab, then create a new database named "ourdataindigenous"
6. After the new database is created, phpMyAdmin will land you in the new database's "Structure" tab ... go ahead an click the "Import" tab ... in the Import tab, choose Browse (or Choose File, depending on the browser... the goal is to open a file) and select "covid19indigenous.sql" from the C:\xampp\htdocs folder ... then click "Go" at the bottom of the page ... this will load the database structure, which you will see on the left
7. In Chrome, open a new tab and enter "localhost" as the URL .. you should see the questionnaire load! 
8. Head to http://localhost/dashboard/pages .. this is the Dashboard!  Bookmark and create shortcut links on the Desktop.

## SETUP ROUTER
### Goal: Configure the router so that any connected device can enter "survey.ca" into their web browser and it will bring up the Questionnaire
1. Download the Tomato firmware file: [Tomato_1_28.zip](https://sourceforge.net/projects/tomatofirmware/files/tomato/1_28/Tomato_1_28.zip/download) (Tomato) or [freshtomato-E3000USB-NVRAM60K_RT-N5x-MIPSR2-2022.3-Big-VPN.zip](https://freshtomato.org/downloads/freshtomato-mips/2022/2022.3/K26RT-N/Linksys%20E-series/freshtomato-E3000USB-NVRAM60K_RT-N5x-MIPSR2-2022.3-Big-VPN.zip) (Fresh Tomato attempt 1) or [freshtomato-E3000USB-NVRAM60K_RT-N5x-MIPSR2-2022.3-VPN.zip](https://freshtomato.org/downloads/freshtomato-mips/2022/2022.3/K26RT-N/Linksys%20E-series/freshtomato-E3000USB-NVRAM60K_RT-N5x-MIPSR2-2022.3-VPN.zip) (Fresh Tomato attempt 2) ... it's a ZIP file containing many files inside of it, you'll want to open it up and look for the filename that matches the router's model number -- e.g., "WRT54G_WRT54GL.bin" or "WRT54GS.bin" -- then take that file and move it itself to the Downloads folder ... meaning, you want to move the appropriate file out of the ZIP file and into the Downloads folder so you can access it below
2. Connect to the router (it'll be an open network named "linksys" (old routers) or "CiscoNNNNN" (new routers))
3. In Chrome, head to the URL 192.168.1.1, this will bring up the linksys control panel. Login with a blank/empty username and the password "admin".
4. Click on "Administration" > "Firmware Upgrade", then choose the firmware file from step 1, in the Downloads folder, to upload into the system
5. Click Update and the system will install the new firmware and reset, which will take about a minute
6. Once finished, in Chrome, head back to 192.168.1.1 ... it will likely ask for a new username and password, which is "admin" for *both* the username and password (Tomato) or "root"/"admin" (Fresh Tomato)... once logged in now the control panel will be completely different (themed red and named "Tomato")
7. Click "Basic" > "Network" and at the bottom change the "SSID" to "ourdataindigenous" and "security" to "disabled"
7. Click "Status" > "Device List" and find your computer in the list, and make note of its IP address (something like, "192.168.1.138") for use in Step 8. Now find the tiny little "[static]" link, in gray, just underneath the MAC Address, and click it. On the new page, click the 'Add' button then click "Save" at the very bottom of the page.
8. Click "Advanced" > "DHCP / DNS", then, in the big "Dnsmasq" text box enter the following (replacing the IP address with the one from above):  
`local-ttl=1`   
`address=/survey.ca/192.168.1.138`   
9. Click save then open up a new browser window .. enter "survey.ca" as the URL and you should see the questionnaire load!

## CONNECTING OTHER DEVICES
### Any device can connect to the router and enter "survey.ca" to take the questionnaire
1. Now, with everything setup, any device, such as a tablet or phone can connect to the questionnaire
2. In the device, head to network settings and find the "covid19indigenous" router in the list, and connect
3. Once connected, in the device's web browser, enter "survey.ca" and the questionnaire will load!
### If entering "survey.ca" doesn't work, try disabling the laptop's firewall settings
1. Click on the internet icon in the bottom right of the screen... a list will appear... find "ourdataindigenous" and click on properties
2. A new window will open... in this window under "Network Profile" click the checkbox next to private
3. Underneath there is a link that says "configure firewall and security settings", click it
4. A pop up window will appear, click yes... a new window will appear... in this new window turn "Private Network" to off.
  
## ACCESSING THE DASHBOARD   
### The Dashboard is where questionnaire results are accessed
1. Simply head to this URL in your browser: [http://localhost/dashboard/pages](http://localhost/dashboard/pages)
2. For ease of use, you can bookmark both the Questionnaire ([survey.ca](survey.ca)) and the Dashboard (http://localhost/dashboard/pages) in your browser