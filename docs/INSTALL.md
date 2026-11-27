# Install

This is a client mod, not an archive. No password.

## 1. Fabric

Run the official installer and create a `1.21.1` (or any 1.21.x) profile. Java 21 is required.

## 2. Fabric API

Drop the Fabric API jar into `mods`. Without it the game will not start.

## 3. The mod

Copy the jar from the release into `%appdata%\.minecraft\mods`.

## 4. Launch

Select the Fabric profile. Forge profiles will not load it.

## 5. Keys

`Options → Controls → Key Binds` lists the modules. Defaults are `R` `F` `X` `Z` `G`.

## Symptoms

| Symptom | Fix |
|---|---|
| Not in the mod list | Fabric profile, Java 21 |
| Crashes on launch | Fabric API, remove other mods |
| Keys do nothing | check for bind conflicts |
| Rendering heavy | turn Xray and ESP off |

## Uninstall

Delete the jar. Config stays in `config` if you want to clean that too.
