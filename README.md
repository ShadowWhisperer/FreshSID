> [!CAUTION]
> This has been tested on over 40 systems. 2 of them would not boot after running this (BSOD).
> I recommend running this, before adding / deleting files from the newly cloned system.
> System restore does not fix this. You will need to re-do the imaging process.
> 
> - Only works on **Windows 11**.  
> - Will not work if machine needs to restart for updates.
<br/>  

Having 2+ cloned machines on the same network breaks Windows file sharing.  

Sysprep fixes this by regenerating the SID, but it has two issues:  
 - It can fail due to conflicting AppX packages (It finds them but won't remove them)  
 - It boots into OOBE on reboot, locking you out of your local account and your remote session  

<br/>  
This scirpt handles both issues. It removes problem packages automatically, resets the SID, and skips OOBE.<br/>  
  
<br/>
Run the script as Admin. If Sysprep has an error, press okay. The script will check the log for package issues and try again.  

<br/><br/>  
[Direct Download](https://github.com/ShadowWhisperer/FreshSID/releases/latest/download/FreshSID.bat)  
