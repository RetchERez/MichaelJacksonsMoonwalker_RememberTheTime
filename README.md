# Remember The Time

**v1.6**

**By Retch**

Three original Egyptian stages for Michael Jackson's Moonwalker on Sega Genesis / Mega Drive, with custom music, new enemies and new Dance Magic animations.

## Downloads

| Download | Required input |
| --- | --- |
| [Main v1.6 ZIP](RememberTheTime_v16.zip?raw=true) | Clean World REV00 for standard patches; prepared ROM for optional_patches/ |
| [Separate compatibility add-ons](RememberTheTime_v16_Compatibility.zip?raw=true) | ROM already patched with the original Thriller and/or CD-audio patches |

At the top level, the main ZIP contains **FULL**, **DEMO** and **README.txt**. Both editions use the rebuilt Remember The Time soundtrack. Apply one of these standard BPS patches directly to clean REV00, CRC32 `6A70791B`.

The **optional_patches/** folder contains **our compatibility changes only** and its own README. The same add-ons are also available in the compatibility-only download. Obtain the [original Thriller/CD-audio patches from their creators](https://www.romhacking.net/hacks/5417/), apply them first, then use our matching compatibility BPS. Do not apply our standard patch as an additional step.

### Compatibility inputs

Begin each path with clean World REV00. Keep the input exactly as produced by the original IPS files, without an extra checksum-repair step.

| Original patches applied first | Input CRC32 for our add-on |
| --- | --- |
| `moonwlkr_cd_thriller.ips` | `264006E7` |
| `moonwlkr_cd.ips` | `3CAA916A` |
| `moonwlkr_cd.ips`, then `moonwlkr_cd_thriller.ips` | `709AEE96` |

Each folder offers FULL and DEMO. Read the compatibility README for exact input and output hashes. Neither download includes a game ROM, original third-party IPS, third-party soundtrack/driver payload, CUE, BIOS or audio recordings. CD audio requires your own files and the original project's setup; Egypt keeps its Genesis soundtrack.

## Features

- EGYPT 5-1, 5-2 and 5-3, exploring pyramid chambers, underground passages and a royal palace
- Connected rooms, stairways, platforms and automatic lifts
- Eight children among twenty searchable objects per stage, with hidden cat surprises
- Palace Guards, Spear Throwers, wrapped Mummies and wandering Scarabs
- Three concluding encounters, ending with Anubis and jumping mummy guards
- Custom Dance Magic and an approximately four-minute Remember The Time arrangement
- Robot Michael in 5-3, with flight, lasers and hidden-child reveal

**FULL** retains the original campaign, inserts Egypt after the Cavern as Round 5, and moves Factory to Round 6 before the original finale. **DEMO** starts in Egypt and ends with a thank-you screen; release Start and press it again to replay.

## What's new in v1.6

- Reduced sprite load without removing enemies or changing the artwork
- Faster Dance Magic timing calculations
- Mounted 24 decorative banners and cloths, restored their scenery margins and repaired exterior pillar support
- Two straightforward standard patches, with our compatibility add-ons in optional_patches/

## Screenshots

![Pyramid entrance](screenshots/v16_pyramid.png)
![Underground galleries](screenshots/v16_underground.png)
![Palace portico](screenshots/v16_palace.png)

## Required original ROM

| Property | Value |
| --- | --- |
| Revision | World REV00 |
| Size | 524,288 bytes |
| CRC32 | `6A70791B` |
| SHA-1 | `8960BAC2027CDEADB07E535A77597FB783E1433B` |

REV01 and Rev A are not supported. Use a BPS-compatible patcher and start a new game instead of loading a state from another release or variant.

## Changelog

- **v1.6** Sprite optimization, faster dance timing, scenery transparency and support fixes, and separate compatibility add-ons
- **v1.5a** Fixed the 5-2 boss stair trap and children drifting between floors during robot lift travel
- **v1.5** Fixed black scenery on the 5-1 Bubbles retry and included the graveyard search and enemy graphics repairs
- **v1.4** Restored the complete original search table and corrected graphics-transfer boundaries
- **v1.3** Rebuilt and extended the music, corrected entrance vocals and delay, repaired the 5-3 boss floor and enemy hurt/defeat art
- **v1.2** Redesigned the three stage layouts and improved enemy, search, decoration and lift placement
- **v1.1** Refined Michael's custom dance sprites to match the original proportions and palette
- **v1.0** Initial Egyptian round, enemies, encounters, artwork, music, dances and FULL/DEMO editions

## Known issues

- The reported 5-3 entry freeze remains unconfirmed and is not claimed fixed
- Broader hit-detection and stair-enemy reports remain under investigation
- Brief slowdown can still occur during heavy effects
- CD compatibility was checked in Genesis Plus GX; physical hardware and other implementations are not confirmed

## Post copy

- [Release BBCode](docs/RememberTheTime_v16_BBCode.txt)
- [RetroGameTalk BBCode with existing attachment references](docs/RememberTheTime_v16_RetroGameTalk_BBCode.txt)

Original compatibility project: [Thriller/CD-audio hack](https://www.romhacking.net/hacks/5417/). Those original patches remain the work of their creators and are required separately.

*This is the craziest thing I've ever AI-directed.*

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
