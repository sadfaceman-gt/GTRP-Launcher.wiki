## First-time use
Upon opening the GTRP Launcher, this screen should be visible.
![image](https://user-images.githubusercontent.com/51814481/162574240-ba3b6afe-9dab-45d2-803d-efe3e98c8992.png)
Every element here has been labelled for the following explanation :
#### (1) Logo
The logo of Growtopia Resprite Project. Clicking this image leads to the GitHub GTRP Loader landing page.
#### (2) Title
The GTRP Launcher title. It shows the current version of GTRP Launcher.
#### (3) Launch GTRP
Clicking this button launches the GTRP Client. Note that the launcher cannot install/toggle/delete resprites while the GTRP Client is active.
#### (4) Install Package
Clicking this button allows for installing a resprite package.
#### (5) Close Launcher
Clicking this button closes the launcher. Note that the launcher cannot be closed while any action is active.
#### (6) Resprite list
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
A resprite package comes in two file formats, `.gtrp` or `.gpak`. To install a resprite, click the "Install Resprite" button and follow the instruction. If the selected resprite file is invalid or contains missing files, an error will be shown on the logs. It will also give a warning if the resprite is already installed, or if the resprite version is lower than the current loader version.

Table for compatible resprite and loader version
| Loader version | Require resprite version |
| ------------ | ------------ |
| 2.0 | 2.0 |
| 2.1 | 2.0+ |
| 2.2 | 2.2 |
| 3.0 | 2.2+ |

After a resprite package has been installed, it will appear on the resprite list. Resprites are located in `Growtopia\.GTRP\Resprites`, though it s highly not recommended to tamper with the files as it can break the resprites.