# Installation

## Requirements

- **Paper** 1.21.4 (or a Paper-compatible server)
- **Java 21+**

## Install the plugin

1. Download the latest `DuelPlugin-*.jar` from the [Releases](https://github.com/tear360/fedora-club-pvp-plugin/releases) page.
2. Put the `.jar` inside the `plugins/` folder of your Paper server.
3. Restart the server.
4. The plugin generates automatically:
   - `plugins/DuelPlugin/config.yml` — main configuration
   - `plugins/DuelPlugin/lang/` — the 4 language files (`en_us.yml`, `fr_fr.yml`, `de_de.yml`, `es_es.yml`)
   - The data files (`arenas.yml`, `lobby.yml`, `players.yml`, `settings.yml`, `friends.yml`, `parties.yml`, `ranks.yml`, `bans.yml`, `mutes.yml`, `reports.yml`, `vip.yml`) are created on first use.

## Build from source

```bash
# Requires Maven and JDK 21+
git clone https://github.com/tear360/fedora-club-pvp-plugin.git
cd fedora-club-pvp-plugin
mvn clean package
```

The JAR is produced in `target/DuelPlugin-<version>.jar`.

## First start

1. Set the lobby spawn: stand where you want the spawn and run `/da setlobby`.
2. Create at least one arena for each game mode you want to use (see [Arenas](Arenas)).
3. (Optional) Configure the Discord bot in `config.yml` (see [Discord Integration](Discord-Integration)).
4. (Optional) Configure `github-repo` in `config.yml` to enable the auto-update check.

> **Note on soft-dependencies:** the plugin *soft-depends* on `ProtocolLib`, `ProtocolSupport`, `ViaVersion`, `ViaBackwards`, `ViaRewind` and `Geyser-Spigot`. It works without them, but installs them to respect them when present.