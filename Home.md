# Info

**seDirector** is a game server management application with a focus on Source Engine based games.

[Our website](https://sedirector.net) contains all-things-seDirector.

The easiest way to get started is to [watch the tutorial](https://www.youtube.com/watch?v=zFLENrrFGXs) on YouTube.

# Getting Started

When you start seDirector for the first time, you need to specify 2 things:
- **Default Directory to Browse**
	- This sets the folder that will appear first whenever you click Browse anywhere in the program
- **SteamCMD Location**
	- This is the update application for Source Engine games. Specify its location will allow seDirector to automatically update the games using this application.

### Creating a Server
- To create a new server, right-click in the server list area and click **Add Server**.
- Set a name for the server, then click **Browse** to specify the location of the server's `srcds.exe` file.
- Once you do that, seDirector will pick up all of the information about the game server.
- Required settings of a server:
	- Name of game server (up to you)
	- `srcds.exe` location
	- Initial map

### Installing Addons
- Metamod & Sourcemod can be installed in seconds on the `Addons` tab
- Click the link that says `Does not exist` next to addons IF you it
- Right-click in the `Addons` list area and click `New Add-On`
- Select the add-on then click `Install/Change`. Metamod must be installed before SourceMod.

### Automatically Updating Your Server
- For the server to automatically update, you **must** install the seDirector plugin
- Install Metamod & SourceMod by clicking on the `Addons` tab
- Then install the seDirector plugin on the `Automation` tab
- For Garry's Mod, simply install the plugin, no addon is required
- For CS:GO servers, please read the instructions in the `Automation` tab

### More to come soon