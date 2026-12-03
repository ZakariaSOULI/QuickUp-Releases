# QuickUp — SS IPTV Uploader + Link to M3U

**Created by Zakaria SOULI**  
Copyright © 2026 Zakaria SOULI. All rights reserved.

QuickUp turns Xtream/IPTV links into clean `.m3u` playlists and helps you upload them to SS IPTV.

## Download

Get the latest `QuickUp.exe` from the **[Releases](../../releases/latest)** page.

- Windows 10/11
- .NET Framework 4.x (included with Windows)
- No installer — just run the `.exe`

## What it does

- Accepts `get.php`, `player_api.php`, or any direct `.m3u` / `.m3u8` link
- If the provider blocks `get.php` (HTTP 884 / empty body), it builds the playlist from the **Xtream API** automatically
- **Split: Live + VOD** — writes `<name>_live.m3u` and `<name>_vod.m3u`
- **LIVE only** / **VOD only** buttons
- Per-section entry cap
- SS IPTV upload helper: opens the official playlist editor and copies the code + file path(s)

## SS IPTV quick start

1. TV → SS IPTV → Settings → General → **Get code**
2. Type the code in QuickUp → **Open upload page**
3. On the page: **ADD DEVICE → Choose file → Save**
   - Live file → **My playlist**
   - VOD file → **My Videos**

## Security

The released binary is strong-name signed and obfuscated. The source code is
proprietary and is not published in this repository.

## License

Proprietary. See [LICENSE](LICENSE). No copying, redistribution, resale or
removal of credits without prior written permission.

*SS IPTV and Xtream Codes are trademarks of their respective owners. This
project is not affiliated with or endorsed by them.*
