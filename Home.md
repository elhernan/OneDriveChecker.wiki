#OneDriveChecker

If you find yourself banging your head against your keyboard when syncing with OneDrive (especially on mac), here's something that might help.

* If the "View Details" window opens up extremely large and cpu usage goes through the roof you *might* get away with alt+clicking where the green (zoom) button is on the window.
* You might also be able to capture a screen shot of the huge window by hitting [CMD]+[Shift]+[4] and then hitting [Space] this captures a window, click on the "View Details" monstrosity and wait a while (in my experience my windows were about 400,000 pixels wide and 400 high, so it will take a few moments). Doing this will probably show you which files are causing trouble.
* You might also benefit from checking out the OneDrive logs. They are located in: 
     /Users/<username>/Library/Containers/com.microsoft.OneDrive-mac/Data/Library/Logs/Personal/ 

     Sort them by newest.
     Open a Terminal window, write "tail -f " (without quotes) and drag the newest .log file in the folder.
* OneDrive-ERR log files have a repeating pattern: 

         SyncClientStatus.mm(141),0,0,ERR,flags:0, ftD:0, ftU:0, ctS=0, ctP=0
     From what I've seen:

     ftD = files to Download, ftU = files to Upload, ctS = ? to Scan, ctP = ???

     flags does change according to what is happening but I'm clueless about what they might mean.
    