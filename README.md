# ZenHomes 1.0.0
Premium homes plugin for Paper 1.21.x. Requires Java 21.

## Build
Run `mvn clean package` from this folder. The plugin JAR is created at `target/ZenHomes-1.0.0.jar`.

## Build from Android
1. Create a GitHub repository and upload all files from this project (including the `.github` folder).
2. Open the repository's Actions tab.
3. Run the `Build ZenHomes` workflow (or push to `main`).
4. Download the `ZenHomes-JAR` artifact from the completed workflow.

## Install
Put `ZenHomes-1.0.0.jar` in your Paper server's `plugins` folder and restart the server. Edit `plugins/ZenHomes/config.yml` to customize limits, GUI title, messages and teleport delay.

## Commands
- `/home` - open GUI
- `/home <name>` - teleport
- `/sethome <name>` - create/update a home
- `/delhome <name>` - delete
- `/renamehome <old> <new>` - rename
- `/zenhomes reload` - reload config

## Permissions
- `zenhomes.limit.5` - at least 5 homes
- `zenhomes.limit.10` - at least 10 homes
- `zenhomes.limit.30` - at least 30 homes
- `zenhomes.limit.50` - at least 50 homes
- `zenhomes.bypass.limit` - unlimited homes
- `zenhomes.admin` - admin reload command

The highest applicable limit permission is used. The default limit is 30.
