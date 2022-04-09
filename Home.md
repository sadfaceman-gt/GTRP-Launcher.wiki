# Growtopia Resprite Project Launcher

The GTRP Launcher is a versatile launcher that controls and launches GTRP, a Growtopia pseudomod that allows loading custom resprites. GTRP Launcher has built-in features to install, delete, toggle, and load custom Growtopia resprites.

GTRP Launcher currently only supports Windows.

This wiki will mostly reference information regarding the latest release of GTRP Loader (3.0)

## Getting Started
#### The Launcher
The GTRP Launcher is based on [AutoHotkey](https://www.autohotkey.com "Install AutoHotkey"), a macro-creation tool that is used here thanks to its powerful GUI and file manipulation capabilities. The launcher can install and delete resprites, toggle them to be blacklisted or whitelisted from the client, and to launch the client itself.

The latest release of GTRP Launcher can be found on the [releases](https://github.com/sadfaceman-gt/GTRP-Launcher/releases "Install GTRP Launcher") page. The ZIP file contains two items :
- GTRP Launcher X.X.ahk
- .GTRP : This folder contains everything GTRP uses to run, including installed resprites

To install the GTRP Launcher, simply extract or drag-and-drop these two items into your Growtopia installation folder

#### The Client

The GTRP Client is built into the launcher itself. The client's task is to load resprites, ensure that they don't get unloaded by Growtopia while in-use (this is the task of vCache, which is built into the client), and to unload them after use. The client can be launched from the launcher.

#### The Resprites

Resprites are files (predominantly assets/`.rttex` files and audio files) that can change the vanilla appearance of Growtopia. They are usually packed in `.gpak` or `.gtrp` format, which can be installed using the Launcher. Resprites are loaded by the client, and can be blacklisted in order to not load them.