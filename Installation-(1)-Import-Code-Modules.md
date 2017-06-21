The first installation step is importing the code modules for the Attachment Manager add-in into Outlook:

 1. Download the most recent release version of the repository (typically at [`master`](https://github.com/bskinn/outlook-vba-atchmgr/archive/master.zip))

 2. Extract the archive to a temporary folder

 3. Load Outlook

 4. Press <kbd>Alt</kbd>+<kbd>F11</kbd> to open the VBA Editor  
    *(click any image for larger version)*

[![Outlook VBA editor main view](https://camo.githubusercontent.com/e896997cc57f0e75b1bf1043f7dae88b5096c668/687474703a2f2f692e696d6775722e636f6d2f4d4169704970766d2e706e67)](http://i.imgur.com/MAipIpv.png)

 5. Right-click somewhere on the tree view of the Outlook VBA project and select `Import File...`

![Import File...](https://camo.githubusercontent.com/970ee392b3ba15c5d4302325a7f4f0d11f7c5f16/687474703a2f2f692e696d6775722e636f6d2f336838763449566d2e706e67)]

 6. Select `AtchHandling.bas`

 7. Repeat steps 5 and 6 for `LinkedFile.cls` and `UFAtchReatch.frm`

Fully expanded, the VBA project tree should now look like this:

![All files imported](https://camo.githubusercontent.com/a0f7ee0d63238feb8cc9f609047783cdf47fc61e/687474703a2f2f692e696d6775722e636f6d2f384353356150332e706e67)


 [ **Prev:** – | **Up:** [[Installation]] | **Next:** [Add Library References](https://github.com/bskinn/outlook-vba-atchmgr/wiki/Installation-(2)-Add-Library-References) ]