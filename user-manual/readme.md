 Please refer to the latest user manual here :  [8-Key Macro Pad User Manual](https://www.eezbotfun.com/en/wiki/8-key-macro-pad-user-manual)

 The EEZBotFun Macropad does more than just map individual keys. It also supports scripting to simulate sequences of keyboard and mouse actions, enabling powerful macro functionality.
 
 So, literally，you can configure your macropad simply by writing scripts. However, not everyone is comfortable writing scripts, and doing so can be tedious. 
 **That's why we provide 3 ways to create and edit scripts.** At their core, all three methods simply generate scripts and store them on the macropad itself.

#### 1. Using Close Source EezBotFun Config APP (Recommended)
   Configuration through the dedicated application is the easiest and recommended method. However, the configuration software is closed-source. 
   <img width="1816" height="1162" alt="Drag To Assign Key Function" src="https://github.com/user-attachments/assets/cf0e62b9-8c20-4397-918c-d34541af8e0d" />
   The dedicated configuration application is available for both Windows and macOS.
   [Download the latest config APP](https://github.com/eezbotfun/8-key-macropad/releases)
   

#### 2. Using An Open-source Web Interface Built With HTML And JavaScript
   Os indepentend, only requirement is that the web browser support USB-Serial. Such as chrome, safari and edge.
   [Official Configuration Website](https://www.itsmartreach.com/eezbotfun/index.html)
   
   The web config is open source, you can host your own. Source files are available at https://github.com/eezbotfun/8-key-macropad/tree/main/web-config
   

#### 3. No Software Or Web Interface Required — Just Edit The Files On The Device's USB Drive
   Write the script then put it under device's scripts folder, that 's all. Refer to [Script Quick Start](https://github.com/eezbotfun/8-key-macropad/blob/main/user-manual/EezBotFun%20Script%20Quick%20Start.pdf).
   
   You can also customise the icon. Refer to [how to cutomize icons](https://www.eezbotfun.com/en/wiki/8-key-macro-pad-icon-customize) 

   *Hint*: After completing the configuration, you can disable the device's USB drive. This is recommended because USB storage devices are not allowed in many workplace environments. Refer to [How to Disable USB Drive Mode](https://www.eezbotfun.com/en/wiki/disable-the-device-s-usb-flash-drive-functionality)



###

### Things Need To Know
   Many advanced features are not available in HID mode alone. They require the companion app to run in the background to work properly.
   
   For details on which features are not supported in HID mode, please refer to: [HID mode limitation ans solution](https://www.eezbotfun.com/en/wiki/HID-Mode)
