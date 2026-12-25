# Drakonix Tech Pack

NeoForge 1.21.1 modpack (packwiz, in `pack/`) plus the infra to self-host it.
`README.md` is the full reference; this file is what's easy to get wrong.

## Server

- Public address: `drakonixtechpack.playit.plus:23387` (playit.gg tunnel)
- Local: game port 25567, RCON 25577
- Unit: `minecraftserver-drakonixtechpack`, files in `/srv/minecraft/drakonixtechpack`
  (owned by `minecraft`, not readable without sudo)
- Other Minecraft servers share this host. Only touch `*-drakonixtechpack` units.

Upgrade steps: README, "Upgrading the live server (systemd)". Stop, back up, deploy,
start. These need sudo and disconnect players, so only run them when asked.

## Changing mods

- Run `packwiz` from inside `pack/`. Prefer Modrinth; use CurseForge if it isn't there.
- `packwiz curseforge add` can replace an existing Modrinth dependency with the
  CurseForge copy. Check `git diff`, revert unwanted swaps, then `packwiz refresh`.
- Check the jar's `META-INF/neoforge.mods.toml` for its minimum NeoForge version
  against `pack/pack.toml`. packwiz doesn't check this.
- `just packwiz-export` builds everything, and deletes the existing `build/` first.
- An export only proves downloads work. Boot-test a copy of `build/server` outside the
  repo, on a different port, with Java 21. A boot test never exercises player login, so
  after a NeoForge bump also join with a real client before releasing.

## Releasing

`just tag <version>` commits only `pack/pack.toml` and `pack/index.toml`, then pushes
and triggers the public release. Commit new `pack/mods/*.pw.toml` files first, or the
release will be broken.
