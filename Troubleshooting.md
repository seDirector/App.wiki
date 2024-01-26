# Troubleshoot using the process of elimination
- One of the best ways to troubleshoot a problem is through the process of elimination.
- Start with the **most basic requirements**, then add a single level of complexity from there. Stop once you can reproduce the problem. Then you know where to troubleshoot further.
- Often times the error will be in your log files or listed on the server console screen. Just look through the text for any issues.
- Although seDirector helps you manage Source-engine game servers, we are not the developers of Source Engine or `srcds.exe`.
- Right-click on the server and go to `Troubleshoot` and you will see several options; if you can't figure out the problem with your game server, try one of those options.
- If you have an issue with your game server, please right-click on the server and go to  `Troubleshoot > Run server without seDirector`
- **For any problem:** If you still have the **same** problem when performing the task outside of seDirector, then the problem is **not** with seDirector. If that's the case, then although some of the community members may join in to help assist, the problem is technically unrelated to seDirector itself, and you may find a quicker answer on the [SourceMod forum](https://forums.alliedmods.net), [Reddit](https://reddit.com), or other forum sites.

# Most Common Fixes
- Restart Windows
- Update Windows to the latest updates
- Update .NET Framework to the [latest version](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net48-offline-installer)
- Run `sfc /scannow` to ensure no Windows file corruption (restart computer after running)
- Run `DISM /Online /Cleanup-Image /RestoreHealth` to ensure the system file health is completely normal (restart computer after running)
- Update SourceMod and Metamod
- Update the SourceMod plugins

# Players/Map Not Updating
- Make sure you have the seDirector plugin installed, as it it required for this feature to work.
- Check the server properties > Automation tab.

