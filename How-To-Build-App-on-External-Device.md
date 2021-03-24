## Before you can start debugging on your device, there are a few things you must do:

### 1) On the device, open the **Settings** app, select **Developer options**.
    
If you do not see **Developer options** in the **Settings** app follow these instructions:
1. Open the **Settings** app.
2. (Only on Android 8.0 or higher) Select **System**.
3. Scroll to the bottom and select **About phone**.
4. Scroll to the bottom and tap **Build number** 7 times.
5. Return to the previous screen to find **Developer options** near the bottom.

### 2) Scroll down a little and enable USB debugging. Then keep scrolling to USB configuration and make sure it is set on MTP (Media Transfer Protocol).
(This allows Android Studio to recognize your device when connected via USB, so you can use the debugger and other tools.)


### 3) Setup the Android Debug Bridge (ADB).
1. [Install ADB](https://www.xda-developers.com/install-adb-windows-macos-linux/) if you do not already have it
2. Apply following command in command prompt to use development server functionalities on your physical android device:
```adb reverse tcp:8081 tcp:8081```

### 4) Set up your system to detect your device.
* **Windows:** Install a USB driver for ADB. For an installation guide and links to OEM drivers, see the [Install OEM USB drivers](https://developer.android.com/studio/run/oem-usb.html) document.
   * If you do not find the driver for your device in this link, just google: ```[Device Name] drivers install``` and it should appear.
* **Mac OS X:** It just works. Skip this step.

### 5) Finally, navigate to the **SpotApp** directory in your terminal
With your device connected, you can run: ```react-native run-android```
***
### Common Errors
* If you run into this error: 
``` 
FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':app:installDebug'.
> com.android.builder.testing.api.DeviceException: No connected devices!
```
* Your device may not actually be "connected" to you computer
* To ensure that device is connected to your computer
     * **Windows:**
       1. Navigate to Control Panel
       2. Click on View devices and printers 
       3. Make sure that your device shows up in there.
     * **macOS:** 
       1. From the Apple () menu, choose About This Mac.
       2. Click System Report.
       3. Under the Hardware heading on the left side of the System Information window, click USB.
* You can also run the command: ```adb devices``` again in your terminal to make sure your device is connected to adb.

* If your device is not being recognized at all that means you do not have the correct drivers installed <br>
    * Try this adb fix [guide](https://www.makeuseof.com/tag/android-wont-connect-windows-adb-fix-it-three-steps/)

### If the app boots up on your device but you encounter this error:
```
Could not connect to development server.

Try the following to fix the issue:
...
```
* Ensure your device/ emulator is connected to your machine and has USB debugging enabled – run ```adb devices``` to see a list of connected devices.
* If you’re on a physical device connected to the machine , run ```adb reverse tcp:8081 tcp:8081``` to forward request from your device.
* If still not fixed
   * Try this development server error [guide](https://reactnativecode.com/fix-development-server-error/)

_Written by: Cris Sepulveda (1/25/21)_

***
## Update: How to load the app, with wireless functionality

### How to run the app on your mobile device with the node server:

1.  Open the Settings app.
2.  (Only on Android 8.0 or higher) Select System.
3.  Scroll to the bottom and select About phone.
4.  Scroll to the bottom and tap Build number 7 times.
5.  Return to the previous screen to find Developer options near the bottom.
6.  Turn on USB debugging.
7.  Load the server with "npm run server" in the spot-backend directory.
8.  Run the app with "npm run android" in the main SpotApp directory.
9.  At this point it should load, connect, and work properly.

### To make it work wirelessly:

10. Type "ipconfig" in a command prompt on the computer you're running the node server on.
11. Take note of your computer's IPv4 Address.
12. Open the config.js in the src direcory of SpotApp.
13. In 'http://localhost:3001' replace "localhost" with your IPv4 address from earlier.
14. Save and reload the app.
15. Next, shake your device to open the developer options.
16. Go to Settings->Debug server host & port for device and enter the IPv4 address from earlier with ":8081" at the end. 
    * (Here's an example of how this would look: 192.168.0.47:8081)
17. Press back and shake your device again, then open "Change Bundle Location". 
18. Enter the IPv4 address from earlier with ":8081" at the end. 
    * (Here's an example of how this would look: 192.168.0.47:8081)
19. If the phone doesn't automatically reload, shake the device and press "Reload".
20. You should be able to use the app from here, even if you disconnect it from the USB cable.

(Note: If you want to use the app and node server while connected to USB, you need to change the addresses back to localhost in the config.js file used earlier)
* (Here's an example of how this should look: http://localhost:3001)

_Written by: Lucas Saber (3/23/21)_