# alice-madness-returns: what others have published

One line per lead: what it is, where it is (a link), when it was checked, and its status
(`new` / `tried, worked` / `tried, did not work` / `not for us`). Only /gr edits this file.

Last swept: 2026-11-21 (FULL, first pass, by /gr in /lanes:fullscan). PCGamingWiki and Nexus refused the reader (403), so lines from them are `[reported]`.

## Engine and modding
- UE3, engine build 6760, package version 690; UE Explorer lists it as working (scripts) - https://github.com/EliotVU/Unreal-Library - checked 2026-11-21 - new - [verified 2026-11-21]
- UModel / UE Viewer: package 690, meshes, textures, animations, static meshes all supported - https://www.gildor.org/projects/umodel/compat - checked 2026-11-21 - new - [verified 2026-11-21]
- MadnessPatch (Wemino): MaxFPS limiter with physics kept at 30 FPS (hair, dress, PhysX, projectiles), CPU-PhysX crash fix, ultrawide FOV fix, borderless, developer console on F2; installs into the Win32 folder (Steam and EA app) - https://github.com/Wemino/MadnessPatch - checked 2026-11-21 - new - [verified 2026-11-21]
- The exe is 32-bit (Win32 folder) - from the MadnessPatch page - [hypothesis]
- Steam page: DX9.0c, needs an EA account and a single-use serial, no 64-bit build - https://store.steampowered.com/app/19680/ - checked 2026-11-21 - new - [verified 2026-11-21]
- PCGamingWiki page - https://www.pcgamingwiki.com/wiki/Alice:_Madness_Returns - checked 2026-11-21 - new - [reported] (403)

## Stereo and VR
- The game shipped with NVIDIA 3D Vision support (2011) - https://www.thessdreview.com/daily-news/affiliate-news/alice-madness-returns-physx-and-3d-vision-tested-on-all-nvidia-geforce-gtx-500-series-video-cards-hi-tech-legion/ - checked 2026-11-21 - new - [reported]
- HelixMod 3D Vision fix by chiz (2012, d3d9.dll + ShaderOverride; HUD and crosshair at depth; comments list AliceEngine.ini / AliceGame.ini tweaks and PhysX-freeze workarounds) - https://helixmod.blogspot.com/2012/02/alice-madness-returns-written-by-chiz.html - checked 2026-11-21 - new - [verified 2026-11-21]
- On the VorpX supported-games list (no profile details) - https://www.vorpx.com/supported-games/ - checked 2026-11-21 - new - [verified 2026-11-21]
- UEVR covers UE 4.8 to 5.x only, so not this UE3 game - https://github.com/praydog/UEVR - checked 2026-11-21 - not for us - [verified 2026-11-21]

## Camera and FOV
- Free-camera Cheat Engine table (June 2026): numpad move/roll, PgDn toggles, slow motion, god mode - https://anticowl.github.io/2026/06/03/AMR/ - checked 2026-11-21 - new - [verified 2026-11-21]
- A Nexus mod names a "FreeCamera" console command - https://nexusmods.com/alicemadnessreturns/mods/5 - checked 2026-11-21 - new - [reported]
- FOV by hand: a hotkey in BaseInput.ini plus an aspect-ratio hex edit in Engine.u; no Flawless Widescreen profile - https://steamcommunity.com/app/19680/discussions/0/1318835718942862310 - checked 2026-11-21 - new - [reported]

## Searched, nothing found (2026-11-21)
Luke Ross R.E.A.L. mod; Flawless Widescreen profile; Geo-3D / 3Dmigoto / ReShade-3D profile; any UE3-capable universal VR injector.

## Best first step [hypothesis]
MadnessPatch first (frame-rate-independent physics and a console). Then stereo through VorpX or the 3D Vision path plus the Helix fix. For a real VR mod, use the free-camera table's camera structure as the anchor for head tracking in a d3d9 hook.
