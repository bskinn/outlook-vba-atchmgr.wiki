In order for Outlook to be able to run the add-in macros, the security settings must be changed. Outlook can only run VBA macros that are manually installed (as done in [Step 1](https://github.com/bskinn/outlook-vba-atchmgr/wiki/Installation-(1)-Import-Code-Modules)), so there are fewer risks compared to Word and Excel. There are still risks, however. So:

 > **Only change this security setting to proceed with installation if you trust the source of the VBA code you're going to run.**
 > 
 > **In this case, that would be *me*. (Hi!)**

 1. Go to `File` > `Options`  
*(click any image for a larger version, if available)*

[![File > Options](http://i.imgur.com/U1oG5Njm.png?1)](http://i.imgur.com/U1oG5Nj.png?1)

 2. Select the `Trust Center` pane and click `Trust Center Settings...`

[![Nav to Trust Center](http://i.imgur.com/KepMhLCm.png)](http://i.imgur.com/KepMhLC.png)

 3. In the `Macro Settings` pane, select either `Notifications for all macros` or `Enable all macros`

[![Macro Settings](http://i.imgur.com/etxR77Ym.png)](http://i.imgur.com/etxR77Y.png)

With `Enable all macros`, the add-in functionality should be available at all times with no further actions needed. With `Notifications for all macros`, a security dialog will appear at least once per Outlook session, to confirm that the macro functionality should be enabled:

[ ![Security dialog](http://i.imgur.com/5S29LeEm.png)](http://i.imgur.com/5S29LeE.png)


 [ **Prev:** [Add Library References](https://github.com/bskinn/outlook-vba-atchmgr/wiki/Installation-(2)-Add-Library-References) | **Up:** [[Installation]] | **Next:** [Create Ribbon Buttons](https://github.com/bskinn/outlook-vba-atchmgr/wiki/Installation-(4)-Create-Ribbon-Buttons) ]