# Kenshi Ultimate Overhaul: Standalone

C# source of **KUO Standalone 1.2.1**, the edition of Kenshi Ultimate Overhaul for the base game (no other mod needed). This is the code part that runs on [MeitouClient](https://github.com/VlcekM/MeitouClient): the wars, careers, the Chronicle and My Faction. Install the Workshop release for the complete playable mod, including its world data, the Lookalikes' bodies and the player faction records.

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3852999173) · [Kenshi Ultimate Overhaul (the UWE edition)](https://github.com/Xillcy2/Kenshi-Ultimate-Overhaul)

## Requirements

- MeitouClient **0.33.0 or newer** (code-mod API 10). On an older Meitou the game refuses the code part with "built for code-mod API 10".
- Use KUO Standalone **or** Kenshi Ultimate Overhaul, not both. With both enabled only the first one's code runs, and the game tells you to remove one.

## What is here

| Folder | Assembly | What it does |
|---|---|---|
| `KuoCode/Standalone` | `KuoStandalone.dll` | The entry point (`KuoStandalone.KuoStandaloneMod`): starts the parts below and loads the Standalone player faction data |
| `KuoLivingWorld` | `KuoLivingWorld.dll` | The living world: town fates, raids, wars, careers, allies, the Chronicle |
| `KuoLookalikes` | `KuoLookalikes.dll` | The Lookalikes |
| `KuoRaces` | `KuoRaces.dll` | Gesture events that KuoLivingWorld calls (the race layer is not started in this edition) |
| `KuoMyFactionIntegration/mod/src` | compiled into `KuoStandalone.dll` | My Faction: the player's own power |

`KuoCode/Standalone/obj/MyFactionTowns.g.cs` is generated from the edition's world data; it is included so the code builds as released.

## Building

Build with the .NET 11 SDK against the Meitou 0.33.0 game folder (the folder holding `MeitouClient.dll`):

    dotnet build KuoCode/Standalone/KuoStandalone.csproj -c Release -p:GameDir=<path to Meitou 0.33.0>

The game's own DLLs are referenced, never shipped.

## Credits

The overhaul's systems are original work; their design was informed by studying Universal Wasteland Expansion (TreadLightly77), Kenshi Kaizo (Seth), Kaizo Expanded (Daklen), Kenshi: Genesis, Reactive World (Shidan), Living World (Mad Scientist), General Modifications (Seelenschwarz), Realpolitik (prd), Take Over the World (Lawh), Fall of Empires (crunk aint dead), Hives Expanded, Cannibals Expanded and Shrieking Bandits Expanded (Microwaved Roe / Circumsoldier) and Dynamic Wasteland (deimoos); none of their files are included. The My Faction integration is adapted from the contributed KuoMyFaction 0.5.1 source and is included with permission. MeitouClient is by VlcekM and its contributors. Kenshi and its assets belong to Lo-Fi Games.
