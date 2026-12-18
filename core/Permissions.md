#### Common permissions and their descriptions. See the [bundled permissions.yml](https://github.com/RonanPlugins/BetterRTP/blob/master/BetterRTP-Core/src/main/resources/permissions.yml) for more.

---
### Tip ###
The "chidlren" node means what other permissions are also included in the parent permission
`betterrtp.*` grants the permissions listed as its children, rather than every possible permission; assign administrative permissions only to trusted staff.


```yaml
permissions:
    betterrtp.*:
        children:
            betterrtp.use: true
            betterrtp.world.*: true
            betterrtp.bypass.*: true
            betterrtp.player: true
            betterrtp.reload: true
            betterrtp.updater: true
            betterrtp.biome: true
    betterrtp.world.*:
        description: RTP in all enabled worlds
    betterrtp.bypass.*:
            children:
                betterrtp.bypass.cooldown: true
                betterrtp.bypass.delay: true
                betterrtp.bypass.economy: true
    betterrtp.use:
        description: Use RTP command
        default: true
    betterrtp.world:
        description: Use world command
    betterrtp.player:
        description: RTP another player
    betterrtp.biome:
        description: RTP to specific biomes
    betterrtp.group.*:
        description: Use a permission group to rtp with different restrictions
    betterrtp.sign:
        description: Ability to create an RTP sign
    betterrtp.bypass.cooldown:
        description: Bypass cooldowns
    betterrtp.bypass.delay:
        description: Bypass delays
    betterrtp.bypass.economy:
        description: Bypass economy
    betterrtp.reload:
        description: Reload the config
        default: op
    betterrtp.updater:
        description: Get notification on new updates
        default: op
    betterrtp.info:
        description: View info about all worlds rtp will work in
        default: op
    betterrtp.test:
        description: While debugger enabled, be able to test particles, potion effects and sounds
        default: op
    betterrtp.edit:
        description: Edit RTP settings
        default: op
```

Additional permissions:

| Permission | Description |
| --- | --- |
| `betterrtp.player.override` | Use the one-request region options of the [RTP player command](RTP-Player-Command) (default: op; also requires `betterrtp.player`). Requires a build containing PR #279. |
| `betterrtp.location` | Use `/rtp location <name>`. |
| `betterrtp.location.<location_name>` | Use a named location when `RequirePermission` is enabled. |
| `betterrtp.bypass.location` | Bypass the `UseLocationsInSameWorld` restriction. |
| `betterrtp.editor` | Open and apply Core web editor configurations (default: op). |
| `betterrtp.addon.editor` | Open and apply Addons web editor configurations (default: op). |

See [Web Configuration Editor](Web-Configuration-Editor) for both editor workflows.