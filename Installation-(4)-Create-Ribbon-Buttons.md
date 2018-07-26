Convenient use of the add-in requires creation of Ribbon buttons for file detachment/reattachment.

 1. Open a new mail item

 2. Select `More Commands...` in the `Customize Quick Access Toolbar` drop-down  
   *(click any image for a larger version, if available)*

[![Customize QAT](http://i.imgur.com/jH4Qbmam.png?1)](http://i.imgur.com/jH4Qbma.png?1)

 3. In the `Outlook Options` dialog that opens, select `Customize Ribbon` from the left-hand pane, and then `Macros` and 
`All Tabs` from the two drop-down boxes

[![Customize Ribbon; Macros & All Tabs Drop-Downs](http://i.imgur.com/0MD8FiTm.png?1)](http://i.imgur.com/0MD8FiT.png?1)

 4. Select `New Mail Message` in the right-hand list and click `New Group`

[![New group in 'New Mail Message'](http://i.imgur.com/YVIeQOGm.png)](http://i.imgur.com/YVIeQOG.png)

 5. Select the new group, click `Rename...`, enter `Attachments`, and click `OK`

[![Renaming the new group](http://i.imgur.com/08L3dKnm.png)](http://i.imgur.com/08L3dKn.png)

 6. Select the newly renamed group, select `xxx.ReattachAttachments` from the left-hand list, and click `Add >>`

[![Add macro to new group](http://i.imgur.com/9tRro05m.png)](http://i.imgur.com/9tRro05.png)

 7. Select the newly added macro command in the right-hand list, click `Rename...`, enter `Reattach` as the display name, select a suitable "reattach" icon, click `OK` to close the rename dialog, then `OK` again to close the Outlook options dialog

[![Rename the macro](http://i.imgur.com/jPYiuXGm.png)](http://i.imgur.com/jPYiuXG.png)

 8. Open any existing non-draft mail message and repeat steps 2 through 7 (the custom group will be added to the `Message` tab this time, instead of the `New Mail Message` tab)

[![Add to 'Message' tab this time](http://i.imgur.com/ckODLHMm.png)](http://i.imgur.com/ckODLHM.png)

 9. Scroll the right-hand list down to the `Attachment Tools` block, and add a new group to the `Attachments` Tab

[![Add new group to Attachments tab](http://i.imgur.com/MIFIAbpm.png)](http://i.imgur.com/MIFIAbp.png)

 10. Rename the new group to `Manage`

[![Rename the group to Manage](http://i.imgur.com/rxcRN1Am.png)](http://i.imgur.com/rxcRN1A.png)

 11. Add `xxx.DetachAttachment` to the new group, rename the new item to `Detach`, select a suitable 'detach attachment' icon, and click `OK` twice to exit the dialogs

[![Add macro to tab, rename](http://i.imgur.com/LULdZfKm.png)](http://i.imgur.com/LULdZfK.png)

 12. Double-check (A) that the `Reattach` icon appears in the default view for both a new, editable message and for an existing, received message; and (B) that the `Detach` icon appears when an attachment is selected in a received message

[![Icon in new message](http://i.imgur.com/Q52C8Yem.png)](http://i.imgur.com/Q52C8Ye.png)

[![Icon shows on selected attachment](http://i.imgur.com/X979HRam.png)](http://i.imgur.com/X979HRa.png)

***All done!** You should be all set to [[use|Usage]] the macros.*

 [ **Prev:** [Macro Security Settings](https://github.com/bskinn/outlook-vba-atchmgr/wiki/Installation-(3)-Macro-Security-Settings) | **Up:** [[Installation]] | **Next:** – ]