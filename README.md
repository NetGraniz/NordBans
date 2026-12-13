# NordBans

Temporarily ban players on Paper and Folia and optionally keep banned players out of the NordQueue game server.

## Install

1. Download [NordBans-2.0.1.jar](https://github.com/NetGraniz/NordBans/releases/download/v2.0.1/NordBans-2.0.1.jar).
2. Stop your Paper or Folia server. Put the JAR in its `plugins` folder. Remove any older NordBans JAR.
3. Start it to create the settings files.

Supports Minecraft 26.3. Built with Java 25.

## Commands and permissions

**Grant ban and unban permissions explicitly, even to operators.** The admin permission only allows reloading settings.

| Example | What it does | Permission | Default |
| --- | --- | --- | --- |
| `/tempban Alex 2h Spamming` | Ban Alex for two hours. | `nordbans.tempban` | Nobody |
| `/unban Alex` | End the ban early. | `nordbans.unban` | Nobody |
| `/nordbans reload` | Apply message and duration changes. | `nordbans.admin` | Operators |

Use one duration such as `30m`, `5h` or `1d`. A reason is required. Bans expire automatically.

## Settings

- In `plugins/NordBans/config.yml`, change `maximum-duration-days` to set the longest allowed ban. The default is 365 days. Restart after changing `storage` settings.
- Keep `plugins/NordBans/bans.db` when moving the server. It holds active bans.
- If you use NordQueue, set `nordbans-database-path` in the proxy's `plugins/nordqueue/config.properties` to the same file. The proxy needs read access. Run `/nordqueue reload` and check `/nordqueue health`.

## License

Current development on `main` is licensed under [GNU GPL v3.0 only](LICENSE). The latest published release remains available under the MIT License stated on its release page.
