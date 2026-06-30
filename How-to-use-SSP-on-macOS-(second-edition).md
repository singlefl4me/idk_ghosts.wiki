![Screenshot 2024-06-14 at 2.53.23 AM.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/Screenshot%202024-06-14%20at%202.53.23%20AM.png)
# How to use SSP on macOS

This tutorial will go over the process of using Homebrew and ~Wineskin~ ~Kegworks~ Sikarugir to install SSP on macOS versions 12 and up. (may also apply to 10.15 - 11)

***

### 1. Homebrew

Download [Homebrew](https://brew.sh/) by copying the line of code on the website into a terminal window and pressing "enter". You may be prompted to enter your password at some point during the installation.

![step1.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step1.png)

***

### 2. Sikarugir

Download [Sikarugir](https://github.com/Sikarugir-App/Sikarugir) using the same method to download Homebrew; copy the line of code under “How to install”, paste it into the terminal window and press "enter". Homebrew should install Sikarugir successfully after a few minutes. You may be prompted to enter your password for this installation as well.

![step2_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step2_new.png)

***

### 3. Sikarugir Creator

Open the Sikarugir Creator app. This will be used to create a wrapper for SSP to run. Creating the wrapper consists of the following:

   - Download the latest template version
   - Click on the “Change” button to select a Wine engine
   - Click on the “Create” button to create the wrapper

Then enter the name you would like to save it as and the location you would like to save it in.

![step3_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step3_new.png)

***

### 4. Install Fonts

Once the wrapper has been created, click “Launch” to start the wrapper application. Since the executable hasn’t been installed to the wrapper yet, it will first open the configuration window. Before installing SSP, you will need a Japanese font in order for the text to display properly

Click on “Winetricks” to open the WInetricks config window and select the “fakejapanese” package under “Fonts”, then click “Run” to install the package. After the font is installed, close the Winetricks window to return to the main config menu.

![step4_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step4_new.png)

***

### 5. Install SSP

Download [SSP](https://ssp.shillest.net/) by clicking the "Complete Install Package" on the left. It should be the button closest to the top of the page.

![step5_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step5_new.png)

Go back to the Sikarugir config window and click "Install Software". On the next window click "Choose Setup Executable". Locate the folder the SSP setup downloaded to and select it.

![step5_2_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step5_2_new.png)

Click “Yes” on the SSP Installer window to proceed to the main SSP Install wizard. You can choose to change the settings listed here, though you may not need to. Click “Install” to install SSP into the directory listed. After the installer finishes, SSP should automatically start up.

![step5_3_1_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step5_3_1_new.png)

***

### 6. Install Ghosts

You can now begin installing Ghosts. For beginner users, this guide recommends installing [SSP Angel](https://ukagaka.zichqec.com/ghost/ssp_angel), as it contains helpful tips about the many functions of SSP as well as a general reference for how to use the program.

Go to the GitHub page through the download link and click on the .nar file at the bottom of the page. Once it's done installing, simply drag and drop the file onto the ghost you have open.

![step6_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step6_new.png)

Switch to them by right-clicking the ghost, going to the "Change Ghost" option, and clicking on "SSP Angel" in the expanded list. This step can be repeated with any ghost, shell, balloon, or plugin you want SSP to install.

![step6_2_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step6_2_new.png)

 * Once you have the ghost installed, close the program. Sikarugir may prompt you to locate the proper executable path to be able to launch SSP. This can be chosen in the drop down menu.

![step6_3_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step6_3_new.png)

Save your Sikarugir wrapper to the dock by searching for it in the finder and dragging it to the dock. This wrapper can be used to run SSP at any time.

![step6_4_new.png](https://github.com/singlefl4me/singlefl4me/blob/main/img/steps/step6_4_new.png)

You can now use SSP on your Mac!

 Notes:
 * Baseware features should work (updates, hotkeys, collisions, etc.) but ghost-specific features may not (window detection, saori/plugin-specific functions, os information) If a ghost has these functions specified somewhere (ex: in the readme), you may need to turn these off yourself.
