Welcome to the Official wiki of **[BetterRTP](https://www.spigotmc.org/resources/36081/)**!  

This wiki will help how to set up BetterRTP and the premium [Addons](https://www.spigotmc.org/resources/betterrtp.86033/) plugin!

## File Configurations ##
   * [Config](Config): Learn the configuration file.
   * [Economy](Economy): View all the economy settings
   * [Effects](Effects): Learn how to make some cool animations
   * [Signs](Signs): Create interactable rtp signs
   * [Locations](Locations): Create pin pointed areas of interest
   * [Placeholders](Placeholders): Placeholders when PlaceholderAPI is installed

## Resources ##
   * [World Setup Types](World-Setup-Types): List of editable values for each RTP configuration
   * [RTP Player Command](RTP-Player-Command): Temporary radius, center, shape, and flag options for teleports
   * [Permissions](Permissions): View the full list of permissions
   * [RTP Usage Limits](RTP-Usage-Limits): Rolling quotas, per-world counts, permission overrides and administrative resets
   * [Config Files](https://github.com/RonanPlugins/BetterRTP/tree/master/BetterRTP-Core/src/main/resources): View default BetterRTP configuration files
   * [Addons Config Files](https://github.com/RonanPlugins/BetterRTP/tree/master/BetterRTPAddons/src/main/resources): View default BetterRTP Addons configuration files
   * [Web Configuration Editor](Web-Configuration-Editor): Edit, download, or sync plugin configurations
   * [RTP Shapes and Regions](RTP-Shapes-and-Regions): Square, circle, and rectangle configuration examples

## BetterRTP 3.7.3

- Adds [rectangle regions](RTP-Shapes-and-Regions) with independent X/Z bounds for defaults, custom worlds, permission groups, and named locations.
- Fixes square/circle coordinate sampling and applies consistent shape and world-border checks to queued destinations.
- Fixes protection-plugin load ordering for MinePlots, HuskTowns, FactionsBridge, and CrashClaim, and recognizes both `hClaims` and the legacy `hClaim` plugin name.
- Includes rectangle fields in editor schema version 4; the web editor needs the published schema and a website rebuild to expose them.

Separately, BetterRTP Addons 1.8.13 improves [FloorRipple arrival effects](BetterRTP-Addons#floorripple) by waiting for terrain beneath the player. Addons has its own version and JAR.

## Support

BetterRTP supports Bukkit/Spigot, Paper, and Folia. Use an up-to-date build compatible with your server version. For help diagnosing RTP settings, run `/rtp info` or `/rtp info world <world_name>`. In current builds, log upload actions share information with [mclo.gs](https://mclo.gs) only when an administrator chooses to upload. Review logs before sharing; the upload limit is 5 MiB.

## Other
   * [API](API): Learn how to use the internal API that BetterRTP supplies
   * [BetterRTP-Addons](BetterRTP-Addons): View the addons plugin that add more functionality to BetterRTP!
