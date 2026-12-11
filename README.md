# Roland – The Black Silence (v3)

A Roland mod for Limbus Company (Lethe), built around Library of Ruina's mechanics.
Mod de Roland para Limbus Company (Lethe), basado en las mecánicas de Library of Ruina. **[Español más abajo](#español)**

> *Limbus Company's Roland, Library of Ruina's mechanics, Lobotomy Corporation's Sephirot. Three games, one Black Silence.*

**[⬇ Download / Descargar](../../releases/latest)** · **[▶ Gameplay: Roland SOLOS every Nursefather & Apprentice](https://youtu.be/XiPqWFwdHng)** · **[Lethe](https://lethelc.site/)**

---

## English

### What's inside
- **Emotion Levels (1–5)** like in Library of Ruina: Roland earns SP in combat and, at every level, chooses an Emotion Card from an in-game panel.
- **The Guests:** the enemy side levels up too and gets cards of its own.
- **Sephirot abilities**, **Furioso** with the 9 Black Silence weapons and **Corona Lucis** at Emotion Level 5.
- Voice lines and sounds from Library of Ruina.
- Two modes, two languages (English / Spanish) and two models (Library of Ruina / MVsir).

### Which file do I download?
Download **only one** from the [latest release](../../releases/latest):

| Mode · Language | Library of Ruina model | MVsir model |
|---|---|---|
| Balanced · English | `Roland_v3_Balanced_English_LoRModel.7z` | `Roland_v3_Balanced_English_MVsirModel.7z` |
| Balanced · Spanish | `Roland_v3_Balanced_Spanish_LoRModel.7z` | `Roland_v3_Balanced_Spanish_MVsirModel.7z` |
| OP · English | `Roland_v3_OP_English_LoRModel.7z` | `Roland_v3_OP_English_MVsirModel.7z` |
| OP · Spanish | `Roland_v3_OP_Spanish_LoRModel.7z` | `Roland_v3_OP_Spanish_MVsirModel.7z` |

- **Balanced:** made to be played with a team. Roland needs his allies.
- **OP:** made to play Roland on his own.
- **MVsir model:** Roland's models and animations from MVsir's mod (art by zhu-mo_hardcore). Only the visuals change, the gameplay is the same.

### How to install (2 minutes, do it in order)
0. **You need:** Limbus Company with **[Lethe](https://lethelc.site/)** already working, and **ModularSkillScripts**.
1. **Extract** the `.7z` (Windows 11 opens it on its own; on Windows 10 use 7-Zip or WinRAR).
2. **Open your game folder:** the one with `LimbusCompany.exe` and `BepInEx`.
3. **Delete every old Roland:** in `BepInEx\plugins\Lethe\mods`, delete all folders that start with `!Roland` (renaming them is not enough).
4. **Copy the Roland folder** `!Roland - The Black Silence (...)` straight into `BepInEx\plugins\Lethe\mods`.
   - ✅ `...\mods\!Roland - The Black Silence (balanced)\custom_limbus_data`
   - ❌ `...\mods\Roland_v3_...\!Roland - The Black Silence (balanced)\...` (folder inside a folder)
5. **Copy `RolandCardPicker.dll`** into `BepInEx\plugins` (**not** into `mods`). Replace the old one if asked.
6. **Play.** In battle, Roland shows an Emotion bar and lets you pick Emotion Cards. If not, check step 5.

**MVsir versions only:** if you also have the `roland_EN` mod, delete `BRoland.bundle` and `BRolandGun.bundle` from the Roland folder's `custom_appearance`.

> ⚠️ **Never** install Balanced and OP together: only **one** `!Roland` folder in `mods`. Never put the `.dll` inside `mods`.

Every download includes this guide step by step: `READ ME FIRST - How to install.txt`.

### Found a bug?
Tell me in the mod's thread on the Lethe Discord: what happened, a screenshot if you can, and your `BepInEx\LogOutput.log` (grab it before opening the game again).

### Credits
- **Mod:** Deluxe
- **Models, sprites and animations of the MVsir versions:** original "Roland" mod by MVsir, art by zhu-mo_hardcore, used with permission (thanks to Mo_Jun)
- **Library of Ruina assets, voices and sounds:** Project Moon
- **Testing:** pedrobrpower
- **Idea for the Spanish version:** Max

---

## Español

### Qué trae
- **Niveles de Emoción (1–5)** como en Library of Ruina: Roland gana SP peleando y, en cada nivel, elige una Carta de Emoción desde un panel en pantalla.
- **Los Invitados:** el bando enemigo también sube de nivel y tiene sus propias cartas.
- **Habilidades de las Sephirot**, el **Furioso** con las 9 armas del Silencio Negro y **Corona Lucis** en el Nivel de Emoción 5.
- Frases y sonidos de Library of Ruina.
- Dos modos, dos idiomas (inglés / español) y dos modelos (Library of Ruina / MVsir).

### ¿Qué archivo bajo?
Bajá **uno solo** del [último release](../../releases/latest):

| Modo · Idioma | Modelo de Library of Ruina | Modelo de MVsir |
|---|---|---|
| Balanceada · Inglés | `Roland_v3_Balanced_English_LoRModel.7z` | `Roland_v3_Balanced_English_MVsirModel.7z` |
| Balanceada · Español | `Roland_v3_Balanced_Spanish_LoRModel.7z` | `Roland_v3_Balanced_Spanish_MVsirModel.7z` |
| OP · Inglés | `Roland_v3_OP_English_LoRModel.7z` | `Roland_v3_OP_English_MVsirModel.7z` |
| OP · Español | `Roland_v3_OP_Spanish_LoRModel.7z` | `Roland_v3_OP_Spanish_MVsirModel.7z` |

- **Balanceada:** pensada para jugar en equipo. Roland necesita a sus aliados.
- **OP:** pensada para jugar a Roland solo.
- **Modelo de MVsir:** los modelos y animaciones de Roland del mod de MVsir (arte de zhu-mo_hardcore). Solo cambia lo visual, el juego es el mismo.

### Cómo instalarlo (2 minutos, en orden)
0. **Necesitás:** Limbus Company con **[Lethe](https://lethelc.site/)** ya funcionando, y **ModularSkillScripts**.
1. **Descomprimí** el `.7z` (Windows 11 lo abre solo; en Windows 10 usá 7-Zip o WinRAR).
2. **Abrí la carpeta del juego:** la que tiene `LimbusCompany.exe` y `BepInEx`.
3. **Borrá todo Roland viejo:** en `BepInEx\plugins\Lethe\mods`, borrá todas las carpetas que empiecen con `!Roland` (cambiarles el nombre no alcanza).
4. **Copiá la carpeta de Roland** `!Roland - The Black Silence (...)` directo adentro de `BepInEx\plugins\Lethe\mods`.
   - ✅ `...\mods\!Roland - The Black Silence (balanced)\custom_limbus_data`
   - ❌ `...\mods\Roland_v3_...\!Roland - The Black Silence (balanced)\...` (carpeta adentro de otra carpeta)
5. **Copiá `RolandCardPicker.dll`** en `BepInEx\plugins` (**no** en `mods`). Si pregunta, reemplazá el viejo.
6. **A jugar.** En la pelea, Roland muestra una barra de Emoción y te deja elegir Cartas de Emoción. Si no, revisá el paso 5.

**Solo versiones MVsir:** si además tenés el mod `roland_EN`, borrá `BRoland.bundle` y `BRolandGun.bundle` de la carpeta `custom_appearance` de Roland.

> ⚠️ **Nunca** instales la Balanceada y la OP juntas: **una sola** carpeta `!Roland` en `mods`. Nunca pongas el `.dll` adentro de `mods`.

Cada descarga trae esta guía paso a paso: `LEEME PRIMERO - Cómo instalar.txt`.

### ¿Encontraste un bug?
Avisame en el hilo del mod en el Discord de Lethe: qué pasó, una captura si podés y tu `BepInEx\LogOutput.log` (copialo antes de volver a abrir el juego).

### Créditos
- **Mod:** Deluxe
- **Modelos, sprites y animaciones de las versiones MVsir:** mod original "Roland" de MVsir, arte de zhu-mo_hardcore, usados con permiso (gracias a Mo_Jun)
- **Assets, voces y sonidos de Library of Ruina:** Project Moon
- **Testeo:** pedrobrpower
- **Idea de la versión en español:** Max
