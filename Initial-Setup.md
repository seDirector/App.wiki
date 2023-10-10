# Intro

In this tutorial we will explain how to install and configure **seDirector**.

# Video

There is a video we made a few years ago [here](https://youtu.be/zFLENrrFGXs), but the info in this Wiki is the latest information.

# System Requirements / Prerequisites

## Operating Systems
- Windows 10
- Windows 11
- Windows Server 2016/2019/2022

Not compatible with Windows 8, Server 2012, or lower.

## .NET Framework
- [V4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net472-web-installer) (will be installed automatically with the seDirector setup EXE)

## Latest Version

 - [Get it here](https://sedirector.net/download) (downloads directly the latest version of **seDirector** from our [website](https://sedirector.net).)

*You don't have to create an account to use seDirector, it's free. The Pro edition gives you access to additional features like the Discord Bot, API, running a script/exe on server events, and more. You can view the differences between Free and Pro editions by clicking `Compare Free vs Pro` in seDirector.

# Installing seDirector

Once downloaded you will have to install it by choosing the path where to install seDirector and also by clicking `I agree to the license terms and conditions` 

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/5b14b3c7-d660-4152-bae0-9cec5cfe61a3)

Once `INSTALL` is clicked the installer will go from this:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/f01f9d21-70fe-43ef-b827-f6a5ebbb85de)

To this:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/a1aa7a4a-4540-4695-a16a-527d705eab2a)

And you can click on `Finish` at the right bottom corner and the installer will close.

That was how to install **seDirector**.

# Launching seDirector for the first time and configuring it

Now launch seDirector and when the Admin UAC is prompt click `Yes`.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/30dc7c9b-949c-4e69-80a8-09207276ed88)

After that you will receive the following question:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/8b603b62-2385-4bb5-83d8-386d5d6fd5e1)

Depending if you already used seDirector you may skip this part and go to **Creating a game server** and if it is your first time using it click on `No`.

When `No` is chosen the following **Options** window will open:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/72d7826b-bfb1-44b3-9258-fb31c8739f5e)

A little explanation of the boxes and data to fill.

- Language = Choose the language you desire.

- Start on user login = seDirector will launch itself after a User logged in.

- Minimize to system tray on close = If you close seDirector by clicking on the X at the upper right corner, seDirector will be in shown in the system tray.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/9433c8fb-bbcf-43be-bde5-66718c492d34)

- Do not check for current players and current map = seDirector can track how many players are currently connected to your game servers and what current map is being played on.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/ca11b717-f0be-4788-9f90-345cbdd58797)

- Do no automatically update seDirector = Wether or not when a new update is released for seDirector it should directly download and install it.

- Use Baidu instead of Google to check for internet connectivity = Needs to be checked if your ISP blocks Google connectivity.

- Use Discord relay (if ISP blocks access to Discord) = Needs to be checked if your IPS blocks Discord access.

- Create desktop shortcut for seDirector = Will create a desktop icon for seDirector.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/95a4ec6e-8276-4355-b328-01efbcee478e)

- Create Start Menu shortcut for seDirector = Will create an icon for seDirector in the Start Menu.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/90a78e70-5668-4c49-a093-a4c44c79be48)

- Computer Name = You can set whatever name you want to call the Computer running seDirector on.

- Default Directory to Browse = This will be the Directory where you will most likely have the Root Directory of all your game servers.

- SteamCMD Location = This will be the Directory where SteamCMD is located in.

**Steam Login**

Steam login is optional. Most games will update without having to login, but some games require a login. If you try to update a game and it fails for some reason, add your credentials. 
**If you have enabled the option to enter a Steam Guard Code at each logon you will be prompted to enter the 2FA code if you want to download or update a game server (Alien Swarm, Counter-Strike: 2 & Dota 2) even after you already added your steam account into seDirector's options.**

- Username = The username of your Steam account (Open steam Library or Store if installed, click on your Gamertag and look at Account details).

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/faa8b71e-d340-4aff-a27d-71ef48ff58b8)

- Password = Your Steam account password (If SteamGuard is being used a Window will open asking to enter the SteamGuard Code).

**API**

- API Key = Will be needed to use some API functions (Click [HERE](https://github.com/seDirector/App/wiki/API-Tutorial) for the Tutorial on API usage).

- Generate API Key = When pressed it will give a unique API Key to you.

- Port = The desired port to access the API functions.

So now you can tick the boxes you desire.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/9ab34234-7de0-4240-bc77-599820f2594c)

Now i will set the path for my Default Directory to Browse by clicking on `Browse` and once clicked a little Window will pop.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/13bcd988-bb1f-4773-87f2-1be8d05afc94)

You can select where your default Directory will be and once chosen click on `OK`.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/24d6a354-5edc-42f7-af51-ba7bceb65a45)

It should look like this once you have chosen your `Default Directory to Browse`:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/3e06bf00-d83e-435a-acca-1fa41d6ca6a8)

Now about the SteamCMD location; If you already have SteamCMD somewhere on your PC just select the path to the Directory that contains SteamCMD, otherwise click first on `Download` until you see this window:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/8c767608-6dda-43e6-8e1e-36d25f5ddc9f)

You will most likely want to select the same directory which is your `Default Directory to Browse` and create a new Directory called SteamCMD and click  `OK`.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/8bc4834a-a276-42c5-bee7-972baa379f21)

Once you clicked `OK` a small progress bar will pop for an instance and then another window will pop like this:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/edd945a9-6848-45f0-9296-df9dfc5f6d2f)

When you clicked on `OK` SteamCMD will be downloaded and updated and it should look like this:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/b7bbc196-0747-4d15-81e4-dd1ae176c687)

Once seDirector is done downloading and updating SteamCMD the window will close itself.

You will now be able to fill the `Username` and `Password` (SteamGuard code will be asked if you click on Save Settings).

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/4a62cb86-08cc-4301-b4a0-2b25387da5d2)

You may also click `Generate API Key` to receive your unique API Key.

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/e4a1e386-3805-4cac-aa0e-2f23828fbd94)

If you are sure everything is filled and ticked as you wanted you can click on `Save Settings`, if no Steam login has been filled it should directly open the seDirector main panel. 

If the Steam login is filled you will receive this Window after `Save Settings` is clicked:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/b5173136-d5da-4d6f-a91d-abb2ec16c3bf)

You can click on `OK` and you will see the SteamCMD window pop and will have to enter the SteamGuard code next to the `Two-Factor Code:` as required (Do not click on `OK` yet in the little window):

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/a1da5961-649f-4821-b91e-f2748ccb2cae)

When you entered you SteamGuard code inside the SteamCMD window you will see it disappear and from then you can click on `OK` and if the Donation window pops like this:

![image](https://github.com/DAYBR3AK1999/seDirector/assets/44482339/1902ec06-ccd4-4c7f-8732-9a2e8c98d697)

CONGRATULATIONS!

You just fully installed and configured seDirector.

# Pro Edition
seDirector is a free product, but if you want to help support development and want to additional features, consider signing up for the [Pro edition](https://github.com/seDirector/App/wiki/Pro-Edition).

![image](https://github.com/seDirector/App/assets/49938263/34c096e8-5dd2-470c-9512-0ecf0436ee03)