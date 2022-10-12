# Troubleshooting Specific Games

Check [ProtonDB][3] to see if your game *should* work based on other's input. Other information and tips are also sometimes posted by other users.

You can also check the [PC Gaming Wiki][10] for information on game compatibility, local and cloud game files, and system support.

**Temporary Workarounds (not solutions)**:

If you can't run a Native game, try forcing Proton Experimental.

If you can't run a game installed in another storage device, try installing the game on the default storage device instead.

If you can't run a game with your dedicated GPU and have an integrated GPU, try using your integrated GPU.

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

## Kernel Logs

```shell
sudo dmesg
```

Particularly, lines with `apparmor="DENIED"` are most useful.

# View Snap Directories

```
snap run --shell steam
```

Then, run `cd $SNAP` as most directories you want will be here. Other useful directories may be listed in `env`. Type `exit` or `ctl+D` to exit.

# Launch Options

You can modify the launch options for a specific game by right clicking the game in your library > Properties > Launch Options. Any options should end with `%command%`.

# HiDPI

Enable HiDPI support in the client by going to `Steam > Settings > Interface` and check *Enlarge text and icons based on monitor size*. Then, restart Steam for the changes to take effect.

With PR [#34][9], Steam should correctly display cursors at their right size (and with the right icons!).

The [Arch wiki][8] also has some information regarding Steam and HiDPI issues.

# Opening Issues

Check [existing issues][5] for information regarding any issue you may have first. If nothing exists, open a new issue describing your problem [here][6]. Helpful information to include would be your Steam snap and Snapd versions, Proton version(s), system/GPU information, and any relevant logs.

# Using Unverified Builds

***Unverified builds are UNTESTED and may not be stable.**  
You probably shouldn't be doing this unless recommended to or are testing a specific fix. **Always** revert back to a verified branch afterwards.*

## Installing

Download the `snap` artifact you need from its Action. They usually can be found on the "Summary" tab of the Action corresponding to the commit/merge. [All action runs can be found here, too](https://github.com/canonical/steam-snap/actions).

Unzip the file you downloaded and open up a terminal. Run `snap install /path/to/your/steam.snap --dangerous`.

Now, run Steam as usual with `snap run steam`.

## Revert to Verified

After testing the change, you need to revert back to a verified branch to get regular updates again.

Run `snap refresh steam --amend` to switch to a verified branch.

[1]: https://store.steampowered.com/about/
[2]: https://docs.snapcraft.io/snapcraft-overview
[3]: https://www.protondb.com/
[4]: https://store.steampowered.com/greatondeck
[5]: https://github.com/canonical/steam-snap/issues
[6]: https://github.com/canonical/steam-snap/issues/new/choose
[7]: https://en.wikipedia.org/wiki/Tux_(mascot)
[8]: https://wiki.archlinux.org/title/HiDPI#Steam
[9]: https://github.com/canonical/steam-snap/pull/34
[10]: https://www.pcgamingwiki.com/wiki