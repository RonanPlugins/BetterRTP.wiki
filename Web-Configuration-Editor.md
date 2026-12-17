Edit your configuration online using MineCentral. The editors support starting with defaults or uploading your existing YAML, editing the form or source YAML, and downloading the configuration. You can also synchronize a saved configuration directly to your server using a matching up-to-date plugin build.

- [BetterRTP editor](https://www.minecentral.net/plugins/betterrtp/editor)
- [BetterRTP Addons editor](https://www.minecentral.net/plugins/betterrtp-addons/editor)

## Synchronize BetterRTP from Minecraft

1. Run `/rtp editor` on your server and open the private link.
2. Edit the configuration online and select **Save and get sync command**.
3. Run `/betterrtp editorsync <token>` in Minecraft to apply it.

The console or players with `betterrtp.editor` (default: op) can use these commands.

## Synchronize BetterRTP Addons

1. Install updated, matching builds of BetterRTP and BetterRTP Addons.
2. Run `/rtp addons editor` and open the private link.
3. Edit the configuration and select **Save and get sync command**.
4. Run `/betterrtp addons editorsync <token>` to apply it.

The console or players with `betterrtp.addon.editor` (default: op) can use these commands.

## What happens when you sync?

- Upload links expire after 24 hours; each sync token is one-time-use and expires after 15 minutes. Keep both private.
- No server files change until the sync command runs.
- The plugin validates `config.yml`, saves a backup in `editor-backups`, replaces the config, then reloads it. If the reload fails after writing, the new file remains in place and the server reports the error.
- No MineCentral account or premium subscription is required to edit, download, or synchronize supported configurations.
- The editor's schema follows stable plugin releases. Newly added settings may not appear until a stable release publishes the schema and the website has been rebuilt. BetterRTP 3.7.3 includes rectangle fields in schema version 4. If these fields are not yet visible in the form, edit the YAML directly using the [rectangle examples](RTP-Shapes-and-Regions) and run it on BetterRTP 3.7.3 or newer. For rectangle settings and examples, see [RTP Shapes and Regions](RTP-Shapes-and-Regions).

See [Config](Config) and [BetterRTP Addons](BetterRTP-Addons) for configuration options.
