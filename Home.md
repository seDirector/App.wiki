
# Info

**seDirector** is a game server management application with a focus on Source Engine based games.

[Our website](https://sedirector.net) contains all-things-seDirector.

The easiest way to get started is to [watch the tutorial](https://www.youtube.com/watch?v=zFLENrrFGXs) on YouTube.

Our [Discord server](https://sedirector.net/discord) is where most everything is discussed.

# Getting Started

When you start seDirector for the first time, you need to specify 2 things:
- **Default Directory to Browse**
	- This sets the folder that will appear first whenever you click Browse anywhere in the program
- **SteamCMD Location**
	- This is the update application for Source Engine games. Specify its location will allow seDirector to automatically update the games using this application.

# Creating a Server
- To create a new server, right-click in the server list area and click **Add Server**.
- Set a name for the server, then click **Browse** to specify the location of the server's `srcds.exe` file.
- Once you do that, seDirector will pick up all of the information about the game server.
- Required settings of a server:
	- Name of game server (up to you)
	- `srcds.exe` location
	- Initial map

# Installing Addons
- Metamod & Sourcemod can be installed in seconds on the `Addons` tab
- Click the link that says `Does not exist` next to addons
- Right-click in the `Addons` list area and click `New Add-On`
- Select the add-on then click `Install/Change`. Metamod must be installed before SourceMod.

# Automatically Updating Your Server
- For the server to automatically update, you **must** install the seDirector plugin
- Install Metamod & SourceMod by clicking on the `Addons` tab
- Then install the seDirector plugin on the `Automation` tab
- For Garry's Mod, simply install the plugin, no addon is required
- For CS:GO servers, please read the instructions in the `Automation` tab

# Troubleshooting
Have a problem? Post it in the Discord server [#support thread](https://discord.com/channels/698527120967729182/1101831896536727672).

## Notes
- You must have a user profile running at all times while seDirector is running. If you sign off of the computer, it will close seDirector.
- You don't have to have an account to use seDirector. Creating an account won't give you any extra features. But if you create an account and sign up for Pro, which is only $5 every other month, you get some extra features like the Discord Bot and an API, and it helps seDirector development!

## Most Common Fixes
- Restart Windows
- Update Windows to the latest updates
- Update .NET Framework to the latest (seDirector uses [.NET Framework 4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net472-offline-installer))
- Run `sfc /scannow` to ensure no Windows file corruption
- Run `DISM /Online /Cleanup-Image /RestoreHealth` to ensure the system file health is completely normal
- Update SourceMod and Metamod
- Update the SourceMod plugins

## RDP / Freezing Issues
- Try the above first
- Log into Windows locally, whether by having the computer automatically log in and locking, or by using a direct remote access program like TeamViewer (non-RDP)
- In the past, RDP has had a bug where if you restart the computer, then log in to RDP, seDirector may freeze, but if you have the computer log in automatically, or if you log in through TeamViewer **first**, and then log in through RDP after you've already logged into the user profile, seDirector doesn't freeze. This is due to some glitch in the way RDP works. We haven't seen this happen in years, but it may still affect some computers.
- You may try disabling WDDM graphics display driver for Remote Desktop Connection` through [Group Policy](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.TerminalServer::TS_SERVER_WDDM_GRAPHICS_DRIVER) or the [registry](https://community.spiceworks.com/topic/2318824-windows-10-v21h1-and-rdp-wddm-bug).
- And also make sure you don't have any session limits enabled in Group Policy for Remote Desktop Services
- Ideally, you want to port forward the RDP port for TCP and UDP ports, as that is the fastest connection rather than just TCP

## Freezing When Opening seDirector
- Try pinging `google.com`. If you do not get a reply from Google but you get a reply from other websites, put a check on the option in `Tools > Options` that says `Use Baidu instead of Google to check for Internet connectivity`.
- If you still have issues, create a new empty text file in `C:\Program Files\seDirector` with a filename of `no.ping`. This may cause other problems, so only do this as a last resort.

## Discord Webhook Not Working
- Try enabling the option in `Tools > Options` that says `Use Discord relay`

## Check Log Files
- If you're having a weird bug and don't see anything wrong, look in `C:\Program Files\seDirector` for a file called `sedirector_error.log`. If you see that and there's a recent entry, post that in the [#support channel on Discord](https://discord.com/channels/698527120967729182/1101831896536727672).
- Check Event Viewer and search for `seDirector`. If you see any `Error` or `Warning` entries, post them in the [#support channel on Discord](https://discord.com/channels/698527120967729182/1101831896536727672). `Information` can be ignored.

## Server Crashing
- Make sure your game server is up to date. Temporarily turn on the `Validate update every time` under `Automation` in the server's `Properties` window. Turn it back off when you're done. That will verify every file is the correct file.
- Try using the options under the `Troubleshooting` menu.
- If your server runs *without* seDirector (last option in `Troubleshooting` menu), then the issue is **NOT** with seDirector.
- **Note:** seDirector does not make `srcds.exe`, any other games, or SourceMod/Metamod, we just provide the software to make it easy to manage your game server. :blush:
- If your server works without addons, the problem is within one of the addons itself like SourceMod/Metamod. Most of the time when a server crashes it is due to a SourceMod plugin, or SourceMod/Metamod needing to be updated to a newer version.
- Temporarily move your SourceMod plugins to another folder and run the server. If your server doesn't crash, it's a plugin issue. Look in your server's window for any indicator of the crash, and/or move plugins back one-by-one until the crash occurs and you identify which plugin it is. Try reaching out to the plugin developer on the AlliedMods forum https://forums.alliedmods.net.