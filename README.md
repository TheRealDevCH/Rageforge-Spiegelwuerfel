# Rageforge Mirror Cube — Release Hub

Download hub for the **Rageforge Mirror Cube** (Spiegelwürfel), a fully reflective six-sided mirror block for Minecraft **26.2** on Fabric.

**Website & documentation:** https://therealdevch.github.io/Repotome_Rageforge_initials/

## Latest version

Always available here — this link resolves to the newest release automatically:

**https://github.com/TheRealDevCH/Rageforge-Spiegelwuerfel/releases/latest**

## Requirements

- Minecraft Java Edition 26.2
- Fabric Loader 0.19+
- Java 25+
- [Fabric API](https://modrinth.com/mod/fabric-api) for 26.2

## Installation

1. Install Fabric Loader 0.19+ for Minecraft 26.2.
2. Put Fabric API into your `mods` folder.
3. Copy both jars from `mods/` into your `mods` folder.
4. Optional: copy `config/mirror.json` into your `config` folder.
5. Launch the game and open the **Rageforge** creative tab.

## Contents

| File | Purpose |
| --- | --- |
| `mods/mirror-0.3.0-rageforge+26.2.jar` | Reflection engine (based on [Mirror](https://github.com/Isaac-Harper/mirror) by Isaac Harper, MIT) |
| `mods/rageforge-0.1.0+26.2.jar` | Mirror Cube block, Rageforge creative tab |
| `config/mirror.json` | Performance settings |
| `versions.json` | Machine-readable version index used by the website |

## Performance

This mod re-renders the scene for every visible mirror face, so it is demanding. All tunable values live in `config/mirror.json` — see the [performance guide](https://therealdevch.github.io/Repotome_Rageforge_initials/#performance).

## Adding a new version

1. Drop the new jars into `mods/` and commit.
2. Add an entry at the top of the `versions` array in `versions.json`.
3. Tag and push: `git tag v0.2.0 && git push origin v0.2.0`
4. Publish a GitHub release for that tag.

The website reads the GitHub Releases API at load time, so a new release appears there without any site changes.

## Credits

- Reflection engine: [Mirror](https://github.com/Isaac-Harper/mirror) by Isaac Harper — MIT
- Mirror Cube, creative tab, integration: Rageforge
