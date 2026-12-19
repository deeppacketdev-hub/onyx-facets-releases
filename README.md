<div align="center">

<img src="images/icon_128.png" width="128" alt="Onyx Facets" />

# Onyx Facets

**Hats, wings, capes, tails and full outfits for Onyx Launcher players, seen in game.**

<p>
  <a href="https://github.com/deeppacketdev-hub/onyx-facets-releases/releases/latest"><img src="https://img.shields.io/github/v/release/deeppacketdev-hub/onyx-facets-releases?style=for-the-badge&label=Latest&color=5865F2" alt="Latest release" /></a>
  <img src="https://img.shields.io/badge/Minecraft-1.20%20to%2026.4-62B47A?style=for-the-badge" alt="Minecraft 1.20 to 26.4" />
  <img src="https://img.shields.io/badge/Fabric-client%20only-DBD0B4?style=for-the-badge" alt="Fabric, client only" />
</p>

<h3>
  <a href="https://github.com/deeppacketdev-hub/onyx-launcher/releases/latest">⬇️ Get Onyx Launcher</a>
  &nbsp;·&nbsp;
  <a href="https://onyxlauncher.xyz">🌐 Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/deeppacketdev-hub/onyx-facets-releases/issues">🐞 Report a bug</a>
</h3>

<br />

<img src="images/hero.webp" width="880" alt="Onyx Facets sets: Knight, Little Dragon, Pirate, Golden Seraph, Maid, Lord of Flames, Astronaut" />

</div>

<br />

<table>
  <tr>
    <td align="center" width="25%">👀<br /><b>Seen by others</b><br /><sub>Every Onyx player around you sees what you wear</sub></td>
    <td align="center" width="25%">🪄<br /><b>Installed for you</b><br /><sub>Onyx puts the right version into your Fabric instances</sub></td>
    <td align="center" width="25%">✨<br /><b>Animated and glowing</b><br /><sub>Flames, lightning and wings that move</sub></td>
    <td align="center" width="25%">🪶<br /><b>Light and client only</b><br /><sub>No Fabric API, nothing to install on servers</sub></td>
  </tr>
</table>

---

> [!IMPORTANT]
> **You don't need to download anything here.** Onyx Launcher installs Onyx Facets into your Fabric instances and keeps it up to date. Pick your look in the **Wardrobe** and play. This repository only hosts the files the launcher downloads.

## 👕 Wardrobe

Choose accessories in the launcher's Wardrobe, on a live 3D character. Every change saves right away and shows up in game the next time other players load you.

- **200+ accessories** in every slot: hats, ears and horns, face items, clothing, wings and backpacks, weapons on the back, capes and tails.
- **30+ full sets** that you put on in one click: Golden Seraph, Little Dragon, Knight, Pirate, Ninja, Neon, Viking, Astronaut, Angel, Demon, Maid, Hot Dog, professions and more.
- **Badges** next to your name in game and in the player list (Tab).
- **Your skin for everyone:** players with offline accounts can show their Onyx skin to other Onyx players.

<p align="center"><img src="images/sets.webp" width="880" alt="Sets: Neon, Ninja, Viking, Little Dragon, Angel, Demon, Hot Dog, Maid" /></p>

## 🎨 One item, many colors

Many items come in several colors. Switch them right on the Wardrobe stage: dragons in forest, fire, ice, shadow, amber and pink, camouflage for every terrain, and uniforms in three colors.

<p align="center"><img src="images/colors.webp" width="880" alt="Little Dragon in six colors" /></p>

---

## 🧩 Supported versions

Onyx Facets is a **Fabric** mod for the **client**. Onyx picks the jar that matches your instance; a version without a jar simply plays without accessories.

| Minecraft | Fabric Loader | Java |
|---|---|---|
| 26.4, 26.4.1 | 0.20.0 or newer | 25 |
| 26.3 | 0.19.3 or newer | 25 |
| 1.21.11 | 0.17.3 or newer | 21 |
| 1.21.9, 1.21.10 | 0.17.0 or newer | 21 |
| 1.21, 1.21.1 | 0.16.0 or newer | 21 |
| 1.20.2, 1.20.3, 1.20.4 | 0.15.0 or newer | 17 |
| 1.20, 1.20.1 | 0.15.0 or newer | 17 |

Onyx installs the right Java for you. NeoForge and Forge support is planned.

## 🔒 How it works

- **Started by the launcher.** Before each launch, Onyx writes a small settings file for the mod. Without it, for example in another launcher, the mod stays idle.
- **Public data only.** The mod asks the Onyx server which accessories the players around you wear, by their public player ID. It never sends or reads your account tokens.
- **Signed releases.** Every release has a `manifest.json` signed by the Onyx team. The launcher checks the signature and each jar's SHA-256 before installing it, and downloads jars only from the Onyx GitHub account.
- **You're in control.** Turn Onyx Facets off for the whole launcher or for one instance. If the game crashes because of the mod, Onyx turns it off for that instance.
- **Fair play.** Accessories are purely visual: no gameplay changes and nothing to install on servers.

## 📦 Release files

| File | What it is |
|---|---|
| `onyx-facets-fabric-<minecraft>-<version>.jar` | The mod for one group of Minecraft versions |
| `manifest.json` | Which jar fits which Minecraft version and Fabric Loader, with sizes and SHA-256 hashes |
| `manifest.json.sig` | The Ed25519 signature of `manifest.json` that the launcher checks |

Releases before 0.4.0 (0.1.0 and 0.3.0, for Minecraft 1.21.1 only) are in the [Onyx Launcher repository](https://github.com/deeppacketdev-hub/onyx-launcher/releases?q=facets-mod).

---

## 🛠️ Troubleshooting

- **I don't see accessories on a friend.** Both of you need Onyx Launcher with Onyx Facets on, in a supported Fabric instance. New looks show up the next time you meet in game.
- **Others don't see my look.** Check that your account is linked in the Wardrobe and that the mod is not turned off for this instance.
- **The game crashes.** Open the instance's Console in Onyx, use **Copy all**, and [open an issue](https://github.com/deeppacketdev-hub/onyx-facets-releases/issues/new?template=bug_report.yml) with the log.

Problems with the launcher itself go to the [Onyx Launcher issues](https://github.com/deeppacketdev-hub/onyx-launcher/issues).

---

<div align="center">
<sub>© 2026 the Deep Packet team · <a href="LICENSE">License</a> · Onyx Facets is not an official Minecraft product and is not affiliated with Mojang or Microsoft.</sub>
</div>
