Title: Changing Steam Game Covers with SteamGridDB: Linux, Heroic, and SGDBoop
Date: 2026-12-30 00:00
Modified: 2026-12-30 00:01
Category: Oyun
Tags: SteamGridDB, SGDBoop, Linux, Arch Linux, Steam, Heroic Games Launcher, Epic Games, Oyun Özelleştirme
Slug: steamgriddb-linux-steam-sgdboop-heroic
Authors: yuceltoluyag
Summary: Customize your game covers in your Steam library with SteamGridDB. Use Heroic Games Launcher integration and install SGDBoop on Arch Linux to add custom Grid, Hero, Logo, and Icon artwork to Steam games.
Lang: en
Status: published
Template: article

If you have dozens of games in your Steam library, the visual layout eventually becomes important. In particular, if you add games from Epic Games, GOG, or other platforms to Steam as shortcuts, missing cover artwork for some games can make the library look a little messy.

One of my followers had asked how SteamGridDB could be used on Linux. While talking about Faugus Launcher, I had mentioned that I would also explain this topic. In this guide, I will cover both Heroic Games Launcher’s built-in SteamGridDB integration and the SGDBoop application that we will use on the Steam side.

My use case is quite simple: I run the games I own on Epic Games through Heroic Games Launcher. Then I add them to Steam as non-Steam games. However, the artwork for these games does not always appear automatically. A few games may not be a problem, but as your library grows, finding what you are looking for becomes harder.

This is exactly where SteamGridDB comes into play.

## What is SteamGridDB?

