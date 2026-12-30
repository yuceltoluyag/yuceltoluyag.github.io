Title: Installing Turkish Patches for Red Dead Redemption 1 and 2 on Linux
Date: 2027-01-02 00:00
Modified: 2027-01-02 00:01
Category: Oyun
Tags: Red Dead Redemption, RDR1, RDR2, Arch Linux, Linux, Steam, Lutris, Proton, Wine, Türkçe Yama
Slug: linux-red-dead-redemption-1-2-turkce-yama
Authors: yuceltoluyag
Summary: Installing Turkish patches for Red Dead Redemption 1 and 2 on Arch Linux. Learn the Steam, Proton, Lutris, and Wine settings, DLL Overrides configuration, and the steps required to run the games in Turkish.
Lang: en
Status: published
Template: article


It is possible to play the Red Dead Redemption series in Turkish on Linux. However, when using Turkish patches prepared for Windows on Linux, merely copying the files into the game folder is not always enough. In particular, when Proton, Wine, and DLL-based mod components come into play, several additional configurations are necessary.

In this guide, I explain the launch and compatibility settings I use on Arch Linux for Red Dead Redemption 1 and Red Dead Redemption 2. I use Steam and Proton for the first game, and Lutris and Wine for the second.

The configurations for the two games are different. For this reason, do not try to apply RDR1's Steam command to RDR2 or RDR2's Lutris settings to RDR1.

## Requirements and preparation

Before starting, the games need to be working on Linux.

Configurations used:

| Game | Launcher | Compatibility tool |
|---|---|---|
| Red Dead Redemption 1 | Steam | Proton 9.04 |
| Red Dead Redemption 2 | Lutris | wine-10.8-staging-tkg-ntsync |

You also need Turkish patch files that are compatible with the games. When downloading the patch, check which game version it supports and which folder the installation files need to be copied into.

!!! warning "Attention! Back up before installing the patch."
    Turkish patches may modify game files or add new DLL and ASI files. Back up your original files before installation. If you previously installed another patch, do not install the new patch over it without cleaning up files left behind by the old patch.

For general Turkish patch installation methods on Linux, you can also take a look at my [How to Install Turkish Patches for Games on Linux? guide](/en/linux-oyunlara-turkce-yama-kurulumu/){: target="_blank" rel="noopener noreferrer"}.

## 1. Red Dead Redemption 1 – Steam and Proton configuration

I run the first game through Steam. The compatibility tool I use is Proton 9.04.

To ensure that Proton handles the Turkish patch and related DLL files correctly, I add a custom command to Steam's launch options.

### Where are Steam launch options?

1. Open the Steam library.
2. Right-click the Red Dead Redemption game.
3. Enter the **Properties** option.
4. Open the **General** tab.
5. Paste the following command into the **Launch Options** field.

### Command to use

```bash
WINEDLLOVERRIDES="dxgi=n,b;dinput8=n,b" taskset -c 0-7 %command%
```

Use the command on a single line. After pasting it into the Steam launch options field, you can close the properties window.

### Explanation of the command

**WINEDLLOVERRIDES**

Wine and Proton can fulfill DLL files required by Windows applications with their own built-in components. However, some game patches and mods require DLL files prepared for Windows to be used.

The `WINEDLLOVERRIDES` variable determines the order in which these DLL files will be used.

Our command defines a rule for two DLLs:

```text
dxgi=n,b
dinput8=n,b
```

The meanings of the values here are:

- `n`: Native, meaning the DLL that comes with the Windows application.
- `b`: Builtin, meaning Wine's own built-in DLL counterpart.
- `n,b`: Try the native DLL first, and if necessary try the builtin DLL.

A semicolon is placed between the rules for the two DLLs. This way, multiple DLL preferences can be defined within the same environment variable.

**taskset -c 0-7**

This section limits the game's working area across processor cores.

The `taskset -c 0-7` expression allows the game to run on logical processors from 0 through 7. The important point here is that this option is not directly a command that increases FPS. It limits the working area across processor cores; its effect on performance can vary by system.

**%command%**

This is the placeholder for the actual command Steam uses to launch the game. It ensures that the game's normal launch process continues after custom commands in the launch options.

!!! note "Note: Use the command without changing it."
    The semicolon, comma, and quotation marks inside `WINEDLLOVERRIDES` are important. Do not delete or interchange these characters when copying the command.

## 2. Red Dead Redemption 2 – Lutris and Wine configuration

On the Red Dead Redemption 2 side, I use Lutris. In this game, because of the Turkish patch and mod components, three different Lutris configuration sections become important:

1. Game Options
2. System Options
3. Runner Options

