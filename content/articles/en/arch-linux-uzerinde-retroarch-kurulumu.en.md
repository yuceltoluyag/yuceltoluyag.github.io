Title: RetroArch Installation and Configuration on Arch Linux
Date: 2025-03-01 10:00
Modified: 2026-12-18
Category: Oyun
Tags: archlinux, retroarch, emulator, oyun, yazılım, libretro, ppsspp, psp
Slug: arch-linux-uzerinde-retroarch-kurulumu
Authors: yuceltoluyag
Lang: en
Status: published
Template: article
Image: images/retroarch-xl.webp
Summary: A step-by-step guide to installing RetroArch on Arch Linux, managing Libretro cores with Online Updater, configuring controllers, setting up BIOS files, and running PSP games with PPSSPP.
toot: https://mastodon.social/@yuceltoluyag/114985335068268101
bluesky: https://bsky.app/profile/yuceltoluyag.github.io/post/3lvrrvi56r22d

If you want to revisit retro games or run games from different consoles through one interface, RetroArch is a useful option. RetroArch uses the Libretro framework to bring different emulators together under a single interface through cores.

In this guide, we'll install RetroArch on Arch Linux, perform its initial configuration, and manage the emulator cores we need through RetroArch's own **Online Updater**. We'll also configure controller profiles, visual enhancements, and game playlists through the interface.

In the final section, we'll run a PSP game with the PPSSPP core and show how to install a high-resolution texture pack.

## What is RetroArch?

RetroArch is not an emulator by itself. It is a frontend that lets us run different emulators and game engines based on the Libretro API through a common interface.

In RetroArch, each emulator is presented as a core. For example, we can use PPSSPP for PlayStation Portable games and mGBA for Game Boy Advance games.

With this structure, we can manage our games from one place instead of dealing with a separate emulator interface for every console.

## Installing RetroArch on Arch Linux

First, update the system:

```bash
sudo pacman -Syu
```

Then install RetroArch and the asset packages required for the interface:

```bash
sudo pacman -S retroarch retroarch-assets-ozone retroarch-assets-xmb libretro-core-info
```

The packages we install have the following roles:

- `retroarch`: The RetroArch application itself.
- `retroarch-assets-ozone`: Visual files required by the Ozone interface.
- `retroarch-assets-xmb`: Visual files required by the XMB interface.
- `libretro-core-info`: Information files that let RetroArch recognize cores.

After installation, you can open RetroArch from the application menu or run it from the terminal:

```bash
retroarch
```

## First Launch and Menu Selection

When RetroArch opens for the first time, you may see the Ozone menu, which is the default interface. Ozone provides a simple interface suitable for gamepad and keyboard use.

RetroArch also offers different menu versions. One of them is the XMB menu, which resembles the PlayStation 3 interface.

To change the interface:

1. Open the `Settings` menu.
2. Open `User Interface`.
3. Find the `Menu` option.
4. Select the interface you want to use.
5. Restart RetroArch to apply the change.

In this guide, we'll use the Ozone interface to make the menu names easier to follow.

## Configure RetroArch Directories

RetroArch uses different directories for cores, BIOS files, saves, screenshots, and other content.

To review these directories:

`Settings → Directory`

The following locations are especially useful:

- **System/BIOS:** The directory containing BIOS and system files.
- **Cores:** The directory containing downloaded emulator cores.
- **Core Info:** The directory containing core information files.
- **Save Files:** The directory containing in-game save files.
- **Save States:** The directory containing save states.
- **Downloads:** The directory containing files downloaded through RetroArch.

Default directories can differ depending on the package versions and RetroArch configuration used on Arch Linux. Instead of using a directory you found online directly, check the `Settings → Directory` section in your own RetroArch installation.

## Download and Manage Emulator Cores

RetroArch needs a core for the relevant system to run games. We'll use RetroArch's own **Online Updater** to manage cores.

In the main menu, follow:

`Main Menu → Online Updater → Core Downloader`

You can see cores listed by supported system. When you select the system you need, the relevant core will be downloaded and made available to RetroArch.

For PSP games, for example, you can use:

`Sony - PlayStation Portable (PPSSPP)`

**If you cannot see Core Downloader**, check the menu visibility settings:

1. Go to `Settings → User Interface`.
2. Open `Menu Item Visibility`.
3. Enable `Show Core Downloader`.

Then check the Online Updater menu again.

