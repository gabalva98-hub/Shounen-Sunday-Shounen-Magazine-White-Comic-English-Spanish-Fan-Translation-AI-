# Shounen Sunday & Shounen Magazine — White Comic | English & Spanish Fan Translation

[Release 0.7.1](https://github.com/gabalva98-hub/Shounen-Sunday-Shounen-Magazine-White-Comic-English-Spanish-Fan-Translation-AI-/releases/tag/0.7.1) · [All project updates](https://github.com/gabalva98-hub/My-projects-status)

[Español](README_ES.md)

An unofficial, free English and Latin American Spanish fan translation of **Shounen Sunday & Shounen Magazine — White Comic** for **Nintendo DS**, presented by **Gyasuke**.

**AI-assisted project:** This project makes use of artificial intelligence (AI) in translation, editorial and terminology review, ROM hacking, and tool development. The use of AI is disclosed for transparency. The translation remains under review, and community testing and feedback help identify and correct errors.

The translation is distributed through an **offline HTML patcher**. The game is not included: you must provide your own original Japanese game dump.

**IMPORTANT — Browser compatibility:** The HTML patcher may not work correctly in some browsers, such as **Brave**. To avoid patching issues, the latest version of **Microsoft Edge or Google Chrome** is strongly recommended.

**Version:** 0.7.1  
**Release:** Public maintenance update  
**Supported edition:** Original Japanese Nintendo DS release — **BM3J**  
**Translation languages:** English and Latin American Spanish  
**Patcher interface languages:** English and Spanish, independent of the selected game language.

**Required file:** an original, unmodified Japanese ROM in NDS format (128 MiB / 134,217,728 bytes), either uncompressed or inside a ZIP archive containing exactly one NDS file. Previously patched or modified ROMs and unsupported dumps are not accepted.

## Screenshots

Actual screenshots of version 0.7.1 running in melonDS 1.1, at native Nintendo DS resolution.

| English | Latin American Spanish |
| --- | --- |
| ![Title menu EN](screenshots/white-menu-en.png) | ![Title menu ES](screenshots/white-menu-es.png) |
| ![Protagonist selection EN](screenshots/white-select-en.png) | ![Protagonist selection ES](screenshots/white-select-es.png) |
| ![Story dialogue EN](screenshots/white-story-en.png) | ![Story dialogue ES](screenshots/white-story-es.png) |
| ![Exploration EN](screenshots/white-explore-en.png) | ![Exploration ES](screenshots/white-explore-es.png) |

## What's included

- English and Latin American Spanish translations of the main story, optional events, character conversations, recruitment scenes, and battle dialogue.
- Translated menus, tutorials, items, techniques, descriptions, character profiles, manga synopses, and map text within the identified translation scope.
- Translated interface graphics and title-screen elements, with adjustments to text placement and readability.
- Latin bitmap fonts with support for Spanish accents, punctuation, and other required characters.
- Editorial and terminology review against the Japanese script, with attention to character voices, series references, jokes, and consistency across both translations.
- Script-wide structural checks covering 35,904 text records and 785 text banks per language, with preservation of internal data and dynamic text controls. These figures include records intentionally left unchanged and are not counts of translated dialogue alone.
- Battle dialogue layout review, including shortened lines and corrections to words split across lines.
- Added physical controls for exploration, interaction, and dialogue advancement, while preserving the original touchscreen controls.
- Localized Nintendo DS banner title, which is used by compatible emulators and game launchers. The original game icon and game code are preserved.
- A standalone HTML patcher with both translations included, original-file verification, and output integrity checks.
- Local processing: your game is not uploaded to a server.

## Added physical controls

The original game was designed around the Nintendo DS touchscreen and stylus. This translation adds physical-button support for exploration, making it easier to move around the maps without relying exclusively on the stylus.

| Input | Function |
|---|---|
| D-pad | Run in the selected direction during exploration. |
| R + D-pad | Walk in the selected direction during exploration. |
| A (exploration) | Interact with nearby characters or interactive objects when the corresponding interaction is available. |
| A (dialogue) | Advance dialogue when the game is waiting for input. |
| Touchscreen / stylus | Original touch controls remain available and take priority. |

The A button simulates a tap at the center of the touchscreen. Its behavior therefore depends on the current screen and interaction state. It is not a universal confirmation button for every screen.

**Combat and menus remain primarily touchscreen-based**, as in the original game. The added buttons do not replace the original touch interface or turn every menu into a button-controlled menu.

## What's new in 0.7.1

- Revised the `0`, `8`, `H`, `F` and `7` glyphs in the 8-, 12- and 16-pixel font modes to improve readability, especially at small display sizes.
- The translation, physical controls and save format are unchanged.
- The font update has passed binary checks; its appearance in the affected emulator still needs confirmation.

## Installation

1. Back up your original game and save data.
2. Open the supplied White Comic HTML patcher in an up-to-date compatible browser on a computer or Android device. A desktop version of Chrome or Edge is recommended if your mobile browser runs out of memory.
3. Select your original Japanese White Comic ROM. The patcher accepts an unmodified `.nds` file or a `.zip` archive containing exactly one `.nds` file.
4. Choose **English** or **Latin American Spanish** under **Game translation language**. **Interface language** changes only the patcher's own text. You can select **Check original game** to verify the input before rebuilding.
5. Select **Rebuild translated game**. Keep the browser open and allow sufficient free memory and storage for processing and the 128 MiB output file.
6. When verification is complete, download the resulting `.nds` file using **Download patched ROM**.
7. Open the translated ROM in a compatible Nintendo DS emulator or use a compatible Nintendo DS loader on real hardware. The patch does not provide emulators, firmware, or loading tools.

**Important:** always start with the original Japanese ROM, never a previously patched copy. This release is cumulative; no previous patch is required. Back up your save data before replacing an existing copy. If your emulator associates save files with ROM filenames, make sure the translated ROM is associated with the correct save without overwriting your backup.

## Compatibility and testing

The supported game is the original Japanese Nintendo DS release, game code **BM3J**. The patcher verifies the full SHA-256 hash of the original ROM rather than relying only on its filename or game code.

Original ROM SHA-256:

```text
93568331a5a336d4c210a97fb5dc4233f51a181d405e95b9ef96080a65350380
```

During development, both language builds were checked in **melonDS 1.1** and reached the title screen. The previous patcher build also passed automated application tests in both languages, including ZIP and NDS input, original-ROM validation, rejection of incompatible input, and byte-for-byte comparison with independently reconstructed ROMs.

These checks do not replace a complete gameplay review. The translated banner, all revised scenes and combat variations, and the complete patcher workflow in real desktop and mobile browsers still require in-use verification. Compatibility with every emulator, flashcart, loader, or real Nintendo DS setup is not guaranteed.

## Known limitations and bug reports

- This is an ongoing public fan translation. Translation errors, inconsistent terminology, clipped text, alignment issues, or untranslated graphics and text may remain.
- Some Japanese records are retained because they contain internal identifiers, event references, or other engine data. A small number of map labels have not yet been confirmed as visible in normal gameplay.
- Some tutorial and combat text changes have passed structural checks but still require verification in their actual gameplay context.
- Physical controls are intended for exploration and dialogue; they do not replace touchscreen controls in combat and menus.

When reporting a problem, include the patch version, selected language, emulator and version or console/loader, affected location, event, character, battle or screen, and the steps to reproduce it. A screenshot or short video helps identify the issue. A save file from shortly before the problem can also help reproduce it. Back up your save before attempting to reproduce a bug.

**Do not include ROM files or BIOS files in bug reports.**

## Credits

**Project presentation and coordination:** Gyasuke.

Thank you to everyone who helps test the translation and report issues.

## Distribution

This is an **unofficial, non-commercial fan translation**. It is not affiliated with or endorsed by Konami, the publishers of the featured manga series, or any other original rights holder. The game, characters, music, and trademarks belong to their respective owners.

**The patch is free. It must not be sold or placed behind a paywall. If you paid for it, you were scammed; the project does not authorize anyone to charge for this patch.**

No game copies or BIOS files are distributed. You must provide your own original game dump.

---

Thank you for playing White Comic in English or Spanish!
