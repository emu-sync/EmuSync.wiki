Game save detection is done using the [ludusavi-manifest](https://github.com/mtkennerly/ludusavi-manifest). EmuSync will periodically scan for updates to this manifest and game saves on your device, however this is very infrequent (about once every 6 hours).

You can manually trigger a new scan in the `This device` section under the `Game save detection` heading. Just use the `Scan now` button to rebuild your game suggestion list.

The game suggestion list is used when you configure you game syncs, so when you're adding or updating your games, you can use the suggestion list to make it easier.

## What if my game isn't in the list?

You game may not be in the list for a few reasons:
- PCGamingWiki has incorrect or missing data.
   - This is where the ludusavi-manifest pulls its data from.
- The ludusavi-manifest hasn't been updated with the latest data from PCGamingWiki.
- You have an illegitimate copy of a game, which is using a different save location from the legitimate version. I have tried my best to account for these, but it's probably not perfect.
- You're expecting to see emulated game saves - these aren't supported right now, sorry.