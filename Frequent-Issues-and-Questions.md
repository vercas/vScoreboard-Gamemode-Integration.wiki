##### Code for my gamemode doesn't load!
> If you have renamed a supported gamemode and/or changed its folder name, vScoreboard cannot know what the original was.  
> You should take the code from one of these integration files and merge it into your existing integration code.

##### My customization code errors out saying `attempt to index global 'vScoreboard' (a nil value)`
> That's because it loads before the scoreboard.  
> The fix is shown in the example customization file: most of it is inside a hook callback.  
> Simply do your actual customization inside the `vScoreboard_GamemodeStuffLoaded` hook.  

##### My customization file doesn't load at all!
> First of all, make sure it's in `lua/autorun/` and you did not copy this line:  
> ```lua
> if true then return end -- COMMENT THIS LINE OUT TO ENABLE THIS!
> ```

##### My customization file loads, but it doesn't do anything!
> Firstly, make sure there is no other hook with the same *subscriber name*.  
> In the example file, I named it `Example shenanigans`:
> ```lua
> hook.Add("vScoreboard_GamemodeStuffLoaded", "Example shenanigans", function(gamemodes)
> ```
> You should give the subscriber a unique name.  
> Secondly, pay attention to the hook library! The line quoted above uses a GMod hook.  
> But all the rest are vScoreboard hooks:
> ```lua
> 	vScoreboard.hook.Add("vScoreboard_PopulatePlayerProperties_AddInfo", "Example coins with copy", function(ply, ctrls, add)
> ```
> vScoreboard has its own hook library because it requires behaviour and performance that is lacking in the default one.

***

##### I can open the scoreboard, but it doesn't close!
> This means something is interfering with it.  
> Another addon is subscribing to the `ScoreboardHide` hook, and it returns a non-nil value.  
> A common instance of this is when refreshing DarkRP code. The solution is usually refreshing vScoreboard, by opening the `lua/autorun/client/vscoreboard.lua` file and saving it (without modification).