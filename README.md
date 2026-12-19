# Dyson Sphere Program (Nebula) - AMP template

AMP Generic Module template for a headless Nebula multiplayer server.

- Game: Dyson Sphere Program (Steam app 1366540, Windows build downloaded by SteamCMD, run under Wine)
- Mod: Nebula + BepInEx 5.4.17, installed from Thunderstore with all declared dependencies
- Image: `cubecoders/ampbase:wine-stable`
- Port: 8469/TCP (Nebula `HostPort`)

## Using it

Add this repository to **Configuration > Instance Deployment > Configuration Repositories** in ADS as `owner/repo:branch`,
refresh, then create an instance from "Dyson Sphere Program (Nebula)".

The Steam account used for the download must own Dyson Sphere Program. Anonymous login is disabled; AMP prompts for the
credentials and Steam Guard code during the first update.

Nebula versions must match between server and clients. Set **Nebula Version** to pin one.

## Files

| File | Purpose |
|------|---------|
| `dyson-sphere-program-nebula.kvp` | Main template |
| `...config.json` | Settings shown in the AMP UI |
| `...metaconfig.json` | Maps `nebula.cfg` / `BepInEx.cfg` to those settings |
| `...ports.json` | Port definitions |
| `...updates.json` | Update stages: SteamCMD, Wine prefix, BepInEx and Nebula install |
