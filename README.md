<p align="center">
  <img src="https://img.shields.io/badge/Game-Nimpo%20v2.0.0-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Engine-Unreal%20Engine%204.27-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Framework-UE4SS-green?style=for-the-badge" />
</p>

# Nindo Mod Suite

A comprehensive modding framework for **Nindo v2.0.0** that adds persistent character saves, combat mechanics, stat progression, and appearance customization to a Naruto-inspired multiplayer game.

---

## Downloads

Head to the **[Releases](../../releases)** page to download the latest version.

| Package | Description |
|---------|-------------|
| `nindo-client-vX.X.X.zip` | **Player install** — drop into your game folder and connect to a modded server |
| `nindo-server-vX.X.X.zip` | **Server/Host install** — full server setup for hosting a modded listen server |

---

## Features

### Save System
- Full character persistence across sessions — jutsu, mastery, passives, inventory, currency, missions
- Appearance save/load — skin color, clothing, hair, eyes, face features
- Hotbar slot assignments preserved via C++ memory reader
- Location save — spawn where you left off
- Active mission persistence — rejoin with your mission still in progress
- Multi-slot save system (5 slots) with auto-save every 30s
- Loss protection for jutsu, mastery, and passives

### Combat System
- **Bleed mechanic** — sword and thrown weapon hits proc bleed (5-17% chance based on Kenjutsu mastery)
- **C++ performance** — hit detection, proc rolls, HP drain, and regen suppression all in native C++
- **Uchiha Sharingan** — per-tomoe passive bonus, read windows (parry reward), punish windows (casting detection)
- **Enhanced bleed** — 2.5% MaxHP/tick on parry/punish hits

### Stat Progression
- Mastery-based stat bonuses: Body -> HP, Ninjutsu -> Chakra, Movement -> Stamina
- Rank progression: Academy -> Genin -> Chunin -> Jonin
- Uzumaki passive: HP/Chakra ceiling bonus + chakra siphon on damage
- Hyuga passive: tenketsu stagnation (chakra blocking) + disruption (charge drain)
- **All stats enforced in C++** for every connected player — no lag, no polling

### Appearance System
- Clothing skin color sync via server-authoritative MC calls
- Eye materials broadcast for all players
- Face skin via replicated properties
- Full wardrobe save/restore with correct skin tones

---

## Installation

### Client (Player)
1. Download `nindo-client-vX.X.X.zip` from [Releases](../../releases)
2. Extract and replace your game folder
3. Launch the game and connect to the server

### Server (Host)
1. Download `nindo-server-vX.X.X.zip` from [Releases](../../releases)
2. Extract to your server game directory
3. Run `nindo_server.py` (Python 3.x required)
4. Launch the game and start a listen server

---

## Architecture

```
Client                              Server
------                              ------
NindoUnifiedSaveMod (Lua)           hostsavemod (Lua)
  Save/load JSON                      Apply saves authoritatively
  Appearance loading                  Clothing MC + skin materials
  Hotbar restore                      Teleport (location restore)
  Fade/movement lock                  Jutsu mastery (per-ID RPC)
                                      Active mission restore

MechanicsPlus (Lua)                 MechanicsPlus (Lua)
  Mastery config writer               Mastery config writer

NindoCppLogic (C++ DLL)             MechanicsPlusCpp (C++ DLL)
  ProcessEvent hook                   ProcessEvent hook
  Hit detection + bleed               Hit detection + bleed
  Regen suppression                   Regen suppression
  Hotbar memory reader                Stat enforcement (all players)
                                      Charge/stamina monitors
                                      Clan passives (Uzumaki/Hyuga)

                                    ProgressionPlus (Lua)
                                      Multi-pawn config writer
                                      Rank progression + Ryo
                                      Clan detection
```

---

## Support

For issues or questions, contact the server host or open an issue on this repository.

---

<p align="center">
  <sub>Built with Lua + C++ on UE4SS</sub>
</p>
