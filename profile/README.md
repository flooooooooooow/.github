# Flow

A statically typed, compiled systems language for programs that evolve through time.

Flow 1.0 freezes a small production core around the self-hosted `flowc` compiler
and a portable C backend. Algebraic effects, the dynamics and control DSLs,
verification, the wider standard library and the alternate backends ship as
Experimental surfaces until they are promoted.

```bash
brew tap flooooooooooow/flow && brew install flow
```

```flow
function main() -> i32 {
    println("Hello, Flow!")
    return 0
}
```

[flow.quilio.dev](https://flow.quilio.dev) ·
[Docs](https://flow.quilio.dev/docs/) ·
[Getting started](https://flow.quilio.dev/docs/#getting-started.md) ·
[Galleries](https://flow.quilio.dev/docs/#demos/overview.md) ·
[Ecosystem](https://flow.quilio.dev/ecosystem/) ·
[Discord](https://discord.gg/YK7VaHy24T)

## Repositories

| | |
|---|---|
| [flow](https://github.com/flooooooooooow/flow) | The language, the `flowc` compiler and the standard library. MIT. |
| [flow-kernel](https://github.com/flooooooooooow/flow-kernel) | Flow systems integration on a Tiny Core Linux base, with cgroups, perf and eBPF underneath. |
| [flow-idiomatics](https://github.com/flooooooooooow/flow-idiomatics) | What Flow looks like when the problem is hard enough that the language starts paying rent. |
| [flow-skills](https://github.com/flooooooooooow/flow-skills) | References and command-line tools for working on Flow with an AI coding assistant. |
| [tree-sitter-flow](https://github.com/flooooooooooow/tree-sitter-flow) | Tree-sitter grammar for the Flow programming language. |
| [flow-tmLanguage](https://github.com/flooooooooooow/flow-tmLanguage) | TextMate grammar, `source.flow`. Linguist-ready. |
| [homebrew-flow](https://github.com/flooooooooooow/homebrew-flow) | The Homebrew tap. |

## Libraries

Four packages that build on each other, in this order. The repositories are private. Their documents are on the site.

| | |
|---|---|
| [flow-physics](https://flow.quilio.dev/ecosystem/flow-physics/) | Rigid bodies, contacts, joints, soft bodies, shell deformation and frame analysis in Flow. |
| [flow-vehicle-sim](https://flow.quilio.dev/ecosystem/flow-vehicle-sim/) | Vehicle dynamics, tires, powertrains, thermal models, aerodynamics and engine sound in Flow. |
| [flow-game-engine](https://flow.quilio.dev/ecosystem/flow-game-engine/) | Roadframe: procedural world, renderer, sky, weather and effects in Flow. |
| [flow-drive-ui](https://flow.quilio.dev/ecosystem/flow-drive-ui/) | HUD, telemetry panels, powertrain views and car presentation in Flow. |

## Dependencies

An arrow points from a package to the package that builds on it. Edges between packages are the `[dependencies]` tables of each `flow.toml`. Every package is compiled by flow.

```mermaid
flowchart TD
    flow["flow<br/>language, flowc, standard library"]
    herbie["herbie<br/>automotive and powertrain engineering"]
    physics["flow-physics<br/>rigid bodies, soft bodies, frames"]
    vehicle["flow-vehicle-sim<br/>vehicle dynamics, tires, thermal"]
    engine["flow-game-engine<br/>world, renderer, sky, weather"]
    ui["flow-drive-ui<br/>HUD, telemetry, car presentation"]
    eacp["flow-eacp<br/>windows, widgets, GPU, HTTP"]

    flow --> herbie
    flow --> eacp
    herbie --> physics
    herbie --> engine
    herbie --> ui
    physics --> vehicle
    physics --> engine
    physics --> ui
    vehicle --> engine
    vehicle --> ui
    engine --> ui
```

| Layer | Package | Depends on |
|---|---|---|
| 0 | [flow](https://github.com/flooooooooooow/flow) | |
| 1 | [herbie](https://github.com/flooooooooooow/herbie), [flow-eacp](https://github.com/flooooooooooow/flow-eacp) | flow |
| 2 | [flow-physics](https://flow.quilio.dev/ecosystem/flow-physics/) | herbie |
| 3 | [flow-vehicle-sim](https://flow.quilio.dev/ecosystem/flow-vehicle-sim/) | flow-physics |
| 4 | [flow-game-engine](https://flow.quilio.dev/ecosystem/flow-game-engine/) | herbie, flow-physics, flow-vehicle-sim |
| 5 | [flow-drive-ui](https://flow.quilio.dev/ecosystem/flow-drive-ui/) | herbie, flow-physics, flow-vehicle-sim, flow-game-engine |

A change to the language reaches these packages in layer order.

## Written in Flow

| | |
|---|---|
| [flow-scikit](https://github.com/godofecht/flow-scikit) | scikit-learn rebuilt in Flow. A 1.4 MB native binary with no Python runtime. |
| [flowrat](https://github.com/godofecht/flowrat) | Rat navigation and hippocampal dynamics in real time. |
| [doom-flow](https://github.com/godofecht/doom-flow) | The Doom engine, ported. |
| [flow-euler](https://github.com/godofecht/flow-euler) | Project Euler used as a compiler test suite. |
