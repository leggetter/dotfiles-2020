# Scale the Depths shortcut

`scale-depths-saves` is a shortcut for the generic
`scripts/steam-save-profiles/steam-save-profiles` tool. It uses the known Mac or
Windows save path for Scale the Depths.

Disable Steam Cloud for the game and quit it before setting up or switching.
Keep Cloud off while using local profiles.

```text
scale-depths-saves init --profile main
scale-depths-saves create fresh-run
scale-depths-saves switch fresh-run
scale-depths-saves switch main
scale-depths-saves status
```

Run `init` only once. It copies the existing live save into the initial profile,
named `main` by default if you omit `--profile`. The live save is unchanged.
No other profile is created until you run `create`.
For more games and options, see `../steam-save-profiles/README.md`.