Managing cores this way lets us use RetroArch's own update and file management structure. Instead of looking for a separate package for every game system, we download only the core we need.

## Update Other Components with Online Updater

Online Updater is not only for downloading cores. You can update other RetroArch components from there as well.

Important options include:

- **Update Installed Cores:** Updates installed cores.
- **Update Core Info Files:** Updates core information files.
- **Update Assets:** Updates the visual assets required by the RetroArch interface.
- **Update Controller Profiles:** Updates controller profiles.
- **Update GLSL Shaders:** Updates GLSL shader packages.
- **Update Slang Shaders:** Updates Slang shader packages.
- **Update Cheats:** Updates the cheat database.
- **Playlist Thumbnails Updater:** Downloads cover art and images for game playlists.

You can use this menu regularly to keep your RetroArch installation current and manage components for different systems.

## Add Games to RetroArch

After downloading a core, we can run our games. There are two main methods.

### Run a Game with Load Content

In the main menu, open:

`Load Content`

Navigate to the directory containing the game file and select the file you want to run.

RetroArch may suggest a suitable core based on the file extension. If more than one compatible core exists, you will be asked to choose one.

### Create a Game Playlist

You can use RetroArch's scanning feature to organize your games more clearly.

Follow:

`Import Content → Scan Directory`

Select the folder containing your games.

RetroArch can match recognized games with the database and create the relevant game playlists. You can reach games more quickly through these playlists.

To download cover art for game playlists, use `Playlist Thumbnails Updater` inside Online Updater.

## BIOS Files and System Requirements

Some emulator cores require the BIOS files of the relevant console. A BIOS is a copy of the system software for the emulated hardware. Not every core requires a BIOS; some may not work correctly without specific BIOS files.

It is important to evaluate the requirements of each core separately.

For BIOS files:

1. Review the official Libretro documentation for the core or the relevant project's wiki.
2. Find the required BIOS filenames, locations, and any checksums (hashes).
3. If the official documentation specifies a legally obtainable source, use that source.
4. If no such source exists, use BIOS files that you legally backed up from your own hardware.

RetroArch and Libretro do not distribute copyrighted BIOS files or game content. Pay attention to the legal regulations in your location when obtaining these files.

To check where BIOS files should be placed:

`Settings → Directory → System/BIOS`

RetroArch generally searches for BIOS files in the `system` directory. However, the exact location and filenames can differ by core. Therefore, placing the file in the correct folder may not be enough; the filename and hash values specified in the documentation must also match.

**Important:** Do not download BIOS files from random packages or sources whose reliability is uncertain. You do not need to install BIOS files through AUR or Pacman. Obtain the required files according to the core documentation and place them in the System/BIOS directory you configured in RetroArch.

## Controller Configuration

RetroArch supports keyboards and game controllers. When a supported controller is connected, it is usually detected automatically. However, the button mappings may be incorrect.

To reach controller settings:

`Settings → Input → RetroPad Binds → Port 1 Controls`

From here, you can map buttons manually.

To update controller profiles:

`Main Menu → Online Updater → Update Controller Profiles`

This updates RetroArch's controller database. If your controller is detected but its buttons do not work correctly, downloading the current profiles may help.

## Shaders and Visual Enhancements

One of RetroArch's most useful features is shader support. Shaders let us apply CRT screen effects, scanlines, or different visual filters to old games.

To download shader packages:

`Main Menu → Online Updater → Update Slang Shaders`

After the shader download is complete, open a game. Then, through the Quick Menu:

`Shaders → Load`

Select the shader you want.

Shader options may differ depending on your video driver and hardware. If you experience performance problems, choose a lighter shader.

## Run PSP Games with PPSSPP

We've now configured RetroArch's general settings. Let's run PSP games using an example.

First, download this core through Online Updater:

`Sony - PlayStation Portable (PPSSPP)`

The PPSSPP core lets us run PSP games inside RetroArch. It supports common PSP game files such as ISO and CSO.

PPSSPP also needs some helper asset files. These are not BIOS files; they are files used by the core for certain interface and system functions.

If the `Core System Files Downloader` option appears in Online Updater, open it and download `PPSSPP.zip`.

Then select your PSP game file from:

`Load Content`

and run it with the PPSSPP core.

You may want to check the display and performance settings on the first run.

## PPSSPP Display and Performance Settings

When a game is running, open `Core Options` from the Quick Menu.

