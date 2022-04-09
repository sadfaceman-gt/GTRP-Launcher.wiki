## First-time use
Upon opening the GTRP Launcher, this screen should be visible.
![image](https://user-images.githubusercontent.com/51814481/162574240-ba3b6afe-9dab-45d2-803d-efe3e98c8992.png)
Every element here has been labelled for the following explanation :
#### (1) Logo
The logo of Growtopia Resprite Project. Clicking this image leads to the GitHub GTRP Launcher landing page.
#### (2) Title
The GTRP Launcher title. It shows the current version of GTRP Launcher.
#### (3) Launch GTRP
Clicking this button launches the GTRP Client. Note that the launcher cannot install/toggle/delete resprites while the GTRP Client is active.
#### (4) Install Package
Clicking this button allows for installing a resprite package.
#### (5) Close Launcher
Clicking this button closes the launcher. Note that the launcher cannot be closed while any action is active.
#### (6) Resprites list
This list contains every currently active resprite. Below each resprite name is their status, either `[ Loaded ]`(Whitelisted) or `[Unloaded]`(Blacklisted). Clicking on a resprite name will show its info on the info box
#### (7) Info Box
This box contains the info of the currently selected resprite from the resprite list, or when installing a new resprite. 
#### (8) Toggle
Clicking this button toggles the currently selected resprite's blacklist status.
#### (9) Delete
Clicking this button deletes the currently selected resprite.
#### (10) Logs
This box is a log for every activity from the launcher, client, and vCache. Errors and warnings are also shown here.
#### (11) Settings
The GTRP Launcher settings, which determines its behavior when launching the client.

## Installing a resprite package
A resprite package comes in two file formats, `.gtrp` or `.gpak`. To install a resprite, click the "Install Resprite" button and follow the instruction. If the selected resprite file is invalid or contains missing files, an error will be shown on the logs. It will also give a warning if the resprite is already installed, or if the resprite version is lower than the current launcher version.

Table for compatible resprite and launcher version
| Launcher version | Require resprite version |
| ------------ | ------------ |
| 2.0 | 2.0 |
| 2.1 | 2.0+ |
| 2.2 | 2.2 |
| 3.0 | 2.2+ |
*Note : `.gpak` packages can only be opened with GTRP Launcher 3.0 and above.*

After a resprite package has been installed, it will appear on the resprites list. Resprites are located in `Growtopia\.GTRP\Resprites`, though it's highly not recommended to tamper with the files as it can break the resprite.

## Blacklisting a resprite
Resprites can be blacklisted (or unloaded) so that the client will ignore them while loading the resprites for use. This status is shown below the resprite's name on the resprites list. To toggle this status, select the resprite from the resprites list and click "Toggle". The blacklist can be found in `Growtopia\.GTRP\Blacklist`

## Deleting a resprite
When a resprite is obsolete or no longer in use, they can be deleted. To delete a resprite, select the resprite from the resprites list and click "Delete". You will be shown a confirmation box first before deletion. After a resprite is deleted, they cannot be restored and must be reinstalled.

## Settings
The GTRP Launcher contains four settings. They can be toggled on or off by clicking the checkboxes.
#### (1) Launch as administrator
On as default. When enabled, the client will always launch as an administrator. It will display a prompt if not already one. Disabling this may cause issues with vCache not properly loading certain resprites.
#### (2) List resprites upon startup
On as default. When enabled, launching the client will list every whitelisted resprites before loading them.
#### (3) Launch GTRP upon startup
Off as default. When enabled, opening the launcher would immediately launch the GTRP Client, without having to click the "Launch GTRP" button. If a launcher is already active when another launcher is opened, the second launcher will ignore this setting.
#### (4) Close launcher after closing GTRP
Off as default. When enabled, closing the client will immediately close the GTRP launcher afterwards.