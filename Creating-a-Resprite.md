`.gtrp` and `.gpak` Resprite packages are renamed from `.zip` or `.rar` archives. When unpacked, these packages contains both resprite files and a data file that contains the resprite's information.

## GTRP vs GPAK

The  GTRP Launcher supports both `.gtrp` and `.gpak` resprite package formats.
- Growtopia Resprite Zipped Package `(.gtrp)` is a legacy format that can be unpack into `.zip` archives.
- GTRP Universal Package `(.gpak)` is a format that can be unpacked into either `.zip` or `.rar` archives. the `.gpak` format is only supported by GTRP Launcher 3.0 and above.

## Inside a resprite package
A resprite package contains two items :
- `resprite` : This folder contains every resprited assets.
- `data.g` : This file contains information about the resprite package.

#### Resprite Folder
In the `resprite` folder, the modified assets are stored in a directory format identical to in the Growtopia installation directory. For example, a resprited `id.rttex` flag is contained in `resprite\interface\flags\id.rttex`. Below is an example of a directory tree that contains three resprited files :
```
resprite
> audio
>> hit.wav
> game
>> pets
>>> p_koh.rttex
> interface
>> social
>>> btn_community_hub.rttex
```

The directory names and structure must be identical to one found in a vanilla Growtopia directory, otherwise te resprited files will be put into the incorrect locations.

