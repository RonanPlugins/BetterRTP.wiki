There are four ways to configure an RTP search. The plugin uses a selected location when one is requested or automatically selected; otherwise it uses a matching permission group, a custom world, or the default settings, in that order.

### Setup Types
- **[Default](Config#default)**: Basic values every RTP attempt will use no matter what *- config.yml*
- **[Custom World](Config#customworlds)**: Only a specific world will use this setup *- config.yml*
- **[Locations](Locations)**: Used when a player executes '/rtp location <loc_name>' or when "UseLocationIfAvailable" is enabled *- locations.yml*
- **[Permission Group](Config#permissiongroup)**: Specific players setups when they have a `betterrtp.group.<group_name>` permission *- config.yml*

Omitted settings generally inherit the corresponding `Default` configuration. A named location or permission group is its own setup; do not assume every omitted setting inherits from the custom world.

**Example**: If a Custom World for the world names `overworld` has everything setup but is missing "MaxRadius", the value for the setup type `Default` will be used

---

### Available Values
Set values an RTP attempt will use, these can be used in any Setup Type

* #### UseWorldBorder
  Use Minecraft’s vanilla world border configured with `/worldborder`. For square/circle, the border supplies the center and limits the search. Rectangle mode instead clips its absolute coordinates to the border; it does not move the rectangle.
* #### Biomes
  Set a list of biomes you'd like to limit rtp to teleport to, view more biomes [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html)  
  **Caution:** *Limiting the amount of biomes allowed to rtp into will use up significant amount of more CPU and more attempts.*
* #### MaxRadius
  Maximum allowed radius from the center X/Z for `square` and `circle`. The world border limits the search when enabled.
* #### MinRadius
  Minimum distance from the center X/Z for `square` and `circle`. Set to `0` to allow the center; use a maximum radius greater than the minimum.
* #### CenterX / CenterZ
  The search center for `square` and `circle`. With `UseWorldBorder: true`, the vanilla world-border center is used.
* #### Shape
  The horizontal search shape. `square` (default) uses equal X/Z extents; `circle` uses radial distance. `rectangle` uses independent, absolute X/Z bounds and is available in builds including [PR #276](https://github.com/RonanPlugins/BetterRTP/pull/276). See [RTP Shapes and Regions](RTP-Shapes-and-Regions) for complete examples.
* #### MinX / MaxX / MinZ / MaxZ (rectangle)
  Inclusive, absolute block coordinates, not distances from a center. Only used for `Shape: rectangle`. Each minimum must be less than or equal to its maximum. Negative coordinates are supported, and omitted override coordinates inherit from `Default`. `CenterX`, `CenterZ`, `MinRadius`, and `MaxRadius` do not constrain rectangles.
* #### MinY
  Minimum Y to find a safe location, cannot be higher than 0  
  Default: 0  
* #### MaxY
  Maximum Y to find a safe location, cannot be lower than 64 (water level)  
  Default: 320
* #### RTPOnDeath *(Added in 3.6.12)*
  When true, when a player dies and has access to this rtp configuration when executing `/rtp`, they will be randomly teleported when they respawn (Delays CancelOnMove will be ignored)