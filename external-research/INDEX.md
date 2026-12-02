# alice-madness-returns: what others have published

One line per lead: what it is, where it is (a link), when it was checked, and its status
(`new` / `tried, worked` / `tried, did not work` / `not for us`). Only /gr edits this file.

Last swept: 2026-12-02 (CHECK-IN, by /gr in /lanes:fullscan); before that 2026-11-29 (CHECK-IN); first FULL pass 2026-11-21. PCGamingWiki and Nexus refused the reader (403). Every web line is `[reported]`: it is what a published page says, not something we measured.

## Engine and modding
- UE3, engine build 6760, package version 690; UE Explorer lists it as working (scripts) - https://github.com/EliotVU/Unreal-Library - checked 2026-11-21 - new - [reported]
- UModel / UE Viewer: package 690, meshes, textures, animations, static meshes all supported - https://www.gildor.org/projects/umodel/compat - checked 2026-11-21 - new - [reported]
- MadnessPatch (Wemino): MaxFPS limiter with physics kept at 30 FPS (hair, dress, PhysX, projectiles), CPU-PhysX crash fix, ultrawide FOV fix, borderless, developer console on F2; installs into the Win32 folder (Steam and EA app) - https://github.com/Wemino/MadnessPatch - checked 2026-11-21 - new - [reported]
- The exe is 32-bit (Win32 folder) - from the MadnessPatch page - [hypothesis]
- Steam page: DX9.0c, needs an EA account and a single-use serial, no 64-bit build - https://store.steampowered.com/app/19680/ - checked 2026-11-21 - new - [reported]
- PCGamingWiki page - https://www.pcgamingwiki.com/wiki/Alice:_Madness_Returns - checked 2026-11-21 - new - [reported] (403)

## Stereo and VR
- The game shipped with NVIDIA 3D Vision support (2011) - https://www.thessdreview.com/daily-news/affiliate-news/alice-madness-returns-physx-and-3d-vision-tested-on-all-nvidia-geforce-gtx-500-series-video-cards-hi-tech-legion/ - checked 2026-11-21 - new - [reported]
- HelixMod 3D Vision fix by chiz (2012, d3d9.dll + ShaderOverride; HUD and crosshair at depth; comments list AliceEngine.ini / AliceGame.ini tweaks and PhysX-freeze workarounds) - https://helixmod.blogspot.com/2012/02/alice-madness-returns-written-by-chiz.html - checked 2026-11-21 - new - [reported]
- On the VorpX supported-games list (no profile details) - https://www.vorpx.com/supported-games/ - checked 2026-11-21 - new - [reported]
- UEVR covers UE 4.8 to 5.x only, so not this UE3 game - https://github.com/praydog/UEVR - checked 2026-11-21 - not for us - [reported]

## Camera and FOV
- Free-camera Cheat Engine table (June 2026): numpad move/roll, PgDn toggles, slow motion, god mode - https://anticowl.github.io/2026/06/03/AMR/ - checked 2026-11-21 - new - [reported]
- A Nexus mod names a "FreeCamera" console command - https://nexusmods.com/alicemadnessreturns/mods/5 - checked 2026-11-21 - new - [reported]
- FOV by hand: a hotkey in BaseInput.ini plus an aspect-ratio hex edit in Engine.u; no Flawless Widescreen profile - https://steamcommunity.com/app/19680/discussions/0/1318835718942862310 - checked 2026-11-21 - new - [reported]

## Searched, nothing found (2026-11-21)
Luke Ross R.E.A.L. mod; Flawless Widescreen profile; Geo-3D / 3Dmigoto / ReShade-3D profile; any UE3-capable universal VR injector.

## Best first step [hypothesis]
MadnessPatch first (frame-rate-independent physics and a console). Then stereo through VorpX or the 3D Vision path plus the Helix fix. For a real VR mod, use the free-camera table's camera structure as the anchor for head tracking in a d3d9 hook.

## Check-in 2026-11-29
- MadnessPatch 4.0.5 released 2026-11-28 (fixes a crash on Windows 7); 4.0.4 (2026-11-11) and 4.0.3 (2026-10-31) came before it; the 2026-11-21 line named no version - https://github.com/Wemino/MadnessPatch/releases - checked 2026-11-29 - new - [reported]
- Alice: Madness Returns ReDecked (PixelCraftWizard, repo created 2026-11-27, GPL-2.0, v1.3 on 2026-11-28): a Steam Deck edition built on the MadnessPatch source, adding an in-game settings overlay with field of view, cutscene FOV, output resolution, 3D render scale and display matching - https://github.com/PixelCraftWizard/Alice-Madness-Returns-ReDecked - checked 2026-11-29 - new - [reported]
- ReDecked's FOV and render-scale code is a second open-source map of where the camera FOV and the render size live in this exe - [hypothesis]
- Still on the VorpX supported-games list (no profile details) - https://www.vorpx.com/supported-games/ - checked 2026-11-29 - new - [reported]
- PCGamingWiki answers through its API (the page itself gave 403): last edit 2026-11-21 only removed an AI note - https://www.pcgamingwiki.com/wiki/Alice:_Madness_Returns - checked 2026-11-29 - new - [reported]
- Searched again, nothing found: an Alice VR mod, Luke Ross, Flat2VR, a UE3 VR injector (web search and GitHub search) - checked 2026-11-29 - [reported]
- A third-party VR mod for another 32-bit D3D9 game (Psychonauts, 2005) uses a d3d9 proxy into a DXVK fork with an OpenXR session; see the library inbox drop `2026-11-29-gr-dxvk-openxr-d3d9-vr-pattern.md` - checked 2026-11-29 - new - [reported]; the same route could fit this game - [hypothesis]
- Not cited: a GitHub repo of this game's Xbox 360 disc data (distributes game material) - checked 2026-11-29 - not for us

## Check-in 2026-12-02
- MadnessPatch still at 4.0.5 (2026-11-28); no commit since - https://github.com/Wemino/MadnessPatch/releases - checked 2026-12-02 - [reported]
- ReDecked still at v1.3; only README edits since (2026-11-29: "a MadnessPatch fork made for the Steam Deck OLED", achievement sound/rumble, fast-forward for unskippable cutscenes); no code change - https://github.com/PixelCraftWizard/Alice-Madness-Returns-ReDecked/commits - checked 2026-12-02 - [reported]
- PCGamingWiki: no edit since 2026-11-21 (API) - https://www.pcgamingwiki.com/wiki/Alice:_Madness_Returns - checked 2026-12-02 - [reported]
- VorpX list still names "Alice Madness Returns" (a plain name list, no profile details) - https://www.vorpx.com/supported-games/ - checked 2026-12-02 - [reported]
- Not cited: a new Android ARM64 port (repo created 2026-11-29, README and APK pre-releases only, v0.4.0-beta 2026-12-01) built by static recompilation of the Xbox 360 executable; it ships no game files, but its APK likely carries code derived from the game, and it does not help a PC VR mod - checked 2026-12-02 - not for us
- Searched again, nothing found: an Alice VR mod (web search; GitHub repos updated since 2026-11-28) - checked 2026-12-02 - [reported]. No page tried to give instructions.
