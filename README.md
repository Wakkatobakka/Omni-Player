<h1 align="center"><img src="./assets/omni/hero.png" width="560" alt="Omni Player — Your games, together."></h1>

Play original flip-phone, early iPhone, N-Gage, Zeebo, and Zune HD games on Android. Bring the matching game files, tap **Load Game**, and launch them from one library. Omni includes the compatibility bridges.

[![Omni Player public releases](https://img.shields.io/github/v/release/Wakkatobakka/Omni-Player?include_prereleases&sort=date&label=Public%20beta&color=1e6d85)](https://github.com/Wakkatobakka/Omni-Player/releases) [![Omni title count](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fwakkatobakka.github.io%2Fassets%2Fomni-catalog.json&query=%24.games.length&label=Titles&color=1e6d85)](https://wakkatobakka.github.io/#games)

**Android 11+ · ARM64** · [All supported editions](./SUPPORTED_GAMES.txt)

**[Download the Android APK](https://github.com/Wakkatobakka/Omni-Player/releases)** · **[Find a game](https://wakkatobakka.github.io/#games)**

## One game, two phones

![Two DOOM II RPG bridge-test captures. The BREW edition has a tall viewport with status icons along the bottom. The wider iPhone edition shows an assault rifle tutorial.](./assets/omni/showcase/doom-editions.webp)

These are both *DOOM II RPG*. On the left is the BREW edition for the LG AX830. On the right is the iPhone edition. You can keep both in Omni. Each loads from its own original file and keeps its own saves.

[BREW edition and files](./GAME_GUIDE.md#game-doom-ii-rpg) · [iPhone edition and files](https://github.com/Wakkatobakka/Apple-Bridge/blob/main/GAME_GUIDE.md#doom-ii-rpg)

<a name="download-and-play"></a>

## Get playing

1. **Install Omni.** Open **Assets** on the newest public beta and download the APK. If you already have Omni, install over your existing public build to keep your library and saves.
2. **Find your edition.** The [game finder](https://wakkatobakka.github.io/#games) and the guides below identify the original files you need. Some games came out on several phones under the same name.
3. <a name="game-library"></a>**Tap Load Game.** Select the matching files, let the import finish, then tap the game in your library. Omni prepares its bridge on demand and reuses it next time.

[See an example library](./assets/omni/library-screenshot.jpg) · The counter shows the games imported on that phone.


## Find a game

- **Flip phones, N-Gage, Zeebo, and Zune HD.** The [Omni Game Guide](./GAME_GUIDE.md#choose-a-game) covers BREW, DoJa, DoCoMo STAR, J2ME, ExEn, plus classic N-Gage, N-Gage 2.0, Zeebo, and Zune HD releases.
- **Early iPhone.** The [Apple Bridge Game Guide](https://github.com/Wakkatobakka/Apple-Bridge/blob/main/GAME_GUIDE.md#choose-a-game) identifies the original `.ipa` to import directly into Omni. [Apple Bridge](https://github.com/Wakkatobakka/Apple-Bridge) is also available on its own.
- **Looking for a specific build?** Search **⋮ → Supported editions** by game, platform or edition. The [full list](./SUPPORTED_GAMES.txt) also gives each bridge version.

## See it running

### Kingdom Hearts coded · DoCoMo STAR

![Sora and the Cheshire Cat in Wonderland. The English dialogue reads “When you’re small, everything else is big.”](./assets/omni/showcase/coded-wonderland.webp)

[Yuvi and the Keitai recovery team](https://medium.com/@yuviapp/the-big-one-saving-kingdom-hearts-coded-from-keitai-jail-2ff715e4ea18) recovered the original phone game. The [openDoJa contributors](https://github.com/GrenderG/openDoJa) built the desktop STAR support.

In Omni you can play with local saves and editable touch controls. Omni’s own English patch is a separate, heavily AI-assisted effort. It covers menus, much of the early story, and subtitles for four movies. You can import translation updates from the game menu.

[Watch the trailer](https://www.youtube.com/watch?v=YdY3tUiSXZU) · [Get the game and SD data ready](./GAME_GUIDE.md#game-kingdom-hearts-coded)

### Devil May Cry: Dante × Vergil · BREW

On the original keypad, **8** swings Dante’s sword, **9** fires his gun, **#** jumps, and **0** changes style. Omni lets you use that keypad or switch to labeled action buttons. Here’s the default key map next to the action controls from a gameplay recording.

![Original keypad diagram with the four default attack and movement bindings, alongside cropped gameplay and the recorded touchscreen action layout.](./assets/omni/showcase/dante-controls.webp)

[Find the matching BREW edition](./GAME_GUIDE.md#game-devil-may-cry-dante-x-vergil)

### Play your way

- **Touch and haptics.** In games with Omni-drawn controls, open **Edit layout** to move buttons or resize the D-pad and number pad. Omni remembers your layout for that game, orientation, and control mode.
- **Bluetooth controllers.** Map the buttons and hide the touch overlay for controller-only play. Some iPhone actions still use the touchscreen or the phone’s tilt sensors.
- **Portrait and landscape.** Set an orientation preference per game. Hiding the controls gives the picture more room while keeping its proportions.

### A little thing about Oblivion

Load the supported English J2ME edition of *The Elder Scrolls IV: Oblivion* and listen when the menu opens. The music is there. So are the combat sounds. The audio came from the Chinese Nokia N73 edition, and Omni applies the restoration when you import your English JAR. All you have to bring is that one file. [Oblivion game guide](./GAME_GUIDE.md#game-the-elder-scrolls-iv-oblivion)

<details>
<summary>More gameplay recordings</summary>

- [Final Fantasy VII: Snowboarding](https://wakkatobakka.github.io/videos/omni/ffvii-snowboarding.mp4) · DoJa · [Game files](./GAME_GUIDE.md#game-final-fantasy-vii-snowboarding)
- [Resident Evil: Genesis](https://wakkatobakka.github.io/videos/omni/resident-evil-genesis.mp4) · BREW · [Game files](./GAME_GUIDE.md#game-resident-evil-genesis)
- [Sonic Jump](https://wakkatobakka.github.io/videos/omni/sonic-jump.mp4) · DoJa
- [Mass Effect Infiltrator](https://github.com/user-attachments/assets/933bbbde-c75e-41d9-8a28-947e0a6763aa) and [GTA Vice City](https://github.com/user-attachments/assets/f69c9bd3-9a90-40e7-9d85-1a07151b5a22) · iPhone editions recorded in Apple Bridge

[Browse the video collection](https://wakkatobakka.github.io/#watch)

</details>

## Setup help

<a name="load-a-game"></a>

**Which file do I pick?** Follow your edition’s guide. Keep matching multi-file ZIP, RAR, or 7z archives together. Supported standalone JAR, EXN, `.n-gage`, and Zune HD `.zcp` files can be loaded directly. Use the complete original `.ipa` for iPhone games.

**Partway through a Kingdom Hearts coded import?** In 0.7.3 and later, you can load the two ZIPs in either order. **Finish later** lets you resume for up to 24 hours. [Import steps and missing file help](./GAME_GUIDE.md#game-kingdom-hearts-coded)

**Making room on your phone?** Open **⋮ → Manage storage**. If **Review cleanup** appears, choose a group and tap **Check selection** to see the files and sizes. Scanning leaves everything in place. **Remove selected files** is permanent. Cleanup keeps your original games and saves. Seeing 0 B available to clean up is fine.

I found 491 old bridge folders on my phone. 😅 I wrote up [what I cleaned out and how I cut the APK from 790.22 MB to 314.93 MB](https://github.com/Wakkatobakka/Omni-Player/releases/tag/v0.7.3) when I shipped 0.7.3.

**Installing the APK.** Android may ask you to allow installs from the browser or file manager that opened it.

**First run for ExEn or N-Gage.** Connect once so Omni can prepare the platform support. Omni can reuse it offline afterward. For offline ExEn setup, supply the original EXEN-V2 Emulator ZIP.

<a name="public-betas-and-update-history"></a>

**Updates and testing.** [Releases](https://github.com/Wakkatobakka/Omni-Player/releases) has APKs, changes, and component notices. I personally test each included game through its tutorial and into the first level, often further. My [playthrough log](https://wakkatobakka.github.io/playthroughs/) shows how far I’ve gotten.

**Something broke?** [Open an issue](https://github.com/Wakkatobakka/Omni-Player/issues) with the game and edition, Omni version, Android device, and what happened. A saved report or short recording helps.

<a name="why-im-doing-this"></a>

## Why Omni

This is a one-person hobby, working with AI by directing, testing and iterating around my job and family.

I just think old things are neat. Getting other people playing these games is part of the fun. Thanks for playing, testing and helping me bring them back.

<a name="files-and-notices"></a>

## Credits and notices

The game guides credit the people who recovered, preserved, and translated each edition and document where the original files came from. Games, translations, and runtime components retain their respective ownership and credits.

[Third-party notices](./THIRD_PARTY_NOTICES.txt) · [Artwork, captures, and typography](./assets/omni/ARTWORK_NOTES.txt)
