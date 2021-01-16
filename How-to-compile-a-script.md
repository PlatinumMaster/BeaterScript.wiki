# Prerequisites
* A NARC tool, such as [knarc](https://github.com/kr3nshaw/knarc) or [Tinke](https://github.com/pleonex/tinke).
* A tool to extract and reinsert NARCs to your ROM, such as [Tinke](https://github.com/pleonex/tinke) or NitroExplorer2b.
* The latest version of [BeaterScript](https://github.com/PlatinumMaster/BeaterScript/releases).
    - Make sure to install .NET Core 3.1 ([Windows](https://dotnet.microsoft.com/download/dotnet-core) | [Linux](https://docs.microsoft.com/en-us/dotnet/core/install/linux)), and [devkitARM](https://github.com/devkitPro/installer/releases). 

# Procedure

1. Open a command prompt/terminal in the BeaterScript directory. On Windows, you can just browse to the directory with Windows Explorer, press Shift + Right Click inside of the folder, then click `Open command prompt here`, or `Open Powershell window here`. On Linux, open your terminal, then `cd` to the BeaterScript directory.

2. In the command prompt window which shows up, type in the following to compile your script (dependent on your operating system):

#### If you are on Windows:
> .\BeaterScript -m \<input> \<output>

#### If you are on Linux:
> ./BeaterScript -m \<input> \<output>

#### If you are on Mac, let me know. I believe it is the same as Linux.

To clarify:
* `input` is the path to the decompiled script.
* `output` is the path where you want this script file to be written.

#### If you are using Tinke:
3. Load your ROM in Tinke, then locate the script NARC of the game you are hacking. *For example: Black and White's script NARC is at `a/0/5/7`, and Black 2 and White 2's script NARC is at `a/0/5/6`.*
4. Unpack the NARC.
5. Find the script which you'd like to change, then click "Change file" and replace it with your custom script. ***Make sure you hit "Pack" on the NARC folder when you are done.***

#### If you are not using Tinke:
3. With your ROM tool,  the script NARC of the game you are hacking. *For example: Black and White's script NARC is at `a/0/5/7`, and Black 2 and White 2's script NARC is at `a/0/5/6`.*
4. Extract the contents of the NARC with the NARC tool you chose to use.
5. Find and replace the script which you'd like to change.
6. Recompile the NARC.
7. Using your ROM tool, replace the NARC with your modified one, then save your changes and test in-game.

* Save the ROM, then test in-game.

# Troubleshooting/FAQ:
* Why do I get? `<filename>:<line_num>: Error: bad instruction <some instruction name here>`
    * You either put in the wrong command, do not have the <game>.s in the same directory as the script, or the command does not exist in the <game>.s.