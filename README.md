# AtlasTCG

AtlasTCG is a tactical card and dice game for two players. Deploy chess-inspired pieces on a 5×5 board, spend dice to move or cast spells, and defeat your opponent’s King.

![AtlasTCG main menu](screenshots/menu.jpg)

## How to play

Download the ZIP for your platform, extract it, and launch AtlasTCG. On Windows, run `AtlasTCG.exe`. [GitHub releases](https://github.com/DeltaDevs1/AtlasTCG/releases)

- **Online.** Open the Play menu. One player hosts a match and shares the room code. The other chooses Join and enters the code.
- **Two instances on one PC.** In the first instance, choose Host Locally. In the second, choose Join and enter the address shown in the lobby, such as `127.0.0.1:7777`. Leave the field blank if the host uses the default port.
- **In the lobby.** Both players choose a deck and select Ready.

![Local lobby with deck selection](screenshots/lobby.jpg)

## The match

Each player starts with an army in reserve, a spell deck, and five dice. During preparation, you can discard a spell to adjust a die or spend a die to draw an extra card. Once both players are ready, they alternate actions: deploy a piece, move, cast a spell, or pass. Moving into an occupied enemy square can start a fight. Two consecutive passes end the action phase and trigger end-of-turn resolution.

The six factions are **Lingra**, **ZaerVassel**, **Kyklora**, **Paistots**, **Xiphos**, and **Nakashi**. When every die spent to deploy a piece matches its faction, the matching payment can trigger its deployment ability.

![Local match between Lingra and Xiphos with a Hoplite and a Paladin on the board](screenshots/partita.jpg)

### In-game card previews

These screenshots come from a local match in Windows alpha 0.5.0. The build displays its interface and card text in Italian.

| Card | Preview |
|---|---|
| **Hoplite** · Lingra piece | [Cost, stats, and legal movement squares](screenshots/carta-oplita.jpg) |
| **Paladin** · Xiphos piece | [Stats and the Aura tooltip](screenshots/carta-paladino.jpg) |
| **Reposition** · Spell | [Hand preview and spell effect](screenshots/carta-riposizionare.jpg) |

[Second-turn preparation showing the hand, reserves, and dice](screenshots/preparazione.jpg)

## Open the Unity project

1. In Unity Hub, open the repository root containing `Assets`, `Packages`, and `ProjectSettings`.
2. Use **Unity 6000.3.10f1** and wait for the project and packages to import.
3. Open `Assets/Scenes/MainMenuScene.unity`. To test a match, connect a second process running a standalone build or a separate instance.

The project uses Netcode for GameObjects, Unity Transport, and Relay for multiplayer, URP for rendering, and SQLite for the card catalog and local decks. The build includes `MainMenuScene` and `GameScene`.

## Documentation

The linked project documentation is in Italian.

- [PC player guide](Docs/Giocare/ManualePC.md) and [quick controls](Docs/Giocare/ComandiRapidi.md)
- [Rulebook](Docs/GameDesign/Regolamento.md) and [differences between the rules and the current build](Docs/GameDesign/DifferenzeEChiarimenti.md)
- [Architecture](Docs/Tecnica/Architettura.md) and [networking](Docs/Tecnica/Networking.md)
- [Setup and builds](Docs/Sviluppo/AvvioEBuild.md) and [verification](Docs/Sviluppo/Verifiche.md)

