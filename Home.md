# Info

**seDirector** is a game server management application with a focus on Source Engine based games.

[Our website](https://sedirector.net) contains all-things-seDirector.

Our [Discord server](https://sedirector.net/discord) is where most everything is discussed.

You don't have to have an account to use seDirector, it's free. The Pro edition gives you access to additional features like the Discord Bot, API, running a script/exe on server events, and more. You can view the differences between Free and Pro editions by clicking `Compare Free vs Pro` in seDirector.

# Supported Games
Right now, the following games are supported. In Q4 2023 we plan on releasing [game server templates](https://github.com/seDirector/App/issues/62) which will enable you to host any game. No additional games will become supported until game server templates are released.

<details><summary>List of supported games</summary>

- Age of Chivalry
- Alien Swarm
- Alien Swarm: Reactive Drop
- Counter-Strike: Global Offensive
- Counter-Strike: Source
- Day of Defeat: Source
- D.I.P.R.I.P. Warm Up
- Garry's Mod
- Half-Life 2: Deathmatch
- Dota 2
- Insurgency
- Left 4 Dead
- Left 4 Dead 2
- No More Room in Hell
- Synergy
- Team Fortress 2
- Team Fortress 2 Classic
- Zombie Panic! Source

</details>

# Getting Started

The easiest way to get started is to [watch the tutorial](https://www.youtube.com/watch?v=zFLENrrFGXs) on YouTube.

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

# New to game server administration?
- We recommend following a dedicated server tutorial before you begin so you understand the basics of how to manage a game server. This includes things like configuring `server.cfg`, server hostname, port forwarding, making the server publicly accessible, etc. Here's an example tutorial: https://bit.ly/dedicated-server-tutorial (you can skip the parts that seDirector handles automatically like obtaining server files and creating bat files)
- When you right-click on a server and go to `Show/Hide`, that will show you the `server console` of the game server. If you go to console while in-game, that's the `in-game console`. Some commands will only work in the server console, and some commands will only work in the in-game console. For example, `meta version` will check if Metamod is loaded and its version, `sm plugins` will check which SourceMod plugins are loaded, etc. Those commands won't work in-game, unless you use `rcon`. Conversely, `sm_admin`  will only work in-game since it displays the admin menu of SourceMod.
- When installing SourceMod for the first time, you will need to configure your admins, otherwise it will say "You do not have access to this command". When it comes to SourceMod, the SourceMod Wiki is helpful https://bit.ly/sourcemod-admins as well as the SourceMod forums https://forums.alliedmods.net
- You must have a user profile running at all times while seDirector is running. If you sign off of the computer, it will close seDirector.

# seDirector API Tutorial

Welcome to the seDirector Game Server Management API tutorial! This guide will walk you through various endpoints and how to use them.

### Prerequisites

- **API Key**: 
  - You'll need an API key for authentication for all endpoint requests.
- **Base URL**: 
  - The base URL for all requests is `http://[IP]:10447/api/servers`.

### Understanding Server Data

Here's a basic structure of a server's data:

```json
{
  "id": 0,
  "name": "Your GameServer Name",
  "status": "Running",
  "uptime": "00.17:34:26",
  "ipAddress": "127.0.0.1",
  "port": "27015",
  "currentNumberOfPlayers": "49/64",
  "currentMap": "de_dust2",
  "game": "Counter-Strike: Source"
}
```

### API Endpoints

### 1. Retrieve All Servers

- Endpoint: `http://[IP]:10447/api/servers?apikey=[YourApiKey]`
- Expected Response: 
  - A list of all servers and their details.

### 2. Start a Server

- Endpoint: `http://[IP]:10447/api/servers/start/[ServerID]?apikey=[YourApiKey]`
- Parameters: 
  - Replace `[ServerID]` with the ID of the server you intend to start.
- Expected Response: 
  - Confirmation that the server has started.

### 3. Stop a Server

- Endpoint: `http://[IP]:10447/api/servers/stop/[ServerID]?apikey=[YourApiKey]`
- Parameters: 
  - Replace `[ServerID]` with the ID of the server you intend to stop.
- Expected Response: 
  - Confirmation that the server has stopped.

### 4. Restart a Server

- Endpoint: `http://[IP]:10447/api/servers/restart/[ServerID]?apikey=[YourApiKey]`
- Parameters: 
  - Replace `[ServerID]` with the ID of the server you intend to restart.
- Expected Response: 
  - Confirmation that the server has restarted.

### 5. Start All Servers

- Endpoint: `http://[IP]:10447/api/servers/start/all?apikey=[YourApiKey]`
- Expected Response: 
  - Confirmation that all servers have started.

### 6. Stop All Servers

- Endpoint: `http://[IP]:10447/api/servers/stop/all?apikey=[YourApiKey]`
- Expected Response: 
  - Confirmation that all servers have stopped.

### JSON Visualization Extensions

To view JSON data in a more readable format in your browser, consider using these extensions:

- **For Google Chrome**: 
  - [JSONView](https://chrome.google.com/webstore/detail/jsonview/chklaanhfefbnpoihckbnefhakgolnmc)
  
- **For Mozilla Firefox**: 
  - [JSONView](https://addons.mozilla.org/en-US/firefox/addon/jsonview/)

### Conclusion

With this tutorial, you should have a clear understanding of how to manage game servers using the seDirector Game Server Management API. Always ensure your API key remains confidential and isn't exposed to the public.

# Troubleshooting

## Most Common Fixes
- Restart Windows
- Update Windows to the latest updates
- Update .NET Framework to the latest (seDirector uses [.NET Framework 4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net472-offline-installer))
- Run `sfc /scannow` to ensure no Windows file corruption
- Run `DISM /Online /Cleanup-Image /RestoreHealth` to ensure the system file health is completely normal
- Update SourceMod and Metamod
- Update the SourceMod plugins

## Players/Map Not Updating
- Make sure you have the seDirector plugin installed, as it it required for this feature to work.
- Check the server properties > Automation tab.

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
- If you're having a weird bug and don't see anything wrong, look in `C:\Program Files\seDirector` for a file called `sedirector_error.log`. If you see that and there's a recent entry, post that in the [#support channel on Discord](https://sedirector.net/support).
- Check Event Viewer and search for `seDirector`. If you see any `Error` or `Warning` entries, post them in the [#support channel on Discord](https://sedirector.net/support). `Information` can be ignored.

## Server Crashing
- Make sure your game server is up to date. Temporarily turn on the `Validate update every time` under `Automation` in the server's `Properties` window. Turn it back off when you're done. That will verify every file is the correct file.
- Try using the options under the `Troubleshooting` menu.
- If your server runs *without* seDirector (last option in `Troubleshooting` menu), then the issue is **NOT** with seDirector.
- **Note:** seDirector does not make `srcds.exe`, any other games, or SourceMod/Metamod, we just provide the software to make it easy to manage your game server. :blush:
- If your server works without addons, the problem is within one of the addons itself like SourceMod/Metamod. Most of the time when a server crashes it is due to a SourceMod plugin, or SourceMod/Metamod needing to be updated to a newer version.
- Temporarily move your SourceMod plugins to another folder and run the server. If your server doesn't crash, it's a plugin issue. Look in your server's window for any indicator of the crash, and/or move plugins back one-by-one until the crash occurs and you identify which plugin it is. Try reaching out to the plugin developer on the AlliedMods forum https://forums.alliedmods.net.

## Troubleshoot using the process of elimination
- One of the best ways to troubleshoot a problem is through the process of elimination: eliminate variables one-by-one until the problem no longer occurs
- Right-click on the server and go to `Troubleshoot` and you will see several options; if you can't figure out the problem with your game server, try one of those options
- Although seDirector helps you manage Source-engine game servers, we are not the developers of Source-engine or `srcds.exe`, so assistance on here is usually limited seDirector-related questions
- If you have an issue with your game server, please right-click on the server and go to  `Troubleshoot > Run server without seDirector`
- If you still have the **same** problem *after* running that, then the problem is **not** with seDirector. If that's the case, then although some of the community members may join in to help assist, the problem is technically unrelated to seDirector itself, and you may find a quicker answer on the SourceMod forum https://forums.alliedmods.net, Reddit, or other forum sites

# Support / Reporting Bugs
Please use the [#support](https://sedirector.net/support) channel on our Discord server to first to make sure the bug is happening for others. If everyone else is experiencing the same issue then please report it here in [#report-bugs](https://sedirector.net/bugs).

**Bug tracker:** https://sedirector.net/bugtracker