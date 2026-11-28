<h2 align="center">CoD Keygen</h2>

<p align="center">How the CD keys of the first five PC Call of Duty games are validated, and a single-file page that generates them.</p>

<p align="center"><sub>Unofficial, community-made tool. Not affiliated with, endorsed by, or associated with Activision, Infinity Ward, Gray Matter Interactive or Treyarch. Call of Duty is a trademark of Activision Publishing, Inc.</sub></p>

---

## 1. What is this?

`index.html` is a self-contained page (no external files, no network) that generates CD keys for these games. The rest of this document uses the short names.

| Game | Short name | Id | Versions |
| --- | --- | --- | --- |
| Call of Duty | CoD | `IW1` | 1.1, 1.2, 1.3, 1.4, 1.5 |
| Call of Duty: United Offensive | CoD: UO | `IW1E` | 1.41, 1.51 |
| Call of Duty 2 | CoD 2 | `IW2` | 1.0, 1.01, 1.2, 1.3 |
| Call of Duty 4: Modern Warfare | CoD 4: MW | `IW3` | 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7 |
| Call of Duty: World at War | CoD: WaW | `T4` | 1.0, 1.1 (1.0.1017), 1.2, 1.3, 1.4, 1.5, 1.6, 1.7 |

**Scope:** only the retail (CD/DVD) PC releases and their official patches. Steam and other digital releases were not analyzed.

