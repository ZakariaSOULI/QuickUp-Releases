# QuickUp - SS IPTV Uploader + Link to M3U

**Created by Zakaria SOULI**  
Copyright (c) 2026 Zakaria SOULI. All rights reserved.

QuickUp turns Xtream/IPTV links into clean `.m3u` playlists and uploads them to SS IPTV.

## Download

Get the latest `QuickUp.exe` from the **[Releases](../../releases/latest)** page.

- Windows 10/11
- .NET Framework 4.x (included with Windows)
- Chrome, Brave or Edge for direct upload
- No installer - just run the `.exe`

## What it does

- Accepts `get.php`, `player_api.php`, or any direct `.m3u` / `.m3u8` link
- If the provider blocks `get.php` (HTTP 884 / empty body), it builds the playlist from the **Xtream API** automatically
- **Full playlist** - writes `<name>_live.m3u` and `<name>_vod.m3u`
- **VOD only** / **LIVE only** buttons
- **Series** toggle - adds series episodes to the VOD file
- **Pick favorites** - category-based picker for Live and Movies; exports only the ticked items
- Per-section entry cap
- **Upload now** - uploads directly to SS IPTV with the connection code,
  using a hidden headless Chrome/Brave/Edge (no website window)
- **Open page** - manual fallback

## SS IPTV quick start

1. TV -> SS IPTV -> Settings -> General -> **Get code**
2. Type the code in QuickUp
3. Click **Upload now**
   - Live file -> **My playlist**
   - VOD file -> **My Videos**

Optional: click **Pick favorites...**, choose a category, tick channels/movies, save,
then **Upload now** to push only those picks.

No website opens during upload. If it is blocked, use **Open page** and upload
manually: ADD DEVICE -> Choose file -> Save.

## Security

The released binary is strong-name signed and obfuscated. The source code is
proprietary and is not published in this repository.

## License

Proprietary. See [LICENSE](LICENSE). No copying, redistribution, resale or
removal of credits without prior written permission.

*SS IPTV and Xtream Codes are trademarks of their respective owners. This
project is not affiliated with or endorsed by them.*
