# Installer for Windows

## Flutter SDK - open-source UI software development application for app development

https://docs.flutter.dev/get-started/install/windows

### Environment Set Up Windows
1. Find your computer’s %HOME% folder for your user account
2. Install the latest version of Flutter SDK from the link above.
3. Unzip the file in the current location, which will automatically create a flutter/ directory, and Move it to the %HOME% folder.
4. Update environment Path
   - From the Start search bar, enter ‘env’ and select Edit environment variables for your account
   - Select the Path variable and click Edit. then click Browse, then select the %HOME%/flutter/bin.
   - if no path found click New click New and type Path as the variable name with exact capitalization. Then click the Browse Directory button and select 
     the %HOME%/flutter/bin folder
5. Run Flutter Doctor.

## Android Studio Emulator - Emulator set up for application visual graphics
 
https://developer.android.com/studio
https://docs.flutter.dev/get-started/install/windows#set-up-the-android-emulator

### Steps for Set up 
1. Download Android Studio from the link above
2. Run Android Studio and go through setup. Set new project as empty activity.
3. Follow all of the instructions in the “Set up Android emulator” for flutter.
4. Open the Tools menu and select SDK Manager
5. Select SDK Tools, and check the box next to “Android SDK Command-line Tools (latest)” and “Google USB Driver”. Finish the installs.
6. Run Flutter doctor to confirm install

## Visual Studio Code  - Dart coding environment

https://code.visualstudio.com/

https://docs.flutter.dev/get-started/editor?tab=vscode

https://docs.flutter.dev/get-started/test-drive?tab=vscode

### Steps for Set up 
1. Download VS Code 
2. Follo flutter VS Code Integration from flutter link.
3. Create a folder in your %HOME% directory
4. Test your System by following the link and following flutter Test Drive instructions.

## Google Firebase Tools set Up - Database 

https://console.firebase.google.com/u/0/

https://github.com/coreybutler/nvm-windows/releases

https://firebase.google.com/docs/flutter/setup?platform=android

### Steps for Configuration
1. Create a Google Firebase Account
2. Download Node.js from GitHub link nvm-setup.exe file. Install using the default settings.
3. Open a Command Prompt/Powershell/Terminal and run nvm install lts to download.
4. type nvm use xx.yy.zz
5. Run the commend "npm install -g firebase-tools"
6. In the Command Prompt run firebase login. Log in with your Google Firebase credentials
7. In the Terminal/Command Prompt, run the command "dart pub global activate flutterfire_cli".
8. Edit your Path:
   - Hit the Windows key and type ‘environment’. Select the “Edit the system environment” option.
   - Click the “Environment Variables” button at the bottom.
   - Select the ‘Path’ variable and click Edit.
   - Click the ‘New’ button and then the ‘Browse’ button.
   - In the Browse for folder, go to This PC/Windows (C:)/*YourLogin* (e.g., laymanl)/AppData/Local/Pub/cache/bin. Hit “Ok” to close out these screens.
9. Restart VS Code.

# Domain Model

![image (19)](https://user-images.githubusercontent.com/122915349/220804702-216f8dbb-4479-4af4-9386-4366380337cc.png)



# Component Diagram

![component diagram](https://user-images.githubusercontent.com/122915349/219249443-4cf90c4f-508a-4338-af41-5f575ea4eb9e.jpg)





