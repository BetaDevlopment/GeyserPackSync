# GeyserPackSync Revived

A Velocity/BungeeCord plugin that uses [Geyser](https://geysermc.org/)'s API to give Bedrock Edition players a different resource pack on each backend server.

> **This is an updated and maintained fork of [onebeastchris/GeyserPackSync](https://github.com/onebeastchris/GeyserPackSync)**, brought up to date with current Minecraft versions (Java backends 1.18.2 through 26.2) and with fixes for open upstream issues.

**Download:** https://modrinth.com/plugin/geyserpacksync-revived

---

## Why does this plugin exist?

Bedrock Edition only accepts resource packs **once** — during login, before the player actually joins a server. Packs can't be swapped while the player is online.

GeyserPackSync works around this: when a Bedrock player switches to a server with a different pack, the plugin transfers them back to the proxy automatically. On reconnect, Geyser sends the correct pack for the server they were heading to, and the player lands where they intended with the right pack applied. Java players are never affected.

## What's new in this fork

- **Current version support** — built against the current Geyser API (2.11), Velocity 3.5, and BungeeCord 26.1. Works with Java backends from 1.18.2 up to 26.2, and with all Bedrock versions the current Geyser release supports.
- **`ignore-unconfigured-servers` option** *(default: on)* — servers without a configured pack folder are ignored entirely: players keep their current packs, and no transfer/reconnect is triggered. Fixes upstream issues [#28](https://github.com/onebeastchris/GeyserPackSync/issues/28) and [#29](https://github.com/onebeastchris/GeyserPackSync/issues/29).
- **More robust pack loading** a single broken pack file is logged and skipped instead of breaking pack loading for the whole session.
- **Stability fixes** — resolved several potential errors during server switching.

## Requirements

| | |
|---|---|
| Proxy | Velocity, BungeeCord, or Waterfall |
| Java | 21 or newer on the proxy |
| Geyser | A recent build on the proxy (2.6.2 minimum — latest recommended) |
| Floodgate | Optional, but recommended for more reliable Bedrock player detection |

Backend servers older than the current version work as usual through [ViaVersion](https://viaversion.com/) — the plugin itself places no limits on backend versions.

## Installation

1. Download the jar for your proxy from the [Modrinth page](https://modrinth.com/plugin/geyserpacksync-revived) and drop it in your proxy's `plugins` folder.
2. Restart the proxy. The plugin generates its config and a folder per configured server.
3. Open `config.yml`: set the `address`/`port` Bedrock players use to connect, list your `servers` (names must match your proxy config exactly), and pick a `default-server`.
4. Put the **Bedrock** resource packs (`.mcpack`/`.zip`) into the folder named after the server they belong to.
5. Run `/reloadpacks` or restart the proxy.

### Example config

```yaml
address: "play.example.com"
port: 19132

servers:
  - name: "lobby"
  - name: "skyblock"

default-server: "lobby"

kick-on-mismatch: false
kick-message: "Please connect again in order to join with the correct resource packs."

# Servers without a pack folder are left alone: players keep their
# current packs and no reconnect is triggered.
ignore-unconfigured-servers: true

debug: false
```

## Commands

| Command | Description | Permission |
|---|---|---|
| `/reloadpacks` | Reloads the config and all packs | `geyserpacksync.reload` |
| `/packsyncreload` | Alias of `/reloadpacks` | `geyserpacksync.reload` |

## Known limitations

- Forced hosts, or players logging back in directly to a non-default server, are not fully supported — the plugin can't know which pack to send before the first server is chosen. `kick-on-mismatch` controls what happens in that case.
- Pack swapping requires the automatic reconnect; that is inherent to how Bedrock handles resource packs and cannot be avoided.

## Building from source

```
./gradlew clean shadowJar
```

Requires JDK 21+. The deployable jars are produced in `velocity/build/libs/` and `bungeecord/build/libs/`.

## Credits & license

- Original plugin by [onebeastchris](https://github.com/onebeastchris) — all credit for the core design and implementation.
- Maintained fork by GalaxyModz Development.
- Licensed under the [MIT License](LICENSE), same as the original.

**Disclaimer:** this plugin requires Geyser but is not an official GeyserMC project. For help, open an issue on this repository.
