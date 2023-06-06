# Troubleshooting Specific Games

You may check the [reports][reports] discussions for troubleshooting tips with a specific game, and expected results. Also check [ProtonDB][3] to see if your game *should* work based on other's input. If our [reports][reports] don't contain the game you're experiencing issues with, feel free to add it with the [steam.report tool][steamreport]. Some games may also be listed on the [Known Workarounds page][workarounds].

You can also check the [PC Gaming Wiki][10] for information on game compatibility, local and cloud game files, and system support.

**Temporary Generic Workarounds (not solutions)**:

If you can't run a Native game, try forcing Proton Experimental.

If you can't run a game installed in another storage device, try installing the game on the default storage device instead.

If you can't run a game with your dedicated GPU and have an integrated GPU, try using your integrated GPU.

Connect `hardware-observe` and `system-observe`: `snap connect steam:hardware-observe`, `snap connect steam:system-observe`.

# Switch/Update Branch

## Beta (recommended)

```shell
snap refresh steam --beta
```

## Edge (bleeding edge)

```shell
snap refresh steam --edge
```

This branch is synced with the `main` branch of this repository at a regular interval.

## Check Version/Branch

```shell
snap info steam
```

# View Logs

## Steam/Game Logs

Run Steam with

```shell
snap run steam
```

Steam and game-related logs will be displayed in the same terminal window.

## Game Logs

To create a file with the output of a specific game, add the following to a game's [Launch Options](#launch-options):

```
%command% > $HOME/game_log 2>&1
```

This will create a text file containing the game's output in `/home/$USER/snap/steam/common/game_log`.

[*Credit to thatLeaflet.*](https://github.com/canonical/steam-snap/issues/49#issuecomment-1294286910)

## Kernel Logs

```shell
sudo dmesg
```

Particularly, lines with `apparmor="DENIED"` are most useful.

# Enter Snap Shell

```
snap run --shell steam
```

Then, run `cd $SNAP` as most directories you want will be here. Other useful directories may be listed in `env`. Type `exit` or `ctl+D` to exit.

# Launch Options

You can modify the launch options for a specific game by right-clicking the game in your library > Properties > Launch Options. Any options should end with `%command%`.

# HiDPI

Enable HiDPI support in the client by going to `Steam > Settings > Interface` and check *Enlarge text and icons based on monitor size*. Then, restart Steam for the changes to take effect.

With PR [#34][9], Steam should correctly display cursors at their right size (and with the right icons!).

The [Arch wiki][8] also has some information regarding Steam and HiDPI issues.

# Submitting a Steam Report

Individual games and setups will often face unique issues, which is why it may be useful to report games/your setup to us for review. As of Snap revision 66 (currently in edge), a script is included to automatically collect some system data and open a new discussion post for reporting. To use it, follow the steps below:

1. Open a terminal window
2. Make sure `system-observe` and `hardware-observe` are connected. **You only need to do this once**. Run both of the following:
```shell
snap connect steam:system-observe
snap connect steam:hardware-observe
```
3. Run the steamreport tool
```shell
snap run steam.report
```
  - Run `snap run steam.report <game-name>` to use the game's name as the report subject
  - Run `snap run steam.report --no-submit` to just display the information gathered
  - *You may alternatively run `steamreport` from inside the Snap's shell environment.*
4. A browser window should open to a new post on the [Game Reports discussion category](https://github.com/canonical/steam-snap/discussions/categories/game-reports). If you have any additional logs, paste them at the end of the post; any additional details you can provide can be helpful. If a post for your game already exists, consider adding your information as a comment on the existing post instead of creating a new one. Feel free to add workarounds and your individual investigations to these threads as well.

*NOTE: This is NOT a replacement for [issues][issues]. Instead, discussion posts are a way to communicate a game's functionality with your setup and troubleshoot with other users. If the game, your setup, or other users' setups expose a new problem, an issue will be opened. This is to reduce issue clutter, and discuss workarounds to specific games.*

# Opening Issues

Check [existing issues][issues] for information regarding any issue you may have first. If nothing exists, open a new issue describing your problem [here][6]. Helpful information to include would be your Steam Snap and snapd versions, Proton version(s), system/GPU information, and any relevant logs. You may use the Steam Report tool described above to gather most of the needed information for you, just run it with `--no-submit`.

# Using Unverified Builds

***Unverified builds are UNTESTED and may not be stable.**  
You probably shouldn't be doing this unless recommended to or are testing a specific fix. **Always** revert to a verified branch afterwards.*

## Installing

Download the `snap` artifact you need from its Action. They usually can be found on the "Summary" tab of the Action corresponding to the commit/merge. [All action runs can be found here, too](https://github.com/canonical/steam-snap/actions).

Unzip the file you downloaded and open up a terminal. Run `snap install /path/to/your/steam.snap --dangerous`.

Now, run Steam as usual with `snap run steam`.

## Revert to Verified

After testing the change, you need to revert to a verified branch to get regular updates again.

Run `snap refresh steam --amend` to switch to a verified branch.

[1]: https://store.steampowered.com/about/
[2]: https://docs.snapcraft.io/snapcraft-overview
[3]: https://www.protondb.com/
[4]: https://store.steampowered.com/greatondeck
[6]: https://github.com/canonical/steam-snap/issues/new/choose
[7]: https://en.wikipedia.org/wiki/Tux_(mascot)
[8]: https://wiki.archlinux.org/title/HiDPI#Steam
[9]: https://github.com/canonical/steam-snap/pull/34
[10]: https://www.pcgamingwiki.com/wiki
[issues]: https://github.com/canonical/steam-snap/issues
[reports]: https://github.com/canonical/steam-snap/discussions/categories/game-reports
[steamreport]: https://github.com/canonical/steam-snap/wiki/Troubleshooting#submitting-a-steam-report
[workarounds]: https://github.com/canonical/steam-snap/wiki/Known-Workarounds