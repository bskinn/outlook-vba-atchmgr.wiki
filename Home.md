### Attachment Manager –  Outlook VBA Tool

Dealing with attachments in Outlook can be a pain.  If you keep files attached to the messages you received them in, it bloats your mailbox file and either causes Outlook to crash or your computer to slow down.  If you save them to disk and delete them from the messages, it's a major hassle to either remember where you saved that one file nine months ago, or to edit the body of the message with information on where you saved it every single time.

Enter Attachment Manager, which quickly detaches files to disk and automatically inserts links to their stored locations into the messages they're detached from. Further, Attachment Manager can also automatically find all files linked in an email that reside on local or mapped network drives, whether they were detached by Attachment Manager or not, and re-attach only the ones you choose.  All of this functionality is easily accessible from custom Ribbon buttons.

Unfortunately, Outlook doesn't support VBA add-ins in the way Excel does, so [[installation must be performed manually|Installation]]. Once installed, the steps for detaching and re-attaching files can be found [[here|Usage]].

I've been using Attachment Manager in its current form daily for over four years (Windows 7, Outlook 2010) and it's worked flawlessly the entire time.  As far as I can tell, it works well on Windows 7/Outlook 2013 also, but I haven't tested it as extensively. It *may* work on Windows 7/Outlook 2007, or on Windows 8 or 10, but VBA can be quirky across versions.  If you run into any problems with other versions of Windows or Outlook, please [open a new issue](https://github.com/bskinn/outlook-vba-atchmgr/issues/new) to let me know.  (To be clear: testing both the detachment and reattachment functions on non-critical files is ***highly recommended*** before regular use on un-confirmed Windows/Outlook versions.) If you use it with a previously untested combination of Windows and Outlook and it works great, please let me know about that too so that I can update the list here.

**Known-Good Versions**

 * Windows 7 / Outlook 2010
 * Windows 10 / Outlook 2010
 * Windows 7 / Outlook 2013

*Attachment Manager is third-party software, and is neither affiliated with, nor authorized,
sponsored, or approved by, Microsoft Corporation. Attachment Manager is distributed free of charge, and is licensed under the [MIT License](https://github.com/bskinn/outlook-vba-atchmgr/blob/master/LICENSE.txt).*
