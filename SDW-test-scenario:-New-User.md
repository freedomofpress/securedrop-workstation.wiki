## SDW Test Scenario: New User

### Updater

- Disconnect network (either by disabling wireless connections in sys-net network widget or unplugging wired connection if in use)
  - [ ] when SecureDrop desktop icon is double-clicked, preflight updater is displayed but immediately fails with an error related to network access
- Close updater and reconnect to network
  - [ ] when SecureDrop desktop icon is double-clicked, preflight updater is displayed and prompts to complete update
  - [ ] Update can be started and completed successfully.


### Online Mode

#### Login

- [ ] when SecureDrop desktop icon is double-clicked, preflight updater is displayed
- [ ] After preflight updater runs, when user clicks **Continue**, login dialog is displayed
- In login dialog:
  - [ ] show/hide password functionality works
  - [ ] incorrect password cannot log in
  - [ ] 2FA token reuse cannot log in after password failure
  - [ ] invalid 2FA token cannot log in
  - [ ] valid credentials and 2FA can log in

#### Sources

- after valid login:
  - [ ] the login dialog closes
  - [ ] source data is downloaded and source list is populated
  - [ ] user is prompted for GPG key access
  - [ ] submissions and replies are decrypted
  - [ ] the source list is displayed but no sources are selected by default
  - [ ] the conversation view is not populated
- when a source is selected in source list:
  - [ ] conversation view is populated with source conversation
  - [ ] a source message containing HTML is displayed as unformatted text
  - [ ] source submissions have an active **Download** button
  - [ ] source submission compressed file size is displayed accurately
- when the upper right 3-dot button is clicked:
  - [ ] a menu is displayed with a **delete source account** option
  - when **delete source account** is selected:
    - [ ] the source is deleted from the source list and the conversation view is blanked
    - [ ] the source is deleted from the server and not restored on next sync
    - [ ] source submissions and messages are removed from the client's data directory
- when a source is starred in source list, and the client is closed and reopened in Online mode:
  - [ ] the source is still starred in the source list

#### Replies

- when a source is selected in the source list:
  - [ ] the reply panel is available for use and there is no message asking the user to sign in
  - [ ] a reply can be added to the conversation
  - [ ] a pending reply can be added to the conversation (ie., by disconnecting the network or shutting down `sd-whonix` just before sending a reply)
  - [ ] a reply containing HTML is displayed as unformatted text
  - [ ] a reply with a single string of characters longer than 100 chars is displayed, but truncated
  - [ ] a reply with a line longer than 100 chars is displayed correctly
  - [ ] two replies added immediately after each other are ordered correctly

#### Submissions

##### Preview

- when **Download** is clicked on a submission:
  - [ ] the submission is downloaded and decrypted
  - [ ] the Download button is replaced with **Print** and **Export** options
  - [ ] the submission filename is displayed.
- For a DOC submission:
   - [ ] when the submission filename is clicked, a disposable VM (dispVM) is started.
   - [ ] after the dispVM starts, the submission is displayed in LibreOffice
   - [ ] when LibreOffice is closed, the dispVM shuts down
- For a PDF submission:
   - [ ] when the submission filename is clicked, a dispVM is started.
   - [ ] after the dispVM starts, the submission is displayed in evince
   - [ ] when evince is closed, the dispVM shuts down
- For a JPEG submission:
   - [ ] when the submission filename is clicked, a dispVM is started.
   - [ ] after the dispVM starts, the submission is displayed in Image Viewer
   - [ ] when Image Viewer is closed, the dispVM shuts down
- For an audio submission:
   - [ ] when the submission filename is clicked, a dispVM is started.
   - [ ] After the dispVM starts, the submission is played in Audacious
   - [ ] Sound is audible
   - [ ] when Audacious is closed, the dispVM shuts down
- For a video submission:
   - [ ] when the submission filename is clicked, a dispVM is started.
   - [ ] After the dispVM starts, the submission is played in Totem
   - [ ] Sound is audible if applicable
   - [ ] when Totem is closed, the dispVM shuts down
- For a compressed (archive) submission:
   - [ ] when the submission filename is clicked, a dispVM is started.
   - [ ] After the dispVM starts, the submission is opened in FileRoller
   - [ ] Individual files can be extracted and previewed
   - [ ] when FileRoller is closed, the dispVM shuts down

###### Batch submission actions
- For a given source:
   - [ ] "Download all" is available
   - [ ] "Export all" is available
   - [ ] "Export all" shows a modal warning when not all files have been downloaded prior to export
       - [ ] Accepting the warning opens the export dialog (there is a known UI bug with export dialog size when the dialog is launched this way)
  - [ ] "Export conversation transcript" generates and exports a plaintext transcript that includes message text and file information
      - [ ] For downloaded files, the filename as submitted is included in the transcript

##### Export

