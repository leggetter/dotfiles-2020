# Steam Save Profiles

A small, dependency-free Python 3 tool for games whose saves live in **one
directory of files**. It can run on macOS and Windows. It does not discover
arbitrary games automatically, manage Windows registry saves, or convert save
formats between operating systems.

Steam Cloud can download or upload the wrong profile. Before `init` or `switch`,
quit the game and disable Steam Cloud for that game in **Steam Library →
Properties → General**. Keep it disabled while using local profiles. The tool
asks for confirmation but cannot inspect or change Steam's Cloud setting.

## Commands

On macOS, open a new shell after updating dotfiles and use the
`steam-save-profiles` alias. On Windows, install Python 3 and run
`py -3 path\to\.dotfiles\scripts\steam-save-profiles\steam-save-profiles ...`.

```text
steam-save-profiles init scale-depths --profile main
steam-save-profiles create scale-depths second-run
steam-save-profiles switch scale-depths second-run
steam-save-profiles switch scale-depths main
steam-save-profiles status scale-depths
```

Scale the Depths has a built-in save path on macOS and Windows. For other games,
provide the **directory containing the save files**, not the game installation
directory. Use a short ID for the game:

```text
steam-save-profiles init my-game --save-dir "/path/to/saves" --profile main
steam-save-profiles create my-game new-run
steam-save-profiles create my-game practice --copy-from main
steam-save-profiles switch my-game new-run
```

On Windows, quote the path, for example:

```text
py -3 path\to\steam-save-profiles init my-game --save-dir "%USERPROFILE%\AppData\LocalLow\Studio\Game" --profile main
```

The tool stores profiles and timestamped recovery snapshots under
`~/Documents/Steam Save Profiles` (the current user's Documents folder on
Windows). It replaces the whole live save directory on a switch. `create`
without `--copy-from` starts with an empty directory; launch the game after
switching to let it create a fresh save. Each machine needs its own `init` with
its own save path. Copying a profile between Mac and Windows is safe only if
the game itself uses compatible save files; the tool cannot determine this.

The existing `scale-depths-saves` alias remains as a shortcut for this game.
Its `init` command assigns the existing save to `main` by default, or to the
name you pass with `--profile`; create additional profiles explicitly. Do not
mix it with the old standalone script if you already initialized an old backup
under `~/Documents/Scale the Depths Saves`.