The Wine version I use:

```text
wine-10.8-staging-tkg-ntsync
```

In Lutris, you can right-click Red Dead Redemption 2 and open the **Configure** option to access the settings.

### 2.1. Game Options – Arguments

First, go to the **Game Options** tab. Enter the following parameters in the **Arguments** field there:

```bash
-fullscreen -cpuLoadRebalancing -ignorepipelinecache
```

The functions of the parameters need to be separated from one another. Because they are not all options used for the same purpose.

**`-fullscreen`**

It makes the game launch in fullscreen mode. It is a documented launch parameter for Red Dead Redemption 2.

**`-cpuLoadRebalancing`**

It is a documented launch parameter for RDR2. It helps rebalance the workload across cores. It is used on some systems to reduce stuttering experienced during the game.

Do not think that this will provide an FPS increase on every processor. Its effect can vary according to hardware and driver configuration.

**`-ignorepipelinecache`**

It prevents the game from using its existing `sga_` and `pipelineCache` files. It is a parameter that may help resolve the `ERR_GFX_STATE` error seen on some systems.

This option is not a general performance-increasing command. Using it unnecessarily on systems without problems can cause the advantages provided by the cache to be lost.

!!! tip "Tip: Not every parameter increases performance."
    `-cpuLoadRebalancing` and `-ignorepipelinecache` are options aimed at different problems. Do not regard them as universal FPS-increasing commands.