- When **Export** is first clicked on a submission:
  - [ ] the "Preparing to export..." message is displayed
  - [ ] the `sd-devices` VM is started
  - [ ] the user is prompted to insert an Export USB
  - [ ] On clicking **Cancel**, the prompt closes and the file is not exported
- When **Export** is clicked on the submission again:
  - [ ] the "Preparing to export..." message is displayed
  - [ ] the user is prompted to insert an Export USB
  - When the user inserts an invalid Export USB, attaches it to the sd-devices VM and clicks **Next**:
    - [ ] a message is displayed indicating that the Export USB is invalid and
    the user is prompted to insert a valid device
- When **Export** is clicked on the submission again:
  - [ ] the "Preparing to export..." message is displayed
  - [ ] the user is prompted to insert an Export USB
  - When the user inserts a valid Export USB, attaches it to the sd-devices VM, and clicks **Next**:
    - [ ] the user is prompted for the Export USB's password if the (LUKS) device is locked
    - [ ] the user is not prompted for the USB's password, if the (LUKS or VeraCrypt) device is unlocked
    - [ ] the user is not prompted for the USB's password, if the (LUKS or VeraCrypt) device is unlocked and mounted
  - When the user enters an invalid Export USB password and clicks **Next**:
    - [ ] a failure message is displayed and the user is prompted to enter the password again
  - When the user enters an valid Export USB password and clicks **Next**:
    - [ ] the file is saved to the Export USB and a success message is shown
  - When the user encounters error state(s) during export:
    - [ ] a user-facing message (rather than an `EXPORT_ERROR_CODE` style message) is shown
- When the user detaches the Export USB and mounts it on another VM or computer:
  - [ ] the decrypted submission(s) is available in on the Export USB, in a directory `sd-export-<timestamp>/export_data`

##### Print

- When the user clicks **Print** on a downloaded submission:
  - [ ] a "Preparing to print..." message is displayed
  - [ ] the `sd-devices` VM is started
  - [ ] the user is prompted to connect a supported printer
- When the user connects a printer, attaches it to the `sd-devices` VM, and clicks **Continue**:
  - [ ] a "Printing..." message is displayed
  - [ ] the X Printer Panel dialog is displayed with the printer selected
- When the user clicks **Print** in the X Printer Panel:
  - [ ] the submission is printed successfully.
- [ ] A multi-page document can be printed successfully

#### Closing the client

- When the user clicks the main window close button:
  - [ ] the client exits.

### JI also in use

> **Note:** this scenario requires access to the *Journalist Interface* (JI) via
> Tor Browser. If the scenario is being tested on Qubes, the JI address can be found
> in `sd-whonix` in `/usr/local/etc/torrc.d/50_user.conf`. See https://github.com/freedomofpress/securedrop-workstation/wiki/Developer-Tips#how-to-connect-to-the-journalist-interface-in-qubes for instructions on how to connect to the JI in a VM.

#### Login

- [ ] when SecureDrop desktop icon is double-clicked, preflight updater is displayed
- [ ] After preflight updater runs, when user clicks **Continue**, login dialog is displayed
- after valid login to client:
  - [ ] the login dialog closes
  - [ ] source data is downloaded and source list is populated
  - [ ] user is prompted for GPG key access
  - [ ] submissions and replies are decrypted
  - [ ] the source list is displayed but no sources are selected by default
  - [ ] the conversation view is not populated
- when the JI address is visited in Tor Browser:
  - [ ] JI login page is displayed
- after valid login to JI using same account as for client:
  - [ ] sources page is displayed, containing the same sources as the client (order may differ)

#### Sources, replies, submissions

- when a source is starred in the client:
  - [ ] the source is also starred in the JI after a page reload
- when a starred source is unstarred in the JI:
  - [ ] the source is also unstarred in the client after next sync.
- when a reply is sent to a source via the client:
 - [ ] the reply is visible in the JI and can be viewed by the source in the Source Interface
- when a reply is sent to a source via the JI:
  - [ ] the reply is visible in the source conversation view after next sync
- when the journalist account used to reply is deleted by an admin in the JI:
  - [ ] the next sync is successful
  - [ ] the reply is visible in the conversation view
  - [ ] the journalist's details are deleted from the client database
- when a reply is deleted by a source:
  - [ ] the reply still appears in the client, with no "read/deleted by source" indicator (until https://github.com/freedomofpress/securedrop-client/issues/889 is resolved)
- when an individual file submission is deleted in the JI:
  - [ ] the submission is no longer listed in the conversation view
  - [ ] the submission files are deleted from the client data directory
- when an individual message is deleted in the JI:
  - [ ] the message is no longer listed in the conversation view
  - [ ] the messages are deleted from the client database
- when a source is deleted in the JI:
  - [ ] the source is no longer listed in the client after next sync
  - [ ] files associated with the source are no longer present in the  client data directory
- when a source is deleted in the client:
  - [ ] the source is no longer listed in the JI after a page reload