# RDP / Freezing Issues
- Make sure to read the the [Most Common Fixes](#most-common-fixes) section.
- Log into Windows locally, whether by having the computer automatically log in and locking, or by using a direct remote access program like TeamViewer (non-RDP)
- In the past, RDP has had a bug where if you restart the computer, then log in to RDP, seDirector may freeze, but if you have the computer log in automatically, or if you log in through TeamViewer **first**, and then log in through RDP after you've already logged into the user profile, seDirector doesn't freeze. This is due to some glitch in the way RDP works. We haven't seen this happen in years, but it may still affect some computers.
- You may try disabling `WDDM graphics display driver for Remote Desktop Connection` through [Group Policy](https://admx.help/?Category=Windows_10_2016&Policy=Microsoft.Policies.TerminalServer::TS_SERVER_WDDM_GRAPHICS_DRIVER) or the [registry](https://community.spiceworks.com/topic/2318824-windows-10-v21h1-and-rdp-wddm-bug) by using this command:
```powershell
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" /v "fEnableWddmDriver" /t REG_DWORD /d 0 /f
```
- And also make sure you don't have any session limits enabled in Group Policy for Remote Desktop Services
- Ideally, you want to port forward the RDP port for TCP and UDP ports, as that is the fastest connection rather than just TCP
- If all else fails, try this: Close seDirector on the **server**, then run this command in PowerShell on the **client** machine (any computers you're connecting **from**, not the server) then restart your computer, then open seDirector on the server again:
```powershell
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services\Client" /v fClientDisableUDP /d 1 /t REG_DWORD
```

# Freezing When Opening seDirector
- Try pinging `google.com`. If you do not get a reply from Google but you get a reply from other websites, put a check on the option in `Tools > Options` that says `Use Baidu instead of Google to check for Internet connectivity`.
- If you still have issues, create a new empty text file in `C:\Program Files\seDirector` with a filename of `no.ping`. This may cause other problems, so only do this as a last resort.

# Discord Webhook Not Working
- Try enabling the option in `Tools > Options` that says `Use Discord relay`

# Check Log Files
- If you're having a weird bug and don't see anything wrong, look in `C:\Program Files\seDirector` for a file called `sedirector_error.log`. If you see that and there's a recent entry, post that in the [#support channel on Discord](https://sedirector.net/support).
- Check Event Viewer and search for `seDirector`. If you see any `Error` or `Warning` entries, post them in the [#support channel on Discord](https://sedirector.net/support). `Information` can be ignored.

# Server Crashing
- Make sure your game server is up to date. Temporarily turn on the `Validate update every time` under `Automation` in the server's `Properties` window. Turn it back off when you're done. That will verify every file is the correct file.
- Try using the options under the `Troubleshooting` menu.
- If your server runs *without* seDirector (last option in `Troubleshooting` menu), then the issue is **NOT** with seDirector.
- **Note:** seDirector does not make `srcds.exe`, any other games, or SourceMod/Metamod, we just provide the software to make it easy to manage your game server. :blush:
- If your server works without addons, the problem is within one of the addons itself like SourceMod/Metamod. Most of the time when a server crashes it is due to a SourceMod plugin, or SourceMod/Metamod needing to be updated to a newer version.
- Temporarily move your SourceMod plugins to another folder and run the server. If your server doesn't crash, it's a plugin issue. Look in your server's window for any indicator of the crash, and/or move plugins back one-by-one until the crash occurs and you identify which plugin it is. Try reaching out to the plugin developer on the [AlliedMods forum](https://forums.alliedmods.net).
- [Here is a simple flow chart](https://mermaid.live/view#pako:eNptlEtz2jAQx7_KVpdeCJPwxplpJ8EJIQlJG9pDazgo1gKaCC0jySSU8N0ryzzcaXzwQ_rtf5_yhqUkkEVsZvhyDj_i87EGuEhGaFZoQJMDk2kt9WwCJydf4DJ5yjS8SjenzIHFWBpMHZlJsLsMTC8wtlDwmJUCS-jBmgtB2haWvWAZb2JCC9LBK5mXr9uwFedb77_QvsNVMqIFurkPJ6iUVKvQJ3AEsbQpGQHeDy1RA9cwsDbDSUnrgd7hOhm4zxb4Ps6loWeFiyr0SDupM8zFpCXF3c72OoTYLyf3USb9gN18lMnNMZNBcpHbeA8-tgoo-YJqDUuVzaRf1DCizKQ4JFGIDoLobTKkFQJXak9OpfJeuBZgUPFMp_OCvw383UdB3B2DuE8eNQJNwc1xp-hpGz7lsWj3QWyYR3ygyBs-r_NHwQwD87D5uRS-YDusAuJ__w9H_49Jn0h8mpTW89Z8S_Ie8NTtsxS4QuW7uZuyuwP5vTQPqCwWQ1Huxs2BfUrCHOznJvRPOotqWpBPIYNRaG9WZJHXdcWVDB8-BrMOBZ-cswpboFlwKfzJ2eTWY-aLtsAxi_yrwCnPlBuzsd56lGeORmudssgZ32xWqMeS-zO3-HfxSkg_yyyacp9NhS25ZtGGvbGoXWtUW-1ap9Npt-qtWrfC1iyqV7uNbrfW7LaanVN_a24r7A-R1zyrnhbXWbvdbNTbZ80g9jtsFg4xuBoWpz_8BLZ_AYeIVOc) to help troubleshoot when a game server is not working. You can scroll up or down to zoom in and out, drag to move.

[![Server Troubleshooting Flowchart](https://github.com/seDirector/App/assets/49938263/5d19f030-e9b7-4d73-9b52-1d5d32af550e)](https://mermaid.live/view#pako:eNptlEtz2jAQx7_KVpdeCENIeDkz7SRxQgiBtKE9tIaDYi2gidAykkxCCd-9sszDncYHP6Tf_vcpb1hKAlnEZoYv5_AjvhhrgMtkhGaFBjQ5MJnWUs8mcHLyBa6Sp0zDq3RzyhxYjKXB1JGZBLurwFwHxhYKHrNSYAk9WHMhSNvC8jpYxpuY0IJ08Erm5es2bMX51vsvtO9wk4xogW7uwwkqJdUqdAkcQSxtSkaA90NL1MA19KzNcFLSGtI73CY999kC38e5NPSscFGFa9JO6gxzMWlJcbezvQ0hdsvJfZRJN2B3H2Vyd8ykl1zmNt6Dj60CSr6gWsNSZTPpFzWMKDMpDkgUor0gep8MaIXAldqTU6m8F64FGFQ80-m84O8D3_8oiP4xiIfkUSPQFNwcd4qetuFTHov2EMQGecQHirzh8zp_FMwgMMPNz6XwBdthFRD_-x8e_T8mXSLxaVJaz1vzLcl7wFO3z1LgCpXv5m7K-gfye2keUFkshqLcjbsD-5SEOdjPTeifdBbVtCCfQgaj0N6syCKv64orGT58DGYdCj65YBW2QLPgUviTs8mtx8wXbYFjFvlXgVOeKTdmY731KM8cjdY6ZZEzvtmsUI8l92du8e_ijZB-llk05T6bCltyzaINe2NRq35ebbbq7Xa71Txr1jsVtmbRWbVz3unUG51mo13zt8a2wv4Qec3Tam13tU9btVqrWQ9iv8Nm4RCDq0Fx-sNPYPsXhgxU3g)

# Installer DLL Issue
If you're seeing this message...

```
There is a problem with this Windows Installer package. A DLL required for this install to complete could not be run. Contact your support personnel or package vendor.
```

That is not an seDirector error, but an issue with Windows Installer or Windows itself.

To resolve, let's unregister and re-register Windows installer.
1. Open Command Prompt as Administrator
2. Type `msiexec /unreg` and press enter
3. Type `msiexec /regserver` and press enter
4. Restart the computer

If that does not help, visit this page and run the [Microsoft Troubleshooter for Windows Installer](https://support.microsoft.com/en-us/topic/fix-problems-that-block-programs-from-being-installed-or-removed-cca7d1b6-65a9-3d98-426b-e9f927e1eb4d).

# Support / Reporting Bugs
Please use the [#support](https://sedirector.net/support) channel on our Discord server to first to make sure the bug is happening for others. If everyone else is experiencing the same issue then please create a new [Issue](https://sedirector.net/bugs).

**Bug tracker:** https://sedirector.net/bugtracker