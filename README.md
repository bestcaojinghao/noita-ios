# Noita iOS / iPadOS

iPadOS build of [Noita](https://noitagame.com/) based on [mina4mac](https://github.com/paulstraw/mina4mac) and [noitadroid](https://github.com/zhouwuqi/noitadroid), with the original game audio banks and a statically linked FMOD Engine 2.03.06 iOS runtime adapted for the game's 2.01.05 bank/API version.

## Download

- [Noita iOS 0.3.1 (build 2) — Audio, unsigned IPA](https://github.com/bestcaojinghao/noita-ios/releases/tag/v0.3.1)
- Size: 1,429,081,418 bytes
- SHA-256: `b42780fcc6565724a7366a3b5757a294107f63adbde38791af2a102d8dcce783`
- Unsigned IPA: re-sign with Sideloadly or AltStore before installing.
- First launch copies about 1.54 GB of game data into `Documents/noita`.

## Build notes

- Game payload: 489 files, 1,539,415,011 bytes.
- Audio: `data/audio/Desktop/` has 26 files (25 `.bank` + `material_relations.csv`, 1,278,196,008 bytes).
- FMOD bridge: static `libfmod_iphoneos.a` + `libfmodstudio_iphoneos.a`; engine version passed as `0x00020306`, game-visible version returned as `0x00020105`; 2.01 distance queries adapted to 2.03 `GetMinMaxDistance`; `AVAudioSessionCategoryPlayback` set at startup.
- Verified: IPA CRC/testzip, arm64 Mach-O, no undefined FMOD symbols, and Linux-host FMOD 2.03.06 playback of the 2.01 banks (25 banks, 987 events, non-silent WAV output).
- Not verified on an iPad device yet.
