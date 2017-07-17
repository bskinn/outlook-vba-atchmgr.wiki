### Attachment Manager –  Outlook VBA Version

Dealing with attachments in Outlook can be a pain.  If you keep files attached to the messages you received them in, it bloats your mailbox file and either causes Outlook to crash or your computer to slow down.  If you save them to disk and delete them from the messages, it's a major hassle to either remember where you saved that one file nine months ago, or to edit the body of the message with information on where you saved it every single time.

Enter Attachment Manager, which quickly detaches files to disk and automatically inserts links to their stored locations into the messages they're detached from. Further, Attachment Manager can also automatically find all files linked in an email that reside on local or mapped network drives, whether they were detached by Attachment Manager or not, and re-attach only the ones you choose.  All of this functionality is easily accessible from custom Ribbon buttons.

Unfortunately, Outlook doesn't support VBA add-ins in the way Excel does, so [[installation must be performed manually|Installation]]. Once installed, the steps for detaching and re-attaching files are described [[here|Usage]].

I've been using Attachment Manager daily for over four years (Windows 7, Outlook 2010) and it's worked flawlessly the entire time.  As far as I can tell, it works well on Windows 7/Outlook 2013 also, but I haven't tested it as extensively. If you run into any problems with other versions of Windows or Outlook, please [open a new issue](https://github.com/bskinn/outlook-vba-atchmgr/issues/new) to let me know.

*Attachment Manager is third-party software, and is neither affiliated with, nor authorized,
sponsored, or approved by, Microsoft Corporation. Attachment Manager is distributed free of charge, and is licensed under the [MIT License](https://github.com/bskinn/outlook-vba-atchmgr/blob/master/LICENSE.txt).*
