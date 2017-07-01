Once the code modules are imported, the necessary library references must be selected.

 1. In the `Tools` menu, select `References...`  
   *(click any image for a larger version, if available)*

[![Tools > References...](http://i.imgur.com/XuQjzykm.png)](http://i.imgur.com/XuQjzyk.png)

 2. Leave checked all references already checked by default

[![Default checked references](http://i.imgur.com/cHrFsPzm.png)](http://i.imgur.com/cHrFsPz.png)

 3. Check `Microsoft Scripting Runtime` and `Microsoft Shell Controls and Automation`

[![Refs - MS Shell Ctrl & Scripting Runtime](http://i.imgur.com/PhFjatzm.png)](http://i.imgur.com/PhFjatz.png)

 4. Check `Microsoft VBScript Regular Expressions 5.5`

[![Ref - VBScript Regex](http://i.imgur.com/ZwcmlxRm.png)](http://i.imgur.com/ZwcmlxR.png)

 5. Check `Microsoft Word xx.0 Object Library` (the `xx` will vary depending on your Office version)

[![Ref - MS Word](http://i.imgur.com/GzFYCKMm.png)](http://i.imgur.com/GzFYCKM.png)

 6. Click `OK`

 7. Compile the VBA project by selecting `Compile xxx` from the `Tools` menu (`xxx` will usually be `Project1`)

[![Debug > Compile](http://i.imgur.com/uWKjd3rm.png)](http://i.imgur.com/uWKjd3r.png)

If all necessary library reference have been selected, then nothing will happen after clicking `Compile xxx`.

If an error is thrown like the one below, however, then one or more required library references was not properly selected:

[![Error from missing reference](http://i.imgur.com/W8DHr8fm.png)](http://i.imgur.com/W8DHr8f.png)

 [ **Prev:** [Import Code Modules](https://github.com/bskinn/outlook-vba-atchmgr/wiki/Installation-(1)-Import-Code-Modules) | **Up:** [[Installation]] | **Next:** [Macro Security Settings](https://github.com/bskinn/outlook-vba-atchmgr/wiki/Installation-(3)-Macro-Security-Settings) ]