The PPSSPP core offers different display processing options. One of them is the internal resolution setting.

Increasing the internal resolution renders the game at a higher resolution. This can make the image look cleaner on high-resolution displays, but it also increases the load on the hardware.

The PPSSPP core supports video drivers such as OpenGL and Vulkan. Choose the driver that works better for your system and game.

If you have problems with Vulkan, try OpenGL. The same video driver will not necessarily provide the best result in every game.

## Install an HD Texture Pack for PPSSPP

One of PPSSPP's useful features is replacing a game's textures with high-resolution files. This lets us improve the visuals of old PSP games.

As an example, I used the HD Lite Texture Pack for *God of War: Ghost of Sparta*.

Extract the texture pack you downloaded. The package contains a folder corresponding to the game's ID. In this example, the game ID is `UCUS98737`.

The PPSSPP core looks for texture packs in the `PSP/TEXTURES` folder under RetroArch's **Save Files** directory.

The full path used in this example is:

```text
~/.config/retroarch/saves/PPSSPP/PSP/TEXTURES/UCUS98737/
```

The folder structure should look like this:

```text
UCUS98737/
├── textures.ini
└── textures/
```

The important point is not to place the extracted archive directly inside the `UCUS98737` folder. After extracting it, `textures.ini` and the `textures` folder should be directly under the game ID folder.

After placing the texture pack, open the game. In the Quick Menu:

`Core Options → Replace Textures`

Enable this option.

If recommended by the texture pack instructions, you can also increase the internal resolution. The recommended settings can differ depending on the pack you use.

Some texture packs may cause visual glitches or stuttering with Vulkan. If you encounter such a problem, change the PPSSPP video driver to OpenGL.

## Using RetroAchievements

RetroArch can use the RetroAchievements system for supported games. This system adds achievements to classic games and gives gameplay a different kind of motivation.

To use it, first create an account at [RetroAchievements](https://retroachievements.org/user/babaisme).

Then, in RetroArch:

`Settings → Achievements`

Configure your username and password.

For achievements to work, the core and game you use must be supported by RetroAchievements. In addition, features such as hardware memory monitoring may need to be enabled in some cores.

## Save States and Game Saves

RetroArch supports two different save methods:

- **Save Files:** Save files created by the game's own save system.
- **Save States:** Instant saves that record the current state of the game.

With save states, you can save at any point in the game and continue from the same position later.

You can use the `Save State` and `Load State` options from the Quick Menu.

Although save states are very useful, they should not replace the game's own save system. Save compatibility can also differ between core versions.

## Common Shortcuts

RetroArch keyboard shortcuts and in-game quick-access keys can be configured. Because default shortcuts may differ by configuration, the safest approach is to check `Settings → Input → Hotkeys` in your own installation.

From here, you can assign keys for opening the menu, fast-forwarding, saving, and similar actions.

## Test Environment

I applied the installation and configuration steps in this guide on the following system:

- **Operating system:** Arch Linux
- **Desktop environment:** KDE Plasma (Wayland)
- **Processor:** Intel Core i5-13400F
- **Graphics card:** NVIDIA GeForce RTX 4060 Ti 16 GB
- **RetroArch:** 1.22.2
- **PPSSPP:** Libretro core
- **Game test:** God of War: Ghost of Sparta

I ran the PSP game with the Vulkan video driver at a 1920×1080 resolution. I also configured my DragonRise controller by updating RetroArch's controller profiles.

## Video Guide

If you want to see the RetroArch installation and configuration steps in action, take a look at my video guide.

<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>

<lite-youtube
    videoid="lljU6XsHgK0"
    title="RetroArch Installation and Configuration on Arch Linux">
</lite-youtube>

*The video is planned to be published on December 19, 2026 at 20:00 Turkey time.*

## Conclusion

RetroArch offers a flexible solution for Linux users who want to manage different game systems through one interface.

After installing the application with Pacman on Arch Linux, we can manage cores, controller profiles, shaders, and other components through RetroArch's Online Updater. This lets us create a simpler setup by adding only the systems we need.

For systems that require BIOS files, it is important to review each core's documentation, obtain the correct files through legal channels, and place them in the BIOS directory configured in RetroArch.

As shown in the PPSSPP example, RetroArch does not only run old games. It also helps us play them on modern systems with a better experience through high-resolution textures and different display options.

If you are interested in retro games, I recommend giving RetroArch a try. Happy gaming!
