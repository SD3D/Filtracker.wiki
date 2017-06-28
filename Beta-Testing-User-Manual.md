# Filtracker Plugin Beta Tester Manual

**Revised May 18, 2017**

## An Octoprint plugin to help track material inventory and optimize print settings in the cloud.

**System Requirements**

* Raspberry Pi3
* RaspiCam v2
* Micro SD card (minimum 2Gb capacity)
* Octopi 0.13 (stable) OS image
* Octoprint 1.3.2 or higher
* Internet connection
* 3D printing filament
* FFF 3D printer (compatible with Octoprint)

_By participating in beta testing and installing the beta release of the Filtracker plugin, you agree to share plugin usage data with SD3D._
___

### Contents:

1. [Install Plugin](https://github.com/SD3D/Filtracker/wiki/Beta-Testing-User-Manual#step-1-install-plugin)
2. [Setup Wizard](https://github.com/SD3D/Filtracker/wiki/Beta-Testing-User-Manual#step-2-setup-wizard)
3. [Plugin Configuration](https://github.com/SD3D/Filtracker/wiki/Beta-Testing-User-Manual#step-3-plugin-configuration)
4. [Issuing QR Codes](https://github.com/SD3D/Filtracker/wiki/Beta-Testing-User-Manual#step-4-issuing-qr-codes)
5. [Setting Up Material Profiles](https://github.com/SD3D/Filtracker/wiki/Beta-Testing-User-Manual#step-5-setting-up-material-profiles)
6. [Using the Plugin](https://github.com/SD3D/Filtracker/wiki/Beta-Testing-User-Manual#using-the-plugin)
7. [Scanning QR Codes](https://github.com/SD3D/Filtracker/wiki/Beta-Testing-User-Manual#scanning-qr-codes)
8. [Profile Matching & Automatic Slicing](https://github.com/SD3D/Filtracker/wiki/Beta-Testing-User-Manual#profile-matching--automatic-slicing)
9. [Troubleshooting](https://github.com/SD3D/Filtracker/wiki/_new#troubleshooting)
___

### Step 1. Install Plugin
Start by selecting the “Get More…” button from within the plugin manager section of the Octoprint settings.
Copy the [latest Filtracker Release](https://github.com/SD3D/Filtracker/releases/latest) source code URL (scroll to the bottom of the latest release page and right click to copy link address from the .zip file listed under source code) and paste it into the “...from URL” text box and click the install button. 

![Installation button](http://www.sd3d.com/wp-content/uploads/2017/06/copylinkaddress.png)

![Installation button](http://www.sd3d.com/wp-content/uploads/2017/05/filtrackerstep1.png)

![Installation button](http://www.sd3d.com/wp-content/uploads/2017/06/fromurl-3.png)

Wait for the plugin to finish installing before continuing.

___

### Step 2. Setup Wizard
Once the plugin has been installed, the system will prompt you to restart Octoprint. Hit restart and wait for the UI to come back up.
When the screen refreshes itself, you should be greeted with the setup wizard dialog. Set your desired infill for automatic printing and click the install dependency packages button to proceed. 

![Install Dependancies](http://www.sd3d.com/wp-content/uploads/2017/05/installdependencies.png)

**NOTE: This step may take several minutes depending on your system configuration. Do not touch anything until you receive a prompt that the install has completed successfully. If you terminate this step prematurely, the plugin will not function properly.**

![Install Complete](http://www.sd3d.com/wp-content/uploads/2017/05/filtrackerinstallcomplete.png)

Once you see this dialog box pop up, that means the dependencies have been successfully installed for the plugin to function properly. Hit Ok and then Finish within the Setup Wizard to continue. 

___

### Step 3. Plugin Configuration
Proceed to the Filtracker plugin settings section and **ensure that both “Cloud Mode” and “AutoPrint Mode” are selected**. This will allow the plugin to download optimized profiles for your configuration and automatically print uploaded STL files with those optimized settings.

![Plugin Settings](http://www.sd3d.com/wp-content/uploads/2017/05/filtracker-settings.png)

Also make sure to **set your desired layer height and infill percentage** for the AutoPrint capabilities. You can update these default values at any time, but they both need to be populated for the plugin to function properly.

Next you need to **ensure your printer profile is configured properly**. It must include the properly named printer make and model. The example below is properly filled out with the printer make in the name field (ie. German RepRap) and model name in the model field (ie. X400). The identifier field should be left untouched, saving the auto formatted data based on the printer make (ie. german_reprap). If the identifier field says _default, you will need to make a new profile such that the identifier reads the printer make in lowercase and without any spaces. 

![Printer Profile](http://www.sd3d.com/wp-content/uploads/2017/05/printerprofile.png)

Also **make sure that the currently configured nozzle diameter is entered accurately** within the printer profile under the “Hotend & extruder” tab. Now ensure this properly configured printer profile is marked as your default printer profile and restart octoprint. Once the server restarts and the UI refreshes, you should now see the properly formatted printer make and model in the upper right hand corner of the screen next to the settings icon:

![Printer Make and Model](http://www.sd3d.com/wp-content/uploads/2017/05/makemodel.png)

**Congratulations!** The Filtracker Plugin is now configured for use on your printer. 

Now it’s time to generate your first QR code to scan into the system. During the beta testing phase, users will be required to issue their own QR codes in order for their material to be properly tracked by the Filtracker plugin. The QR code generation process will be covered in the next section.
___

### Step 4. Issuing QR Codes
Issuing QR codes that are compatible with the Filtracker system is simple. Just, navigate to the [Material QR Code Generator](http://www.sd3d.com/mat-qr-db/) and fill out the form with the proper material selections. During the beta testing phase, all material QR codes are free. Apply the discount code BETA100 before hitting submit. During beta testing you may only submit one QR code at a time. 

Once you hit submit, check your email for the issued QR code that corresponds to the material selection you submitted. The ten digit link provided in the email is the material unique identifier (MUID) issued with your QR code (you will need to reference this MUID in step 5). 

Click on the link and print out the QR code so that it measures at least 30mm on its edges. Cut out the QR code and use glue stick or tape to affix it to your spool. Double sided tape works great.

___

### Step 5. Setting up Material Profiles

Material profiles may be set up using the standard CuraEngine plugin provided with Octoprint. It is important to name the material profiles appropriately for them to be associated with the correct QR codes. 

When you upload your .ini files, make sure the identifier matches the first seven digits of the MUID issued with your QR code. This will associate the material profiles with the appropriate material spools once they are scanned. 

**For example: if the issued MUID is A1700AA000, the profile identifier should be set to A1700AA**. Repeat steps 4 and 5 for each material you load onto the printer.

___

### Using the Plugin
Now that the plugin is configured, it is time to start actually using it to streamline your printing process. The stable features to explore in the beta version of the plugin include:

* Filament inventory tracking: returns real-time filament length remaining along with various information about the material that is currently loaded

* Pre-emptive filament runout alerts: Know whether or not you will run out of filament before the print actually starts
Requires user confirmation if filament runout is imminent for the upcoming print

* Automatic material profile matching: Finds a matching material profile stored locally for automatic slicing within CuraEngine based on the currently loaded spool (MUID)

* Automatically slices and prints with the correct material profile for whichever spool was most recently scanned/loaded into the printer.

Additionally, there are some experimental features you can check out if you are feeling brave (note that these features may not work properly during beta testing due to lacking data on your machine configuration):

* Cloud profile optimization: If a matching profile cannot be found locally, the system will download an optimized material profile based on historic performance analytics specific to your printer configuration. 

___

### Scanning QR Codes
To get started, simply scan the QR code for the material you would like to print with. Press the “scan QR” button within the controls tab and make sure the QR code appears to be fully visible and clear within the webcam stream. You should receive a notification like this in the upper right corner of the screen if you have setup everything properly:

![Scan Successful](http://www.sd3d.com/wp-content/uploads/2017/05/QRCodeScanned.png)

If you have not yet set up a profile for this material, you will receive a message alerting you that a matching profile could not be found and prompting you to set up a profile for the loaded material. 

Once the scan has captured the QR code data and found a matching profile, upload your desired STL (make sure it is saved in the desired printing orientation before uploading).

___

### Profile Matching & Automatic Slicing
Once you upload an STL, the system should automatically slice the STL with the correct material profile and start the print. The system will first look for a localized profile match and if it can’t find one, it will search the cloud for the best matching profile for the machine and material combination being used. 

When looking for a material profile in the cloud, the system will utilize the Printer Profile data to find a match. Therefore, It is important for you to keep the printer profile (Octoprint Settings -> Printer Profiles) up to date with accurate data to provide a good match when the system is looking for a matching profile from the cloud (as noted previously, cloud profile matching may not work well during beta testing due to lacking data on your printer configuration).  

Using this workflow, you can set up as many profiles as you will ever need and switch between materials seamlessly without ever having to manually slice your models again! The remaining filament length will be stored on the network and retrieved whenever the QR code is scanned, allowing you to swap between multiple spools and printers without ever losing track of the remaining length on the spool. 

___

### Troubleshooting
Please note that if your internet connection gets severed for long periods of time and you switch spools during the connection outage, the filament lengths stored may become inaccurate. You will receive an alert if Filtracker is unable to connect to SD3D servers. If you receive this alert please reestablish an internet connection before continuing. If your internet connection is established but you are still getting an error, please contact our engineering team for support.
Make sure to check out all the beta features listed above and provide as much feedback as possible. Our engineering team would love to hear from you!
