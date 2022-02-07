# Preparation

**In order to troubleshoot potential ElvUI performance issues you need to prepare a few things first.**  

1. Enable Blizzards CPU profiling with the following chat command `/console scriptProfile 1`  
2. Temporary disable other AddOns and reload the UI using the following chat command `/edebug on`  
3. Confirm the "You are using CPU Profiling" Pop-Up window by clicking on **Continue**  

# Official ElvUI modules

* ElvUI is only **ElvUI** and **ElvUI OptionsUI** if you look in your AddOn list ingame  
* Everything else starting with **ElvUI** in the name is 3rd party and not related to us
* Just because you notice a performance gain by disabling ElvUI it doesn't confirm its an actual ElvUI issue
* Other plugins which hook into ElvUI will also be disabled if you disable ElvUI

# The process and how it works

**You will need the most recent development build of ElvUI and the plugin ElvUI_CPU (both linked below)**  

1. Download and install the ElvUI development build and the ElvUI_CPU plugin (for help see our Install guide in the sidebar)  
2. Follow the 3 steps mentioned in the **Preparation** section of this page  
3. Open up the profiling window using the following chat command `/ecpu`  
4. Start collecting data by clicking on the button bottom left before pulling the boss encounter  
5. Finish the boss encounter and stop the data collection by clicking on the button bottom left  
6. Upload 2 screenshots of your results in our discord channel #elvui-performance  
7. Make sure one of them is sorted by `calls/sec` and the other one by `time/call`  

# Download links

[#1 ElvUI Development Build](https://github.com/tukui-org/ElvUI/archive/refs/heads/development.zip)  
[#2 ElvUI CPU plugin](https://github.com/Resike/ElvUIDev/archive/refs/heads/master.zip)  