[SteamGridDB](https://www.steamgriddb.com/){: target="_blank" rel="noopener noreferrer"} is a platform where you can find artwork in different sizes and types to customize game libraries. It is not limited to Steam games; you can also find artwork for titles that you add to Steam as non-Steam games.

The site has four main artwork categories:

- **Grids:** Vertical game covers in the Steam library.
- **Heroes:** Wide background artwork used on the game page.
- **Logos:** Transparent logos that can be used over game artwork.
- **Icons:** The game's icon.

Where these artworks are used varies according to the Steam interface. For example, you may use a vertical cover in the library view, while encountering a wide Hero image on the game page.

!!! tip "Home and Grid are not the same thing"
    The Home link on the SteamGridDB site leads to the homepage. It is not an artwork type. When searching for artwork, we will use the Grids, Heroes, Logos, and Icons categories.

## Getting an API key for Heroic Games Launcher

First, let’s look at the Heroic Games Launcher side.

Heroic uses an API key in its interface to search for game covers through SteamGridDB. This key is not required for installing SGDBoop; let’s not confuse the two methods.

To get an API key, open the [SteamGridDB API settings page](https://www.steamgriddb.com/profile/preferences/api){: target="_blank" rel="noopener noreferrer"}. After signing in with your SteamGridDB account, you can create a new API key.

Then open Heroic Games Launcher:

1. Go to the **Settings** section.
2. Open the **Advanced** tab.
3. Paste the key you created into the SteamGridDB API Key field.
4. Save your setting.

!!! warning "Do not share your API key"
    An API key is access information belonging to your account. Do not show your key in screenshots, video recordings, or public posts. If you accidentally share it, refresh the key from your SteamGridDB account.

## Changing game artwork through Heroic

After adding the API key, return to your Heroic library.

Select the game whose artwork you want to change and open the **Edit Game** section. If the API key has not been entered correctly, Heroic may display a warning here asking you to enter the key.

After selecting the appropriate version for the game, artwork found through SteamGridDB is listed. You can select and use the artwork you like.

In my test, the artwork listed in the Heroic interface did not show all the options I saw on the SteamGridDB website. So if the artwork you are looking for is not in the list, you can also try searching directly on the website.

After selecting the artwork, the change in Heroic appears immediately. You do not need to install an extra application or restart Steam.

!!! tip "Think of Heroic and SGDBoop separately"
    Heroic’s own artwork selector is for editing games in the Heroic library. To manage the artwork of non-Steam games you added to Steam in the Steam interface, we will use the SGDBoop method described below.

## Installing SGDBoop on Arch Linux

Now let’s move to the Steam side.

Steam itself also has options for changing game artwork. If you right-click a game and enter its properties, you can manually edit fields such as artwork and icons. But if you have many games, downloading every artwork individually and placing it in the correct location is not very practical.

One of the tools that makes this easier is **SGDBoop**.

SGDBoop is a small helper application that lets you apply artwork from SteamGridDB directly to your Steam library. It works through the `sgdb://` protocol when you click BOOP links on the website.

The project’s official repository has Windows, Linux, and macOS support. On Linux, Flatpak, manual installation, and Arch Linux AUR options are available.

- [SGDBoop official GitHub repository](https://github.com/SteamGridDB/SGDBoop){: target="_blank" rel="noopener noreferrer"}
- [SGDBoop installation page](https://www.steamgriddb.com/boop){: target="_blank" rel="noopener noreferrer"}

We can use the AUR package on Arch Linux. This is also the method I prefer.

```bash
yay -S sgdboop
```

During installation, approve the AUR package’s build and installation steps. AUR packages do not come from Arch Linux’s official repositories; they are prepared by the community. For this reason, examining the PKGBUILD file before installing a new AUR package is a good habit.

Package page: [AUR – sgdboop](https://aur.archlinux.org/packages/sgdboop){: target="_blank" rel="noopener noreferrer"}

## Enabling SGDBoop with SteamGridDB

After installing the application, open the [SGDBoop installation page](https://www.steamgriddb.com/boop){: target="_blank" rel="noopener noreferrer"}.

There is a test button here to check whether the application works correctly. Start the test. If your browser asks which application should open the `sgdb://` link, select SGDBoop and grant permission.

When the test succeeds, the BOOP buttons on SteamGridDB become usable.

This step is important because SGDBoop is not a tool designed to download artwork from the browser and have you move it manually into a folder. It catches the special links on the SteamGridDB site and applies the selected artwork to Steam.

!!! tip "If the test button does not work"
    Check that SGDBoop is installed. Then make sure your desktop environment associates the `sgdb://` protocol with the correct application. If the problem persists, you can examine the error records on the [SGDBoop GitHub Issues](https://github.com/SteamGridDB/SGDBoop/issues){: target="_blank" rel="noopener noreferrer"} page.

## Applying artwork to games added to Steam

We can now search for games through SteamGridDB.

In my example, I ran a game from Epic Games through Heroic Games Launcher and added it to my Steam library as a non-Steam game. Initially, this game had no cover artwork in Steam.

Search for the game name on the SteamGridDB site. Make sure you have entered the correct game page. Then open the artwork category you want to use.

Click the BOOP button below the artwork. When SGDBoop opens, you may need to select which Steam game to apply the artwork to.

Pay attention to these two options:

- **Steam:** For titles acquired through Steam or found as normal games in your Steam library.
- **Non-Steam:** For shortcuts added to Steam as non-Steam games.

Because my example is an Epic Games game, I use the **Non-Steam** option.

After selecting the correct game, SGDBoop applies the artwork to Steam. This means you do not need to download the artwork and move it manually with the file manager.

## Grid, Hero, Logo, and Icon artwork

The reason SteamGridDB has different artwork types is that every area in the Steam interface is not the same size.

### Grid – Vertical game cover

Grid artwork is the vertical cover we see on game cards in the Steam library. If you want to arrange your library visually, this is the first category to look at.

### Hero – Wide game background

Hero artwork is the wide horizontal background used on the game page. You may also encounter these artworks in wide Steam interfaces and Big Picture-like views.

### Logo – Game logo

Artwork in the Logo category generally has a transparent background. When placed over Hero artwork, it completes the appearance of the game page.

### Icon – Game icon

An Icon is the game's small icon. It may appear in the Steam library and in some interface areas where the shortcut is used.

!!! tip "Which artwork should I choose?"
    You can use Grid for a vertical cover in the library, Hero for the wide background on the game page, Logo for the title artwork, and Icon for the icon. You do not have to change all of them; arrange your library to suit your preferred appearance.

## Animated game artwork

Animated artwork can also be found on SteamGridDB. When searching for artwork, you can use the appropriate filters to separate these from other options.

I do not prefer to use animated artwork for every game. If you plan to use animated artwork for many games, I recommend observing Steam’s resource usage and your system’s performance.

It would not be correct to give a definite performance limit that applies to everyone here. Factors such as the artwork size, quantity, and the system on which Steam runs can change the result.

SteamGridDB also has options for filtering adult-oriented or disturbing content. You can hide content you do not want to see in search results with these filters.

## If Steam artwork does not refresh immediately

When I changed artwork in Heroic Games Launcher, the change appeared immediately. On the Steam side, I did not always see the same behavior.

In my test, all artwork became visible in the library after completely closing and reopening Steam.

Therefore, if you cannot see the change in the Steam interface after applying artwork with SGDBoop, first try completely closing and restarting Steam.

There is also a detail on the Icon side: not seeing an icon change does not necessarily mean that the artwork was never applied. First check the SGDBoop version and the application result. SGDBoop 1.4.4’s published changes also include a fix related to applying icons.[^1]

[SGDBoop release notes](https://github.com/SteamGridDB/SGDBoop/releases){: target="_blank" rel="noopener noreferrer"}

In my test shown in the video, the shortcut re-sending method was also shown as a solution. However, do not consider this a mandatory step that must be applied on every system. First restart Steam and make sure you are using the current version of the application.

## Backing up and restoring SteamGridDB artwork

Now we come to one of the important points of this guide, in my opinion.

Suppose you changed the artwork for hundreds of games. Then you need to format your system or move to another computer. You would not want to select all the artwork again.

In Steam’s local installation on Linux, custom game artwork is generally stored in this directory:

```text
~/.local/share/Steam/userdata/<Steam kullanıcı klasörü>/config/grid/
```

In the `<Steam user folder>` section, you will see Steam’s numeric folder belonging to the user. This number is not the same for every user.

In the example from my video, the path I used was:

```text
/home/friday13/.local/share/Steam/userdata/228214602/config/grid/
```

This is only an example path from my system. Do not use the same number on your own computer.

### Backup

The command below scans the `userdata` folder in Steam’s local installation directory and copies the `config/grid` folders belonging to the accounts it finds into a separate backup directory containing date-and-time information.

```bash
STEAM_ROOT="$HOME/.local/share/Steam"
USERDATA="$STEAM_ROOT/userdata"
BACKUP="$HOME/SteamGridDB-yedek-$(date +%Y%m%d-%H%M%S)"

if [[ ! -d "$USERDATA" ]]; then
    echo "Steam userdata dizini bulunamadı: $USERDATA"
    exit 1
fi

shopt -s nullglob
grid_dirs=( "$USERDATA"/*/config/grid )

if (( ${#grid_dirs[@]} == 0 )); then
    echo "Yedeklenecek grid klasörü bulunamadı."
    exit 1
fi

for grid_dir in "${grid_dirs[@]}"; do
    relative_path="${grid_dir#"$STEAM_ROOT"/}"
    destination="$BACKUP/$(dirname "$relative_path")"

    mkdir -p "$destination"
    cp -a "$grid_dir" "$destination/"
done

echo "Yedekleme tamamlandı:"
echo "$BACKUP"
```

When the backup is complete, the directory structure will roughly be:

```text
SteamGridDB-yedek-20261227-200000/
└── userdata/
    └── <Steam kullanıcı klasörü>/
        └── config/
            └── grid/
```

The date and time information is an example; the command uses the date at the moment it runs.

### Restore

Suppose you have reinstalled Steam after formatting and your backup folder is still in your home directory.

First completely close Steam. Then replace the `BACKUP` variable with the actual path of your own backup folder.

```bash
STEAM_ROOT="$HOME/.local/share/Steam"
BACKUP="$HOME/SteamGridDB-yedek-YYYYMMDD-HHMMSS"

if [[ ! -d "$BACKUP/userdata" ]]; then
    echo "Yedek userdata dizini bulunamadı."
    exit 1
fi

while IFS= read -r -d '' grid_dir; do
    relative_path="${grid_dir#"$BACKUP"/}"
    destination="$STEAM_ROOT/$relative_path"

    mkdir -p "$(dirname "$destination")"
    cp -a "$grid_dir" "$(dirname "$destination")/"
done < <(find "$BACKUP/userdata" -type d -path '*/config/grid' -print0)

echo "Geri yükleme tamamlandı."
```

This process copies the Grid folders found in the backup back into the Steam directory. If files with the same names exist, the files in the backup may overwrite the files at the destination; other files already at the destination are not automatically deleted.

!!! warning "Close Steam before restoring"
    Restoring files while Steam is open can conflict with the client’s own file updates. Completely close Steam before starting the process. It is also a good idea to back up your existing `grid` folders before restoring.

!!! note "If you use Steam Flatpak"
    In this guide, I have based the setup on a local Steam installation on Arch Linux. If you installed Steam through Flatpak, the directory structure may differ. For example, in a Flatpak installation, Steam data is stored under `~/.var/app/com.valvesoftware.Steam/`.[^2]

## Conclusion

SteamGridDB is a very useful platform for anyone who wants to personalize their game library. Thanks to Heroic Games Launcher’s own integration, you can change game covers directly from within Heroic, and with SGDBoop, you can easily edit the artwork for non-Steam games that you add to your Steam library.

For me, the most useful aspect is ensuring that games I add from different platforms such as Epic Games also look proper in my Steam library. Especially if you manage many games through Steam, the visual layout really makes a difference.

Also, do not forget the backup topic. To avoid having to prepare the artwork you spent a long time arranging again after formatting, backing up your `config/grid` folder is a good idea.

If you have a different method related to the steps shown in the video or a more practical backup tool, you can share it in the comments. I will learn something too. There is no error-free bash; if I missed something in a command or step, feel free to correct it.

Thank you for watching and reading.
<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>
## Video Guide
<lite-youtube
    videoid="hzWeEfmdF5w"
    title="Battlefield 3 on Linux: Lutris, EA App, Battlelog, and PunkBuster Guide">
</lite-youtube>

!!! note "If the Guide Video Is Not Visible"
    It will be published on December 30, 2026 at 20:00 Turkey Time. If you follow my channel and turn on notifications, you can be notified when it is published. [YouTube Channel](https://www.youtube.com/dolorisback?sub_confirmation=1)
---

## Sources

- [SteamGridDB](https://www.steamgriddb.com/){: target="_blank" rel="noopener noreferrer"}
- [SteamGridDB – Creating an API key](https://www.steamgriddb.com/profile/preferences/api){: target="_blank" rel="noopener noreferrer"}
- [SteamGridDB – SGDBoop installation page](https://www.steamgriddb.com/boop){: target="_blank" rel="noopener noreferrer"}
- [SGDBoop – GitHub repository and installation instructions](https://github.com/SteamGridDB/SGDBoop){: target="_blank" rel="noopener noreferrer"}
- [SGDBoop – Releases and change notes](https://github.com/SteamGridDB/SGDBoop/releases){: target="_blank" rel="noopener noreferrer"}
- [Flathub – SGDBoop](https://flathub.org/en/apps/com.steamgriddb.SGDBoop){: target="_blank" rel="noopener noreferrer"}
- [Arch Linux AUR – sgdboop](https://aur.archlinux.org/packages/sgdboop){: target="_blank" rel="noopener noreferrer"}
- [Heroic Games Launcher – GitHub](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher){: target="_blank" rel="noopener noreferrer"}

[^1]: SGDBoop 1.4.4 release notes contain a bug fix for an issue where icons were not applied. Therefore, updating the application is one of the first steps to check when icon problems occur in older versions.
[^2]: Flatpak application user data is generally stored under `~/.var/app/<application-id>/`. Check Steam’s actual data location according to your installation type.
