BetterRTP's horizontal search region controls where the plugin looks for a safe destination. Safety checks, biome restrictions, protected regions, and vertical bounds still apply.

**Availability:** Rectangle regions are supported since **BetterRTP 3.7.3**. Older releases support square and circle only. Existing square/circle configurations do not need to change.

## Shape overview

![Top-down RTP search regions: square and circle have an excluded inner area controlled by MinRadius; rectangle uses absolute MinX, MaxX, MinZ, and MaxZ bounds.](images/rtp-shapes.png)

Blue shading marks the search region. The dashed orange area is excluded by `MinRadius`; set it to `0` to include the center of a square or circle. Rectangles use absolute coordinates and do not need to be centered on the world origin. The diagrams are schematic and show regions before world-border clipping or safety checks.

| Shape | Search area | Settings |
| --- | --- | --- |
| `square` | Square centered on X/Z; the minimum radius excludes an inner square. | `CenterX`, `CenterZ`, `MinRadius`, `MaxRadius` |
| `circle` | Circle centered on X/Z; the minimum radius excludes an inner circle. | `CenterX`, `CenterZ`, `MinRadius`, `MaxRadius` |
| `rectangle` | Independent horizontal limits, including asymmetrical or long, narrow regions. | `MinX`, `MaxX`, `MinZ`, `MaxZ` |

## Square and circle

A conventional square region in `config.yml`:

```yaml
Default:
  Shape: square
  CenterX: 0
  CenterZ: 0
  MinRadius: 100
  MaxRadius: 1000
  UseWorldBorder: false
```

Change `Shape: circle` to search a circular ring with the same radii. Set `MinRadius: 0` to include the center. The maximum radius must exceed the minimum.

Since 3.7.3, fresh searches and queued destinations share the same shape and world-border bounds. Circle queue checks use radial distance, and square sampling covers the full allowed square ring. Invalid bounds fail the search instead of producing coordinates outside the configured region.

## Rectangle settings

- `MinX`, `MaxX`, `MinZ`, and `MaxZ` are absolute, inclusive block coordinates. Negative coordinates and a single row or column are valid. Each minimum must be no greater than its maximum.
- `CenterX`, `CenterZ`, `MinRadius`, and `MaxRadius` are ignored in rectangle mode; they can remain in the configuration for square/circle overrides.
- `UseWorldBorder: true` limits the rectangle to the intersection with Minecraft's world border, without moving its center. If the intersection is empty or the bounds are invalid, no destination can be found.
- Omitting an override coordinate inherits its corresponding `Default` coordinate. Existing square/circle configurations do not need to change.

These examples are independent snippets. Merge them into your existing files, use the names of your actual loaded worlds, then run `/rtp reload`. Do not create duplicate YAML section keys.

### Default world

In `config.yml`, set the rectangle inherited by worlds using `Default`:

```yaml
Default:
  Shape: rectangle
  MinX: -1000
  MaxX: 3000
  MinZ: -500
  MaxZ: 500
  UseWorldBorder: false
```

This area contains 4,001 possible X coordinates and 1,001 possible Z coordinates. The actual safe destinations depend on the terrain and your other settings.

### Custom world

Override the search region in one world without changing `Default` for other worlds:

```yaml
CustomWorlds:
  - survival:
      Shape: rectangle
      MinX: -500
      MaxX: 1500
      MinZ: 200
      MaxZ: 800
      UseWorldBorder: false
```

You can also override only the values you need. For instance, with the default rectangle above, this custom world changes X only and inherits the shape and Z boundaries:

```yaml
CustomWorlds:
  - resource_world:
      MinX: 0
      MaxX: 2000
```

### Permission group

Give a VIP group an alternative rectangle in `survival` with the permission `betterrtp.group.vip`:

```yaml
PermissionGroup:
  Enabled: true
  Groups:
    - vip:
        - survival:
            Priority: 0
            Shape: rectangle
            MinX: -4000
            MaxX: 4000
            MinZ: -1000
            MaxZ: 1500
            UseWorldBorder: true
```

Lower numerical priorities win when several groups match. A selected named location takes precedence over the group configuration.

### Named location

In `locations.yml`, create a rectangular destination accessible via `/rtp location mining_zone`:

```yaml
Enabled: true
RequirePermission: false
UseLocationIfAvailable: false
UseLocationsInSameWorld: true

Locations:
  - mining_zone:
      World: survival
      Shape: rectangle
      MinX: 2000
      MaxX: 3500
      MinZ: -800
      MaxZ: -200
      UseWorldBorder: false
```

Players need `betterrtp.location` to use the command. With `UseLocationsInSameWorld: true`, they must be in the matching world unless they have `betterrtp.bypass.location`. Enable `RequirePermission` to require `betterrtp.location.mining_zone` too. Keeping `UseLocationIfAvailable: false` reserves the region for explicit location commands.

### In-game editing

Administrators with `betterrtp.edit` can use the existing edit commands to set bounds. Set the coordinates first, then select the shape:

```text
/rtp edit customworld survival min_x -500
/rtp edit customworld survival max_x 1500
/rtp edit customworld survival min_z 200
/rtp edit customworld survival max_z 800
/rtp edit customworld survival shape rectangle
```

The same fields work with `/rtp edit default`, `/rtp edit permission_group vip survival`, and `/rtp edit location mining_zone` when the relevant setup exists and is enabled. Run `/rtp info world survival` or `/rtp info player <player_name>` to inspect the applicable settings; rectangle regions report effective bounds.

For configuration format and settings, see [Config](Config), [Locations](Locations), and [World Setup Types](World-Setup-Types).
