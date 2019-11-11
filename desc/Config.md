Here's the full config file and it's description of each section! Need the default file? Get it [here](files/config.yml)

## Summary ##
- [Language-File](#language-file)
- [Settings](#settings)
- [Default](#default)
- [BlacklistedBlocks](#blacklistedblocks)
- [DiabledWorlds](#disabledworlds)
- [CustomWorlds](#customworlds)
- [Override](#override)

---
### Language-File ###
Set the language, accessible at the [lang](All) file  

---
### Settings ###  
Basic plugin settings that can be disabled/changed
* #### RespectWorldGuard ####
    Should the plugin respect worldguard regions when attempting to teleport a player 
<!-- #### RespectGriefprevention #### -->
<!-- Should the plugin respect GriefPrevention regions when attempting to teleport a player? --> 
* #### MinRadius ####
    The default minimum value \(if worldborder is not set\)  
* #### MaxAttempts ####
    The maximum amount of tries to find a safe location before giving up.
* #### Cooldown ####
    The amount of time \(in seconds\) someone without the 'betterrtp.bypass.cooldown' permission must wait before rtp'ing again.  
    ```yaml
    Cooldown:
        Enabled: true
        Time: 60
    ```
* #### Delay ####
    Delay time someone types /rtp, to actually rtp'ing  
    ```yaml
    Delay:
      Time: 5
      CancelOnMove: true
    ```
* #### DisableUpdater ###
    Disable displaying when a new update is available?
    
---
### Default ###
Set defaults when a world is not [customized](#customworlds) below
* #### UseWorldBorder ####
  Use the vanilla worldborder of a world? \(Must set worldborder with the vanilla '/worldborder' command!\)  
* #### Biomes ####
  Set a list of biomes you'd like to limit rtp to teleport to, view more biomes [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html)  
* #### MaxRadius ####
  Maximum allowed radius from [CenterX](#centerx) and [CenterZ](#centerz) if useworldborder is false  
* #### MinRadius ####
  Minimum allowed radius from the worldborder or center
* #### CenterX ####
  Center X position that you'd like BetterRTP to function in any world if useworldborder is false  
* #### CenterZ ####
  Center Z position that you'd like BetterRTP to function in any world if useworldborder is false  

---
### BlacklistedBlocks ###
Info: A list of blocks you'd like to not have BetterRTP teleport a player onto  
Value Type: List  
Default Value:
```yaml
BlacklistedBlocks:
  - stationary_water
  - stationary_lava
  - water
  - lava
  - cactus
  - leaves
  - leaves_2
  - air
```

### DisabledWorlds ###
***
Info: A list of worlds to NOT allowed BetterRTP to function, only [overriding](#override) a world will allow it to function  
Value Type: List  
Default Value:
```yaml
DiabledWorlds:
  - world_nether
  - creative
```

### CustomWorlds ###
***
Info: Make custom worlds to have different values than the [default](#default)
Value Type: List of Sections Keys
Default Value:
```yaml
CustomWorlds:
  - _world:
      UseWorldBorder: false
      MaxRadius: 1000
      MinRadius: 100
      CenterX: 0
      CenterZ: 0
  - _world_nether:
      MaxRadius: 100000
      MinRadius: 1000
      CenterX: 123
      CenterZ: -123
      Biomes:
        - 'desert'
        - 'forest'
```
  
### Override ###
***
Info: Redirect one worlds '/rtp' command to another world
Value Type: List of Sections
Default Value:
```yaml
Override:
  world_nether: 'world'
  creative: 'world'
```
