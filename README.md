<p align="center"><img src="images/logo.svg" width="96" alt="FrameRush logo"></p>
<h1 align="center">FrameRush</h1>
<p align="center">Draws the missing frames in between, live, while you play. No root.</p>

![Genshin Impact at 24 FPS on the left and 60 FPS with FrameRush on the right](images/genshin-24-60.jpg)

*Genshin Impact recording. The added frames were drawn afterwards by FrameRush on a phone.*

Your phone can show 60 or 90 FPS, but many games draw far fewer. FrameRush looks at the game's frames, works out how everything moved, and draws new frames in between on the phone's graphics chip.

## Download

**[Download FrameRush 0.4 beta](https://github.com/Bhupender-kumar455/FrameRush/raw/main/FrameRush-0.4-beta.apk)** (5.4 MB)

- Android 12 or newer, 64-bit phone
- This is a beta. So far it has mostly been tested on one vivo phone, so expect rough edges on others.

<details><summary>Check the file (SHA-256)</summary>

`dfa00ae9b03c4c1f6652f44df9d7379e1e4717c6be3f025846edd8e9039491f9`
</details>

### Newer: 0.5 beta, not yet tried on a phone

**[Download FrameRush 0.5 beta](https://github.com/Bhupender-kumar455/FrameRush/raw/main/FrameRush-0.5-beta.apk)** (5.5 MB)

Adds screenshots, colour looks, ping in the stats, a device report for bug reports and a notice when there is a new version. If something doesn't work, please report it. To go back to 0.4 you have to uninstall first.

<details><summary>Check the file (SHA-256)</summary>

`d595dc69e433f55b80416a9bba3a4bf9bca84a70e6cdb06b18d21ef7659c1c67`
</details>

## Set up once

1. Install the APK. Android asks you to allow installs from your browser or file manager.
2. In Android's Settings, open **About phone** and tap **Build number** seven times. This turns on Developer options.
3. Connect to Wi-Fi, open FrameRush and tap **Connect**.
4. Tap **Pair this phone**. In Developer options, turn on **Wireless debugging** and tap **Pair device with pairing code**.
5. Enter the six digits in FrameRush or in its notification.
6. Choose your game, allow FrameRush to display over other apps, and tap **Play**.

After a restart of the phone, open FrameRush on Wi-Fi with Wireless debugging on, so that it can connect again. You can turn Wireless debugging and Developer options off when you no longer use FrameRush.

<p><img src="images/home.png" width="270" alt="First page: choose a game and how smooth it should be"> <img src="images/stats.png" width="270" alt="Stats that can be shown over the game"></p>

## Good to know

- **It adds delay.** In a Genshin test it was about 50 to 60 ms. For close fights, Off is the most direct.
- **It costs heat and battery.** Use a phone cooler for long games.
- **Small flaws can show** around fast movement, because the added frames are worked out and not drawn by the game.
- **Big games can fill the memory.** Android may then close FrameRush. Close other apps before you play.
- **What 0.5 sends over the internet.** When it starts, it reads a version file from this page on GitHub. If you add Ping to the stats, it opens a connection to 1.1.1.1 (Cloudflare) to time it. It sends nothing about you or your phone.
- **Check your game's rules.** FrameRush doesn't change the game or its files, but online games can ban accounts for apps they haven't allowed.

## Tell me what happens

[Report a problem or a result](https://github.com/Bhupender-kumar455/FrameRush/issues/new/choose) with your phone, Android version and game. Results from phones that work well help too.

## License

© 2026 Bhupender Kumar. All rights reserved. You may download and use the app for free. Please don't modify it, sell it or upload it elsewhere: share the link to this page instead. The source code is not public.
