# BRUTALISTICK VR on Quest

Progress notes for a private, unofficial port of [BRUTALISTICK VR](https://store.steampowered.com/app/2669380/) to standalone Meta Quest, made from an owned Steam copy.

**Status: playable, work in progress. Fights are not smooth yet.** Last update: 27 December 2026.

**There is no download.** The port contains the game's maps, models, sounds and code, and those belong to its developer, Kubunautilus. This repository only describes the work.
The project has no connection to the developer. If you like the game, buy it on Steam.

## The port
| | |
|---|---|
| Kind | native ARM64 app, no streaming and no emulation |
| Tested on | Quest 3S |
| Game version | Early Access, Steam build 24736798 |
| Engine | Unity 6000.0.59f2 with URP, the version of the game |
| Graphics | Vulkan, both eyes in one pass, 4x MSAA, foveated rendering |
| Speed control | sharpness, glow and shadows follow the time the headset has left |

## Progress
**Runs on the headset**
- Start, menu and hub
- Waves, but with a lot of lag

**Done and checked on the PC, not confirmed on the headset yet**
- The hub mirror with its original look (tested for one eye)
- Idle scripts sleep: about 14% less time per frame in the same fight (one run each)

**Being worked on: lag during waves**

| Found | Change | Result on the PC |
|---|---|---|
| Sounds were loaded when first heard, 8 to 22 ms each | They load with the map | gone from the slowest frames |
| Collision shapes of broken pieces, up to 6 ms in one frame | Made on the other processor cores | about 0.01 ms per piece left on the main core |
| Pieces were copied while something broke, about 1.5 ms each | A stock is filled in quiet frames | more than 9 of 10 pieces come from the stock |
| Blood redrew a position map for every moving body part | The movement is calculated instead | about 78 drawing passes per frame down to about 21 (calculated) |
| Hundreds of tiny bits of broken bodies, each with a shadow | No shadow for tiny bits, far ones are skipped | shadows cast by body bits from 1,101 down to 52 (one run each) |

The numbers come from a stress test in the Unity editor on a PC. How much it helps on the headset still has to be seen.

**Still open**
- Smoke, one decal and grass use simplified shaders
- Two cannons did not fire in the automatic test
- The mirror in both eyes on the headset
- The roof brightness in the City map

## How it is made
1. [il2cs](https://github.com/swizzler-coder/il2cs), an open decompiler written for this, recovers the C# from the compiled game and compares the functions with the original.
2. The code goes into a Unity project of the same version, together with the assets of the owned copy.
3. Shaders are translated from their compiled form, or written again by hand where that does not work.
4. PC-only parts such as SteamVR are replaced or switched off.
5. An automatic test plays maps on a PC, starts waves, shoots, and lists errors and slow frames.
