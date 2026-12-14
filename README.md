# TF2MicSpamAssistanceScript
This script works by using client RCON and reading the game console as well as interfacing with VLC Media Player using HTTP, this script is VAC free. It works using the same methods as Pazer's TF2 Bot Detector to interface with TF2 and does not do anything dangerous like injecting or hijacking.
### Dependencies

- Deno

- VLC Media Player

- Team Fortress 2

- npm rcon-srcds

- npm fast-xml-parser

- npm html-entities

### Instruction

- Running `deno install` command in the script directory will install the needed NPM dependencies

- Use HiFi-Cable by VB-CABLE to pipe audio to TF2

- Demo support will be enabled for all servers in TF2

- Please configure all paths and launch options in the config.toml file

- Please remove any TF2 mods you have that may overwrite con_logfile (Some huds may do this, mastercomfig does not do this)

- I have used Mp3tag to set artist and title metadata

- I recommend using VLC's built in filters to apply range compression to the audio, low audio volumes sound very bad with Steam's voice, also using the equalizer could probably mitigate compression artifacts, by default Steam's settings makes voices decode at 24khz so if someone would know how to mitigate that a bit with a filter that would be nice to know of.

- Recommended Steam console commands for improving voice quality, open the Steam console by running `steam://open/console`

@voice_minabs 0.01 (confirmed: This stops your voice record from cutting out when the volume gets too quiet, this value is non linear so 0.01 does not allow audio 15 times quieter than the default of 0.15)

~~voice_quality 10 (unconfirmed: speculation based on Steam using libopus for encoding, libopus' max quality encode is 10 so this is set to 10 to hopefully control the libopus encode quality)~~ This seems to control what codec Steam voice initializes, OPUS, OPUS PLC, and SILK have been discovered. More research needed.

~~voice_silk_bitrate 100000 (unconfirmed: it seems like this controls an older, no longer used voice encoding codec known as "silk". I increase this value when I micspam to hopefully help the quality anyways.)~~
This is only for SILK encoding, SILK can be created using voice_quality 0 however SILK seems to be a bit buggy and cuts out periodically so I wouldn't recommend it. OPUS seems to be hardcoded to be 32000, though I don't entirely know what I'm doing when looking at steamclient64.dll in IDA so I could be wrong.

voice_api_optimalrate 48000 (unconfirmed: this should only affect the quality of decoding voice according to the [Steam docs](https://partner.steamgames.com/doc/api/ISteamUser#GetVoiceOptimalSampleRate) but I think TF2 uses the value to set the voice encode sample rate as well when I skim over the source code)

### Binds
You can bind these TF2 commands to keys or just type them into the console to control VLC from within TF2:
- VLCPAUSE
- VLCNEXT
- VLCPLAY
- VLCINFO


VLC HTTP reference
https://github.com/videolan/vlc/blob/master/share/lua/http/requests/README.txt
