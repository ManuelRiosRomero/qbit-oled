# qbit-oled: a burn-in-friendly qBittorrent monitor for OLED screens

Leave your qBittorrent downloads on an OLED monitor without a static picture sitting in one spot. qbit-oled is an
alternative WebUI for qBittorrent: a pure black page with dim text that slowly moves around the screen.

![qbit-oled showing qBittorrent download speed, progress bars and time left in dim text on a black OLED screen](docs/screenshot.png)

It is a display, not a remote control: it shows your torrents, but you can't add, pause or delete them from it.

## What it does

- **Reduces burn-in risk:** black background, dim text, and a block that moves one pixel at a time. Nothing can rule
  out burn-in completely.
- **Shows downloads:** total speed, a 10-minute speed graph, progress, time left, size and peers.
- **Shows something useful when idle:** seeding stats, a big clock, or a fully black screen.
- **Keeps the screen awake** in full screen, so Windows doesn't dim or sleep it.
- **Avoids coloured text edges** that ClearType (Windows text smoothing made for LCDs) causes on OLED panels.

It is one HTML file: nothing to build, no dependencies, and it only talks to your own qBittorrent.

## Install

1. Download this repository (green **Code** button > **Download ZIP**) and unzip it somewhere permanent.
2. In qBittorrent, open **Tools > Options > Web UI** and turn on the Web UI. Set its IP address to `127.0.0.1`, so only
   your own PC can reach it.
3. Tick **Bypass authentication for clients on localhost**. qbit-oled has no login page, so it needs this.
4. Tick **Use alternative Web UI** and choose the unzipped folder: the one that contains `public`, not `public` itself.
5. Open `http://127.0.0.1:8080` (use your own port if you changed it) and press **F11** for full screen.

**Before you install:**

- This replaces qBittorrent's normal web page. Untick **Use alternative Web UI** to get it back.
- With the bypass on, any program on your PC can control qBittorrent without a password.

Used with qBittorrent 5.3 and Microsoft Edge on Windows 11. Other setups are untested.

## Settings

Press **S** or move the mouse to open the settings, and **Esc** to close them. You can change the movement, brightness,
text size, clock format, what is listed, and what shows when idle. Each option has an ⓘ that explains it.

## Try it without qBittorrent

Open `public/index.html` in a browser and add `?demo` to the end of the address. It shows made-up downloads.

## License

[MIT](LICENSE). Unofficial project, not connected to qBittorrent.