For more information about RDR2 command-line options, you can examine the [PCGamingWiki Red Dead Redemption 2 technical guide](https://www.pcgamingwiki.com/wiki/Red_Dead_Redemption_2){: target="_blank" rel="noopener noreferrer"}.

### 2.2. System Options – Environment Variables

The **Environment Variables** field in Lutris's **System Options** tab is used to define environment variables that will be used when the game launches.

This field should not be confused with DLL Overrides. Environment variables affect the running environment of the game process, while DLL Overrides determines how Wine loads certain DLL files.

Variables such as `PROTON_ENABLE_NVAPI` and `PROTON_HIDE_NVIDIA_GPU` are Proton-specific configurations. When running RDR2 directly with Wine through Lutris, adding these as general Wine settings is not correct. Therefore, do not transfer Proton-specific variables to Lutris's Wine configuration.

!!! warning "Attention! Use settings appropriate for your hardware and compatibility tool."
    Do not add environment variables you see on the internet merely because they were used on another system. Instead of unnecessary variables, use this field only for options that are truly necessary.

### 2.3. Runner Options – DLL Overrides

One of the important sections of the RDR2 configuration is the **Runner Options → DLL Overrides** field.

The DLL list I use:

```text
EasyHook,EasyHook64,EasyLoad64,NativeInterop,version,dinput8,ScriptHookRDR2,ModManager.Core,ModManager.NativeInterop,NLog,vulkan-1=n,b
```

This list contains override rules that determine the priority with which Wine uses the relevant DLL files.

In particular, the following component names stand out:

- `EasyHook` and `EasyHook64`: Components associated with hook operations.
- `dinput8`: DLL associated with DirectInput.
- `ScriptHookRDR2`: Component used for RDR2 mods to work.
- `ModManager.Core` and `ModManager.NativeInterop`: Components associated with the mod manager.
- `vulkan-1`: DLL associated with the Vulkan graphics API.

The `=n,b` expression at the end of the list specifies that the native version of this DLL group should be tried first, followed by the builtin version.

**An important detail in the Lutris interface:** Depending on the Lutris version, the DLL Overrides section inside Runner Options may appear as a mapping field where the DLL name and override value are entered on separate lines. If you are using such an interface, add the DLL names from the list as separate entries and give each one the `n,b` value. The single line above is the equivalent in Wine's `WINEDLLOVERRIDES` syntax; do not confuse it with the format expected by the interface.

For Lutris's DLL override rules, you can examine the [official Lutris installation document](https://github.com/lutris/lutris/blob/master/docs/installers.rst){: target="_blank" rel="noopener noreferrer"}.

## 3. Installing Turkish patch files

Launch options and Wine configuration do not replace the patch files themselves. You also need to apply the Turkish patch to the game files.

### Red Dead Redemption 1

1. Open the game's properties from the Steam library.
2. Use the browse local files option to reach the folder containing the installed files.
3. Extract the Turkish patch archive into a temporary folder.
4. Read the installation instructions inside the patch.
5. Copy the patch files into the game directory specified in the instructions.
6. If a warning appears about overwriting required files, check whether this is specified in the patch instructions.
7. Launch the game through Steam with Proton 9.04.

The shared Turkish translation for Red Dead Redemption 1 is not an official Rockstar localization; it is a community-prepared translation. For translation and patch information, you can look at the [PCGamingWiki Red Dead Redemption page](https://www.pcgamingwiki.com/wiki/Red_Dead_Redemption){: target="_blank" rel="noopener noreferrer"}.

### Red Dead Redemption 2

The basic approach for RDR2 Turkish patch installation is also to place the files from the patch archive into the correct game folder.

1. Open the game's configuration through Lutris.
2. Check the game executable path in the Game Options section.
3. Find the main folder where the game is installed.
4. Extract the Turkish patch archive into a temporary folder.
5. Check the README or installation instructions inside the patch.
6. Copy the files into the game directory specified in the instructions.
7. Launch the game through Lutris and check the Turkish characters and menus.

An example community-prepared patch repository for RDR2: [RDR2_TR_Yama – GitHub](https://github.com/ru1ns/RDR2_TR_Yama){: target="_blank" rel="noopener noreferrer"}. The files in this repository include `ScriptHookRDR2.dll`, `dinput8.dll`, and translation components. The installation instructions in the repository specifically recommend cleaning up files left behind by another patch previously installed and verifying the game files.

This example does not have to be the same as the patch package you use. Different patches can have different file structures and installation methods; follow the installation instructions in your own archive.

## 4. Possible problems

If the game does not open after patch installation or Turkish characters do not appear correctly, do not change all settings at once. First check the most recent change you made.

| Problem | Things to check |
|---|---|
| The game does not open at all | Check the Proton/Wine version, game files, and DLL override entries. |
| Turkish characters appear corrupted | Check that the patch files were copied correctly and whether there is a known issue related to the graphics API being used. |
| Mod components do not load | Check that the required DLL files are in the game folder and check the Wine override settings. |
| The game errors after the patch | Clean up files left behind by the old patch and verify the original game files. |
| Performance or stuttering problem occurs | Disable `taskset` and the RDR2 launch parameters one by one and compare. |

!!! note "Note: Vulkan and DirectX 12"
    In RDR2 Turkish patch community posts, trying DirectX 12 instead of Vulkan is recommended for some character issues. This is not a valid solution on every system. Before changing the graphics API, note your current settings; proceed through one variable at a time to understand the source of the problem.

When troubleshooting, do not randomly delete game files. In particular, remember that DLL and ASI files may also be used by other mods.

## Conclusion

On Arch Linux, to play Red Dead Redemption 1 and Red Dead Redemption 2 in Turkish, it is not enough to merely copy the patch files. The configurations on the Steam, Proton, Lutris, and Wine sides can also play an important role in the operation of patches and mod components.

On the RDR1 side, I add a command containing `WINEDLLOVERRIDES` and `taskset` to the Steam launch options. On the RDR2 side, I use the `wine-10.8-staging-tkg-ntsync` version, game arguments, and DLL Overrides settings through Lutris.

The commands shared here are not all the same type of performance setting. Some affect DLL-loading behavior, some affect processor-core usage, and some affect the game's graphics-cache behavior. Therefore, it is important to use every parameter knowing what it does.

One of the nice things about playing games on Linux is this: With a little configuration and the right compatibility tools, we can play Windows games in the language we want on our own Linux system.

<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>

## Video Guide

<lite-youtube
    videoid="VxVos-n6Iao"
    title="Guide to Playing Red Dead Redemption 1 and 2 in Turkish">
</lite-youtube>

!!! note "If the Guide Video Does Not Appear"
    It will be broadcast at 20:00 on January 2, 2027, Turkey Time. If you follow my channel and turn on notifications, you can be notified when it is released. [YouTube Channel](https://www.youtube.com/dolorisback?sub_confirmation=1){: target="_blank" rel="noopener noreferrer"}

## Sources

- [PCGamingWiki – Red Dead Redemption](https://www.pcgamingwiki.com/wiki/Red_Dead_Redemption){: target="_blank" rel="noopener noreferrer"}
- [PCGamingWiki – Red Dead Redemption 2](https://www.pcgamingwiki.com/wiki/Red_Dead_Redemption_2){: target="_blank" rel="noopener noreferrer"}
- [Lutris – Installer and DLL Overrides documentation](https://github.com/lutris/lutris/blob/master/docs/installers.rst){: target="_blank" rel="noopener noreferrer"}
- [Lutris – Wine Runner source code](https://github.com/lutris/lutris/blob/master/lutris/runners/wine.py){: target="_blank" rel="noopener noreferrer"}
- [RDR2_TR_Yama – GitHub](https://github.com/ru1ns/RDR2_TR_Yama){: target="_blank" rel="noopener noreferrer"}
