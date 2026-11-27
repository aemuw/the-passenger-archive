# The Passenger Archive

![Godot](https://img.shields.io/badge/Godot-4.7-478CBF?logo=godotengine&logoColor=white)
![C%23](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![Renderer](https://img.shields.io/badge/Renderer-Mobile-222222)

A first-person PS1-style psychological horror anthology set on a train that never stops.

Each carriage holds a different story told through conversations, overheard fragments, and playable memories. Some carriages have an unwritten rule rooted in their story. The game never explains the rule; breaking it has consequences.

You are not a detective. You are a passenger.

**Tech stack:** Godot 4.7 .NET · C# · .NET 8 · Mobile renderer

## Features

- First-person exploration inside a train that moves only forward.
- Four prototype carriages with different story structures.
- Dialogue system with choices, flags, revealed information, and conditional effects.
- Overheard conversations that the player may interrupt.
- Playable memory scenes connected to the current carriage.
- Hidden rules whose violation triggers a scripted horror sequence.
- Checkpoints for carriages and memories.
- Menu, pause screen, settings, and scare-intensity option.
- PS1-inspired presentation with low-resolution rendering, vertex snapping, dithering, colour quantisation, grain, scanlines, and vignette.
- Separate visual language for reality and memories: warm yellow-green reality and cold blue memory scenes.

## Prototype Structure

| Carriage | Format | Current content |
|---|---|---|
| 1 | Fictional story | A conversation and a playable memory about Viktor’s journey home. |
| 2 | Story inspired by real cases | Two people talking, overheard dialogue, and an optional interruption. |
| 3 | Story inspired by real cases | Five contradictory voices and a choice involving a stranger in the dark. |
| 4 | Main character | Memories of boarding the train and reaching the empty terminus. |

The current prototype uses fictionalised stories. Documented cases and sourced real-world context are not implemented.

## Run Locally

1. Install the **Godot 4.7 .NET** build and the .NET 8 SDK.
2. Open `project.godot` in Godot.
3. Build the C# solution using the **Build** button.
4. Press **F5** to run the project.

If the editor uses a different Godot .NET version, update the first line of `the-passanger-archive.csproj` to match that version.

## Controls

| Key | Action |
|---|---|
| WASD / Arrow keys | Move |
| Mouse | Look |
| E / Space / Left click | Talk, interact, advance dialogue, or select the highlighted option |
| 1–6 / W / S | Choose a dialogue answer |
| Tab | Open the ticket |
| R | Retry after death or restart after the ending |
| Esc | Pause or resume |

## Architecture

```text
Game
├── Carriage flow, memories, doors, rules, deaths, ending
├── Dialogue system
│   ├── Dialogue nodes and choices
│   ├── Per-carriage and run-wide flags
│   └── Runtime effects
├── World generation
│   ├── Carriages
│   ├── Characters
│   ├── Props and scenery
│   └── Audio and lighting
└── UI
    ├── Dialogue
    ├── Ticket
    ├── Pause and settings
    └── Death and ending cards
```

Dialogue content is stored in `data/dialogues/`. The code in `scripts/Data/Carriages.cs` defines carriage data, characters, dialogue templates, rules, and effects.

## Project Structure

```text
scenes/                 Main scene and reusable scenes
scripts/
├── Actors/             Player and passengers
├── Data/               Carriage data and dialogue definitions
├── Interact/           Interactable objects and doors
├── UI/                 HUD and interface
└── World/              Carriages, memories, characters, scenery, audio, lighting
shaders/                PS1 presentation shaders
data/dialogues/         Runtime dialogue content
docs/                   Design, visual, horror, and scene-editing notes
```

## Roadmap

### Completed

- [x] Four-carriage vertical slice with an ending.
- [x] First-person movement, interaction, doors, checkpoints, and retry flow.
- [x] Dialogue system with choices, flags, effects, overheard conversations, and playable memories.
- [x] Hidden-rule system and scripted death sequences.
- [x] Menu, pause screen, settings, and scare-intensity option.
- [x] PS1-inspired rendering and separate visual treatment for memories.

### Planned

- [ ] Polish the current vertical slice through playtesting.
- [ ] Add final production art, sound design, and train recordings.
- [ ] Expand the dialogue content and memory scenes.
- [ ] Add additional carriages and stories.
- [ ] Research and document real-world context for future stories.
- [ ] Add screenshots or a short gameplay video to this README.

## Documentation

- [Game design](docs/DESIGN.md)
- [Horror and visual redesign notes](docs/HORROR_REDESIGN.md)
- [Scene editing workflow](docs/SCENE_WORKFLOW.md)
