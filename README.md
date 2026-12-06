# Lumina Launcher

**Lumina Launcher** is a small, private desktop launcher for *Lumina*, a modded Minecraft: Java Edition server (Fabric, Cobblemon) that a group of friends plays together.

It exists so that players don't have to install Java, a mod loader and dozens of mods by hand. The launcher keeps everyone's game files identical to the server's and starts the game with one button.

> Lumina Launcher is a fan project. It is **not** affiliated with, endorsed by, or associated with Mojang Studios or Microsoft.

---

## What it does

- **Microsoft sign-in.** Players sign in with their own Microsoft account to prove they own Minecraft: Java Edition.
- **Game installation.** It downloads the official Minecraft 1.21.1 client, the Fabric loader and Mojang's Java runtime from their official sources.
- **Mod sync.** It compares the player's files with the server's file list and downloads only what changed. Mods come from Modrinth or from the Lumina server.
- **One-click play.** It launches the game and connects straight to the Lumina server.
- **Server status, patch notes and settings.** It shows server status and patch notes. Settings cover memory, optional mods and safe mode.

## How Microsoft sign-in is used

The launcher uses the **OAuth 2.0 device code flow** with the Microsoft identity platform (personal Microsoft accounts only).

| Step | Endpoint | Purpose |
|---|---|---|
| 1 | `login.microsoftonline.com/consumers` | User enters a code in their browser and signs in to Microsoft. Scopes: `XboxLive.signin offline_access` |
| 2 | `user.auth.xboxlive.com` / `xsts.auth.xboxlive.com` | Exchange for Xbox Live / XSTS tokens |
| 3 | `api.minecraftservices.com/authentication/login_with_xbox` | Obtain a Minecraft access token |
| 4 | `api.minecraftservices.com/minecraft/profile` | Read the player's Minecraft name, UUID and skin |

The resulting access token is passed only to the Minecraft game client, the same way the official launcher does.

## Privacy and data handling

- The launcher **never sees the user's password**. Sign-in happens on Microsoft's own web page.
- Tokens are stored **only on the player's own computer**, encrypted with Windows Data Protection (DPAPI) for the current Windows user.
- The launcher sends tokens only to Microsoft, Xbox Live and Minecraft services. It has **no telemetry, no analytics and no third-party data sharing.**
- Signing out deletes the stored account data.
- There is no payment, store or monetisation of any kind.

## Who can use it

Lumina is a **private, invite-only server** for a small group of friends. The launcher is shared directly with those players and is not offered to the public.

## Technology

- .NET 8 (Windows), WebView2 user interface
- [CmlLib.Core](https://github.com/CmlLib/CmlLib.Core) to install and launch Minecraft
- Fabric loader, mods from [Modrinth](https://modrinth.com)

## Contact

Questions or problems: please open an issue in this repository.
