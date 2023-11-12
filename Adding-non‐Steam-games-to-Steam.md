**This guide was written for macOS Sonoma. The instructions below should still work for other versions of macOS, but there may be some slight differences.**

If you run into any unexpected issues while following this guide, please feel free to send a DM on discord to `toebean` (that's me) explaining the issue and I'll reply when I remember to check my message requests.

***

On macOS, the best way to run Unity games with BepInEx mods is to launch the game with Steam. Luckily, Steam provides a way to launch non-Steam games!

**ℹ️** This guide uses Untitled Goose Game on Epic Games Launcher as an example, but the instructions should work for other games or other platforms - the most important thing is finding the location of your game's app on your Mac, and adding it to Steam.

1. First, you'll want to open the folder where your game's app is located in Finder (e.g. `Untitled Goose Game.app`)

   1. Find the game in your Epic Games Launcher library, then right-click it and choose `Manage`.
      
      <img width="437" alt="Right-clicking Untitled Goose Game in the Epic Games Launcher and selecting the Manage option" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/c0cd2215-fefa-4a8f-85c3-aa01b23e629a">
      
   1. On the Installation line, there is a folder icon next to the UNINSTALL button. Click the folder icon to open the folder where the game is installed in Finder.
      
      <img width="710" alt="Hovering over the folder icon in the Untitled Goose Game properties window of the Epic Games Launcher" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/9d89d86c-9afa-4865-baa4-f4b475cfbad7">
      
   1. Hold the `⌥` (option) key to reveal the path bar at the bottom of the Finder window, and make a note of the path. We'll need to know this when we add it to Steam.
      
      <img width="920" alt="A screenshot of a Finder window open at the location of the Untitled Goose Game app, with the path bar revealed at the bottom" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/cd87313e-bc36-4793-ad42-ff112df4f4a8">
      
      You will likely want to keep this Finder window open so you can come back to it later.
      
1. Now let's go ahead and add the game to Steam as a non-Steam game, so that we can use Steam to launch the game with BepInEx mods:
   
   1. With Steam open, look for the menu bar at the top of your screen and click `Games` -> `Add a Non-Steam Game to My Library...`
      
      <img width="595" alt="Using the Steam menu bar to open the interface for adding non-Steam games" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/f36d4899-de3a-4b1e-8ae2-6bd0f0db8171">
      
   1. In the window that opens up, if your game is in the list, you can simply tick the box next to it. Otherwise, follow these steps:
      
      1. Click `Browse` at the bottom of the `Add Non-Steam Game` window.
         
      1. Navigate to the folder we noted earlier where your game's app is located, select the app and click `Open`.
         
         <img width="800" alt="Finding and selecting the game's app" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/773a9cfb-22bb-402b-8fa8-4cf390034c75">
         
         **ℹ️** _In the Epic Games Launcher, games are usually found in the `Shared` user folder. To navigate to the game, I had to click `Desktop` on the left, then hold the `⌥` (option) key and click `Users` in the path bar at the bottom, and from there I could navigate into `Shared` -> `Epic Games` -> `UntitledGooseGame` and select the game's app (`Untitled Goose Game.app`)._
         
   1. With the app selected in the `Add Non-Steam Game` window, click `Add Selected Programs` at the bottom.
      
      <img width="700" alt="A screenshot of the Add Non-Steam Game window, with Untitled Goose Game selected" src="https://github.com/toebeann/BepInEx.Subnautica/assets/45315526/b7440fc1-99a4-4284-b60a-75728bf2244c">
      
With the game added to Steam, you can now launch the game with Steam, and change the Steam launch options as desired - perfect for running BepInEx mods on macOS!

***

If you ran into any unexpected issues while following this guide, please feel free to send a DM on discord to `toebean` explaining the issue and I'll reply when I remember to check my message requests.