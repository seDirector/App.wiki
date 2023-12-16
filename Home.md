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
- Counter-Strike 2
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
- We recommend following a dedicated server tutorial before you begin so you understand the basics of how to manage a game server. This includes things like configuring `server.cfg`, server hostname, port forwarding, making the server publicly accessible, etc.
	- [Example tutorial](https://bit.ly/dedicated-server-tutorial). You can skip the parts that seDirector handles automatically like obtaining server files and creating bat files.
- When you right-click on a server and go to `Show/Hide`, that will show you the `server console` of the game server. If you go to console while in-game, that's the `in-game console`. Some commands will only work in the server console, and some commands will only work in the in-game console. For example, `meta version` will check if Metamod is loaded and its version, `sm plugins` will check which SourceMod plugins are loaded, etc. Those commands won't work in-game, unless you use `rcon`. Conversely, `sm_admin`  will only work in-game since it displays the admin menu of SourceMod.
- When installing SourceMod for the first time, you will need to configure your admins, otherwise it will say `You do not have access to this command`. When it comes to SourceMod, the [SourceMod Wiki](https://bit.ly/sourcemod-admins) is helpful as well as the [SourceMod forums](https://forums.alliedmods.net).
- You must have a user profile running at all times while seDirector is running. If you sign off of the computer, it will close seDirector.

# Troubleshooting / Support
See the Troubleshooting section on [this page](https://github.com/seDirector/App/wiki/Troubleshooting).

# API Tutorial
See the API Tutorial on [this page](https://github.com/seDirector/App/wiki/API-Tutorial).