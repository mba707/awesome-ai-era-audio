# Awesome AI-Era Audio

> Open-source audio software from the vibe-coding era: DAWs, plugins and tools, with notes on how much AI wrote them and whether agents can drive them.

## Contents

- [DAWs and editors](#daws-and-editors)
- [Instruments and samplers](#instruments-and-samplers)
- [Effects and suites](#effects-and-suites)
- [AI-native plugins](#ai-native-plugins)
- [Agent and MCP integrations](#agent-and-mcp-integrations)

## Legend

"AI-Era" mostly means *when*: projects that first appeared in 2025 or later. AI involvement is not required.

**AI-written**:

- **All**: reported or tagged as entirely AI-built.
- **Most**: the author says AI wrote most or much of it.
- **Assisted**: the author describes it as AI-assisted.
- **Not stated**: the author does not say how much. This makes no claim either way.
- **None**: the author says no AI was used.

**Agent control**, a key factor for this list:

- **MCP**: ships an MCP server, or is one.
- **CLI**: a command-line interface an agent could drive.
- **Assistant**: a built-in AI assistant.
- **—**: none found.

## DAWs and editors

| Project | Description | License | AI-written | Agent control |
|---|---|---|---|---|
| [SoundCraft](https://github.com/storytold/soundcraft) | Clean-room DAW in pure Rust, modeled on Pro Tools. | `Apache-2.0` | **All** | MCP |
| [Synkopa](https://github.com/miskibin/synkopa) | DAW with an FL Studio-style workflow, piano roll and vocal tuning. | `AGPL-3.0` | Assisted | MCP |
| [SoundDesk](https://github.com/fecabrera/daw) | Rust DAW with layered instruments, VST3 and CLAP hosting, and a headless CLI. Most features are experimental. | `GPL-3.0` | Most | CLI |
| [Nota](https://github.com/nota-daw/nota) | Cross-platform DAW with arrangement, session and modular views, built-in devices and VST3 hosting. | `AGPL-3.0` | Most | MCP |
| [Echoes Pro Studio](https://github.com/bramble-apps/echoes-pro-studio) | Rust DAW that opens and saves Logic Pro and GarageBand projects, for Linux, Windows and macOS. Alpha. | `GPL-3.0` | Not stated | — |
| [Torqwave](https://github.com/BobClawblaw/torqwave) | Audio editor and DAW with spectral repair, for macOS, Windows and Linux. | `AGPL-3.0` | **All** | — |
| [AI Music Studio](https://github.com/pierrecinema/ai-music-studio) | Windows studio for local song and stem generation, with mixer and piano roll. | `GPL-3.0` | Not stated | MCP |
| [AI DAW](https://github.com/heshengtao/ai-daw) | Local-first DAW designed for AI agents to write songs in. | `Apache-2.0` | Not stated | MCP |
| [OpenDaw](https://github.com/glenwrhodes/OpenDaw) | Windows DAW built on Tracktion Engine, with a Claude assistant. | `GPL-3.0` | Not stated | Assistant |
| [Exbit](https://github.com/Exon833/Exbit) | C++ DAW for Linux and Windows with no third-party libraries. | `GPL-3.0` | Most | — |
| [medit](https://github.com/metiutek/editormusic-ai) | Music editor and MCP server with built-in synths and effects. | `MIT` | Not stated | MCP |
| [muser](https://github.com/claw-works/muser) | AI-friendly music creation tool. | `Apache-2.0` | Not stated | MCP |
| [Meridian](https://github.com/oziomaugochukwu78-ux/Meridian) | JUCE DAW that Claude can drive, with every step undoable. | `AGPL-3.0` | Not stated | MCP |

## Instruments and samplers

| Project | Description | License | AI-written | Agent control |
|---|---|---|---|---|
| [INTERSECT](https://github.com/tucktuckg00se/INTERSECT) | Nondestructive, time-stretching sample slicer plugin. | `GPL-3.0` | **All** | — |
| [FMVibe](https://github.com/pcdlin/FMVibe) | Six-operator FM synth (CLAP, VST3). | `MIT` | **All** | — |

## Effects and suites

| Project | Description | License | AI-written | Agent control |
|---|---|---|---|---|
| [VST_Craft](https://github.com/CraftedAudio/VST_Craft) | Rust VST3 and CLAP suites: mixing, mastering, vocal tuning, reverb and tape. Brand names and logos are reserved. | `MIT OR Apache-2.0` | Not stated | — |

## AI-native plugins

| Project | Description | License | AI-written | Agent control |
|---|---|---|---|---|
| [VibePlugin](https://github.com/k1ln/VibePlugin) | Effect and synth plugins whose DSP and interface Claude writes from your prompt, at runtime. | `AGPL-3.0` | Not stated | Assistant |

## Agent and MCP integrations

Open-source bridges. Some control commercial DAWs.

| Project | Description | License | AI-written | Agent control |
|---|---|---|---|---|
| [ableton-mcp](https://github.com/ahujasid/ableton-mcp) | Control Ableton Live from an LLM. | `MIT` | Not stated | MCP |
| [Reaper-MCP](https://github.com/xDarkzx/Reaper-MCP) | Composition, mixing, mastering and audio QC tools for REAPER. | `Apache-2.0` | Not stated | MCP |
| [reaper-mcp](https://github.com/bonfire-systems/reaper-mcp) | MCP server for mixing and mastering in REAPER. | `MIT` | Not stated | MCP |

## Contributing

[Add a project](../../issues/new?template=add-project.yml) or [correct an entry](../../issues/new?template=correct-entry.yml). Pull requests are welcome too: see [CONTRIBUTING.md](CONTRIBUTING.md).
