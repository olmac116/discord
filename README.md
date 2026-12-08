## OpenAction Discord plugin

An OpenAction ([OpenDeck](https://github.com/nekename/OpenDeck) / [Tacto](https://tacto.rivul.us)) plugin for controlling the Discord desktop client, but with extra support for 3rd party discord clients
<br/><br/>

<b>Please note, the fixes made to this codebase written by AI.</b><br/>
Why? I loved using the [OpenActionPlugins/discord](https://github.com/OpenActionPlugins/discord) plugin until I switched to Equibop.
When I made the switch, I noticed that the plugin's buttons stopped working which really annoyed me because I think its a great plugin, so I decided to I decided to get AI to fix it, as I don't understand Rust enough to write it myself nor have the time to learn it. This does not mean that the updated code was not peer-reviewed! I reviewed the changes myself and researched what each change does.

#### Installation

Install OpenDeck by following its [official installation guide](https://github.com/nekename/OpenDeck#installation).

To add this custom plugin manually:

1. Download the ZIP file from this project's Releases.
2. In OpenDeck, open Settings and choose **Open config directory**. Open or create the `plugins` folder inside it.
3. Extract the ZIP directly into `plugins`, keeping its root `com.discordFixed.fixed` folder intact. Do not extract only the files inside that folder.
4. Restart OpenDeck.

Typical plugin folder locations:

| OpenDeck installation        | Plugin directory                                             |
| ---------------------------- | ------------------------------------------------------------ |
| Windows installer            | `%APPDATA%\opendeck\plugins\`                                |
| macOS app                    | `~/Library/Application Support/opendeck/plugins/`            |
| Linux package / setup script | `~/.config/opendeck/plugins/`                                |
| Linux Flatpak                | `~/.var/app/me.amankhanna.opendeck/config/opendeck/plugins/` |
| Linux AppImage               | `~/.config/opendeck/plugins/`                                |

The installed plugin should be at `plugins/discordFixed.sdPlugin/manifest.json`. OpenDeck recommends avoiding AppImage releases because they can have problems. See the [OpenAction plugin structure docs](https://openaction.amankhanna.me/overview#plugin-structure) for details.

#### Actions

- Toggle Mute
- Toggle Deafen
- Push to Mute
- Push to Talk
- Toggle Voice Input Mode
- Toggle Video
- Toggle Screen Share
- Volume Control
- User Volume Control
- Set Audio Device
- Text Channel
- Voice Channel
- Soundboard
- Notifications