Everything below comes from reverse engineering the game executables, the retail installers and the patch installers with [REA](https://github.com/morluto/rea) and Ghidra. No original source code was used.

## 2. Contents

- [3. Key format](#3-key-format) — all games
- [4. The checksum (CRC-16/ARC)](#4-the-checksum-crc-16arc) — all games
- [5. The alphabets](#5-the-alphabets) — one per game
- [6. Who checks what](#6-who-checks-what) — summary per game
- [7. Per-game details](#7-per-game-details)
- [8. Known quirks](#8-known-quirks)
- [9. How to use the page](#9-how-to-use-the-page)
- [10. Disclaimer](#10-disclaimer)

## 3. Key format

*Applies to all games.*

```
XXXX-XXXX-XXXX-XXXX-CCCC
└──────── body ───────┘ └ checksum
```

| Part | Length | Content |
| --- | --- | --- |
| Body | 16 | Symbols from the game's 16-symbol alphabet |
| Checksum | 4 | CRC-16 of the 16 body characters, in hexadecimal |

In short: **16 random symbols from the game's alphabet, followed by their CRC-16.**

The dashes are only for display. The games store the key as 20 characters plus a terminating `NUL` (21 bytes).

## 4. The checksum (CRC-16/ARC)

*Applies to all games.*

Every game uses **CRC-16/ARC**: reflected polynomial `0xA001`, initial value `0`, no final XOR, computed over the ASCII bytes of the 16 body characters.

The executables write it in an unusual but equivalent form. They XOR with `0x14002` *before* the shift, and `0x14002 >> 1 == 0xA001`:

```c
// CoD 1.1:     CoDMP.exe    @ 0x414260
// CoD: UO:     CoDUOMP.exe  @ 0x416770
// CoD 2 1.0:   CoD2MP_s.exe @ 0x4b09d0
// CoD 4: MW 1.0: iw3mp.exe  @ 0x471410
// CoD: WaW 1.0: CoDWaWmp.exe @ 0x55a4c0
unsigned crc = 0;
for (int i = 0; i < 16; i++) {
    crc ^= key[i];
    for (int bit = 0; bit < 8; bit++) {
        if (crc & 1) crc ^= 0x14002;
        crc >>= 1;
    }
}
sprintf(checksum, "%04x", crc);
```

The CoD 2 retail installer uses the textbook form:

```c
if (crc & 1) crc = (crc >> 1) ^ 0xA001; else crc >>= 1;
```

### 4.1 Worked example

Body `ELWWAP3W5L7WJEEU` (CoD 2):

| Step | CRC |
| --- | --- |
| start | `0x0000` |
| after `E` | `0xF3C1` |
| after `L` | `0x6533` |
| after `W` | `0xEB64` |
| … | … |
| after all 16 | `0x2E3E` |

Key: `ELWW-AP3W-5L7W-JEEU-2E3E`

## 5. The alphabets

Each game uses its own 16 symbols. A key made for one game is rejected wherever that game's alphabet is checked (see [6](#6-who-checks-what)).

| Game | Alphabet | Checked by | Where it was found |
| --- | --- | --- | --- |
| CoD | `2348DEGHKPSTUWXY` | Patch installers 1.3–1.5 | `validatekey.dll` (string at `0x10008044`), `switch` in `coddll_patch13.dll` |
| CoD: UO | `347BDGHJKNRTUWXZ` | Retail installer | `switch` in `coduo.dll` @ `0x10001540` |
| CoD 2 | `3567AEGHJLPQUWXZ` | Retail installer | `switch` in `ValidateCDKey` (InstallScript of `COD2.msi`) |
| CoD 4: MW | `248DEGJLMPQSTUWY` | Nothing | Not in any file; these are the 16 symbols of retail keys |
| CoD: WaW | `12578CDEHLMPTUWX` | Game executable | `CoDWaWmp.exe` @ `0x55a4c0` (1.0) |

Only `U` and `W` appear in all five. None of them use `0`, `I` or `O`; only CoD: WaW uses `1`.

## 6. Who checks what

| | CoD | CoD: UO | CoD 2 | CoD 4: MW | CoD: WaW |
| --- | --- | --- | --- | --- | --- |
| Installer that asks for the key (checks alphabet + CRC) | Patches 1.3–1.5 | Retail | Retail | none (typed in the game) | none (typed in the game) |
| Game checks CRC | yes | yes | yes | yes | yes |
| Game checks alphabet | no | no | no | no | **yes** |
| Online check | `codauthorize.activision.com` | `coduoauthorize.activision.com` | `cod2master.activision.com:20700` | `cod4master.activision.com:20800` | Demonware |

- Every game compares the 4 checksum characters case-insensitively (`Q_stricmpn`).
- Only the multiplayer executables were checked. The single-player executables of CoD, CoD: UO and CoD 2 do not validate the key. Those of CoD 4: MW (`iw3sp.exe`) and CoD: WaW (`CoDWaW.exe`) are encrypted with SafeDisc and could not be read.
- The online servers are the only check that could tell a generated key from a retail one. They could not be tested.

## 7. Per-game details

<details>
<summary><b>7.1 CoD (IW1)</b></summary>

| Version | Where the key is stored |
| --- | --- |
| 1.1, 1.2 | `main\codkey` file |
| 1.3, 1.4, 1.5 | `HKLM\SOFTWARE\Activision\Call of Duty`, value `codkey` (21 bytes) |

- The CRC routine is byte for byte the same in `CoDMP.exe` 1.1 to 1.5 (`0x414260` in 1.1).
- The game uppercases the key when it saves it (`0x436bc0` in 1.1).
- Online: `getKeyAuthorize` with the 16 body characters, to `codauthorize.activision.com`.
- Patch installers:
  - **1.3 and 1.4**: `coddll_patch13.dll!CheckCDKey`. Checks length, alphabet and CRC, but formats the CRC with `"%x"` (see [8.1](#81-the-x-bug-in-the-cod-13--14-patch-installers)).
  - **1.5**: `validatekey.dll!CheckKey`. Strips dashes, uppercases, then checks length, alphabet and CRC (`"%4x"`, spaces turned into `'0'`).

</details>

<details>
<summary><b>7.2 CoD: UO (IW1E)</b></summary>

| Version | Where the key is stored |
| --- | --- |
| 1.41, 1.51 | `HKLM\SOFTWARE\Activision\Call of Duty United Offensive`, value `key` |

- `CoDUOMP.exe`: CRC @ `0x416770`, registry read @ `0x43a560`, write @ `0x43a6d0`.
- Online: `coduoauthorize.activision.com` (request built @ `0x4105d0`).
- Retail installer (InstallScript MSI):
  1. Asks for the CoD: UO key with `coduo.dll!GetCDKey`, a 5-box dialog. Its OK handler (`0x100017a0`) joins the boxes, runs the CRC (`0x100014e0`), formats it with `"%4x"`, turns spaces into `'0'`, uppercases it and compares it with the 4 typed characters.
  2. Checks the length and the CoD: UO alphabet (`0x10001540`).
  3. **Also checks the CoD key** already in the registry (`Call of Duty\codkey`) with `validatekey.dll!CheckKey` and the CoD alphabet, and requires CoD 1.4.
- The InstallScript is obfuscated with `p = ror2(c ^ 0xF1) - (i % 0x47)`.

</details>

<details>
<summary><b>7.3 CoD 2 (IW2)</b></summary>

| Version | `CoD2MP_s.exe` build | CRC routine | Where the key is stored |
| --- | --- | --- | --- |
| 1.0 (DVD) | 9 Oct 2005 | `0x4b09d0` | `HKLM\SOFTWARE\Activision\Call of Duty 2`, value `codkey` (21 bytes) |
| 1.01 | 16 Dec 2005 | `0x4b1160` | same |
| 1.2 | 30 Mar 2006 | `0x4b3ae0` | same |
| 1.3 | 1 May 2006 | `0x4b3b20` | same |

- The CRC routine is byte for byte the same in every version.
- The game calls it when it loads the key from the registry, when the key is typed in the `verifyCDKey` menu (fields `cdkey1` to `cdkey5`), when it saves it, and before connecting (`EXE_ERR_INVALID_CD_KEY`).
- Online: `getKeyAuthorize %i %s` to `cod2master.activision.com:20700`. Version 1.3 also sends the PunkBuster GUID (`getKeyAuthorize %i %s PB %s`).
- Retail installer: the check is written in InstallScript (`CDKeyCheck`, `GetCRC`, `ValidateCDKey`, `VerifyCDKey`). It requires 20 characters, the CoD 2 alphabet in the first 16, and the CRC (`"%4x"`, spaces turned into `'0'`).
- Patches 1.01, 1.2 and 1.3 do not check the key.

</details>

<details>
<summary><b>7.4 CoD 4: MW (IW3)</b></summary>

| Version | `iw3mp.exe` build | CRC routine | Where the key is stored |
| --- | --- | --- | --- |
| 1.0 (DVD) | 3 Oct 2007 | `0x471410` | `HKLM\SOFTWARE\Activision\Call of Duty 4`, value `codkey` (21 bytes) |
| 1.1 | 14 Nov 2007 | `0x46c940` | same |
| 1.2 | 15 Nov 2007 | `0x471250` | same |
| 1.3 | 28 Nov 2007 | `0x4712e0` | same |
| 1.4 | 18 Dec 2007 | `0x470ff0` | same |
| 1.5 (multiplayer only) | 23 Jan 2008 | `0x4713f0` | same |
| 1.6 | 9 May 2008 | `0x471310` | same |
| 1.7 | 19 Jun 2008 | `0x4712e0` | same |

- Same check as CoD 2. The CRC routine is byte for byte the same in every version, and every version calls it from the same 5 places:
  - when it loads the key from the registry;
  - when it saves it;
  - from the `verifyCDKey` menu script, which joins `cdkey1` to `cdkey4` and the checksum field `cdkey5` (no character filter);
  - before connecting to a non-LAN server (`EXE_ERR_INVALID_CD_KEY`);
  - before asking the master server to authorize the key (`0x469a60` in 1.0).
- Online: `getKeyAuthorize %i %s PB %s` to `cod4master.activision.com:20800`. It sends the "Allow anonymous log in" setting, the key (letters and digits only) and the PunkBuster GUID.
- Retail installer (`CoD4MW.msi`): no key dialog, no custom action and no InstallScript that mentions the key. The key is typed in the game the first time multiplayer starts.
- Patches 1.1 to 1.7 do not check the key. Patch 1.5 updates 1.4 (multiplayer only), and patch 1.7 updates 1.6.
- **The alphabet is not checked anywhere.** Any 16 characters followed by their CRC pass. The page uses the symbols of retail keys so that the keys look real.

</details>

<details>
<summary><b>7.5 CoD: WaW (T4)</b></summary>

| Version | `CoDWaWmp.exe` build | File version | Key routine | Where the key is stored |
| --- | --- | --- | --- | --- |
| 1.0 (DVD) | 11 Oct 2008 | 1.0.0.1 | `0x55a4c0` | `HKLM\SOFTWARE\Activision\Call of Duty WAW`, value `codkey` (21 bytes) |
| 1.1 (released as 1.0.1017) | 9 Nov 2008 | 1.0.0.1 | `0x55bda0` / `0x55bd20` | same |
| 1.2 | 31 Jan 2009 | 1.2.1054.0 | `0x55de30` / `0x55d920` | same |
| 1.3 | 19 Feb 2009 | 1.3.1080.0 | `0x55ee90` / `0x55ec80` | same |
| 1.4 | 8 Apr 2009 | 1.4.1144.0 | `0x560690` | same |
| 1.5 | 6 Jul 2009 | 1.5.1220.0 | `0x563210` | same |
| 1.6 | 2 Sep 2009 | 1.6.0.0 | `0x563c30` | same |
| 1.7 | 29 Oct 2009 | 1.7.0.0 | `0x563980` | same |

The 1.1, 1.2 and 1.3 patches ship two builds of each executable, hence two addresses. The routine is the same in all 11 builds.

This is the first game that checks the alphabet in the executable:

```c
// CoDWaWmp.exe 1.0 @ 0x55a4c0
int CheckKey(const char *key, const char *checksum) {
    char alphabet[16] = "12578CDEHLMPTUWX";            // built byte by byte on the stack
    for (int i = 0; i < 16; i++)
        if (!memchr(alphabet, toupper(key[i]), 16)) return 0;
    unsigned crc = 0;                                  // same CRC as section 4,
    for (int i = 0; i < 16; i++) {                     // over the characters as typed
        crc ^= key[i];
        for (int bit = 0; bit < 8; bit++) { if (crc & 1) crc ^= 0x14002; crc >>= 1; }
    }
    char buf[8]; sprintf(buf, "%04x", crc);
    return !checksum || Q_stricmpn(checksum, buf, 4) == 0;
}
```

- The alphabet check uppercases each character, but the CRC does not. A lowercase body passes the alphabet check and then (almost always) fails the CRC, so the body must be typed in uppercase.
- Callers (1.0): registry load (`0x55a630`), registry save (`0x55a910`), the `verifyCDKey` menu script (`0x58bf50`) and connecting to a non-LAN server (`0x4977e0`, `EXE_ERR_INVALID_CD_KEY`).
- Online: Demonware (`bdAuthService`, `cod5-pc.lsg.mmp3.demonware.net`) replaces `getKeyAuthorize`. The Collector's Edition bonus comes from the Demonware reply (license type 10), not from the key.
- Retail installer (`CoDWaW.msi`): like CoD 4: MW, no key dialog and nothing that mentions the key.
- Patches 1.1 to 1.7 do not check the key. Patches 1.3 to 1.7 update a previous patch (1.2→1.3, 1.2→1.4, 1.4→1.5, 1.5→1.6, 1.6→1.7).

</details>

## 8. Known quirks

### 8.1 The `%x` bug in the CoD 1.3 / 1.4 patch installers

*Applies to CoD only.*

`coddll_patch13.dll` formats the CRC with `"%x"` instead of `"%04x"`. When the CRC is below `0x1000` it produces only 3 digits, and the 4-character comparison always fails.

Example: body `2X3X3TDH2PEPEP2D` has CRC `0x0C78`. The game and the 1.5 installer accept `…-0C78`, but the 1.3 and 1.4 installers compare against `c78` and reject it.

This affects 1 in 16 keys. The page skips them for CoD, so every CoD key it makes works with every installer.

### 8.2 Uppercase conversion that never runs

*Applies to the CoD: UO and CoD 2 retail installers.*

Both installers try to uppercase the key with a condition that is never true:

```c
if (c >= 'a' && c <= 'A') c -= 0x20;   // should be c <= 'z'
```

So the key must be typed in uppercase. The page always generates uppercase keys.

## 9. How to use the page

Open `index.html` in any browser, pick the game and version, and press **Generate**.

- **Copy** puts the key on the clipboard with dashes.
- Changing the game clears the key, because each game uses its own alphabet. Changing the version keeps it, because every version of a game accepts the same keys.
- The selection is kept in the URL, so links can be shared:

  ```
  index.html?game=IW2&version=1.3
  ```

- The icon above the title is the one in each game's executables, embedded as a base64 PNG.

The generator, reduced to its core:

```js
function generateKey(alphabet, minCrc) {
  const bytes = new Uint8Array(16);
  let body, crc;
  do {
    crypto.getRandomValues(bytes);
    body = Array.from(bytes, b => alphabet[b & 15]).join(''); // 16 symbols, no bias
    crc = crc16(body);
  } while (crc < minCrc);                                     // 0x1000 for CoD (see 8.1), 0 otherwise
  return (body + crc.toString(16).toUpperCase().padStart(4, '0')).match(/.{4}/g).join('-');
}
```

## 10. Disclaimer

Unofficial, community-made tool. Not affiliated with, endorsed by, or associated with Activision, Infinity Ward, Gray Matter Interactive or Treyarch. Call of Duty is a trademark of Activision Publishing, Inc.

This project documents how the keys of 2003–2009 games are checked, for preservation and educational purposes. Buy the games if you want to play them.
