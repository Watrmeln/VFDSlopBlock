# SlopBlock
### by VFD Workshop

The Roblox Transit Community, and thus Roblox as a whole has a **problem.**
Games created entirely by AI have begun to creep onto the platform and steal players from hard-working creatives and their labors of love.
We have compiled a list of groups known to have been making games generated almost entirely by AI with little human oversight in their building, code, or UIs.
As of now, the script is quite limited in scope, but will be updated as we find more groups that hold entirely agent-generated games, and there are provisions for blocking based off of user gamepasses.

**YOU CAN HELP!**
Submit an issue under this repo to flag a potentially AI-generated game or a group making them (group ids & gamepass ids help, no user ids), and I will review it and if it seems to be AI, it will be added to the list. It doesn't have to be transit-specific.

### HOW TO USE IT
The script is as easy to use as possible. Simply download the latest version from the releases tab (it doesn't auto-update sadly) and follow these simple steps. The script does the rest!

1. Set the Mode
* Under the script, there is a boolvalue called KickPlayer. When set to true, it will kick the player and display the name of the first hit in the blacklist. When set to false, it will display a popup containing an explanation of the script, and a scrolling list of all the blocked groups the user is in and a one-time (if the player doesnt buy any new ones) popup if there are any gamepass hits.
2. Move everything!
* The RemoteFunction (pink icon) goes to ReplicatedStorage.
* The Server Script (white icon) goes to ServerScriptService.
* The LocalScript (blue icon) goes to **ReplicatedFirst** (immediate trigger) or **StarterPlayerScripts** (if you want to manually trigger it).
* Delete the readme script and the folder containing it.

Check back here every so often, watch the repository, or join [our discord](https://discord.gg/qmzdqEsW85) for updates to the code and filter lists.
