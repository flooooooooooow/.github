# Flow

Flow is a statically typed, compiled language for systems that evolve through time. The self-hosted compiler, [flowc](https://github.com/flooooooooooow/flow/tree/main/compiler/src), emits C and MLIR.

[Install Flow](https://flow.quilio.dev/docs/#getting-started.md) · [Reference](https://flow.quilio.dev/docs/#language/README.md) · [Ecosystem](https://flow.quilio.dev/ecosystem/) · [Changelog](https://flow.quilio.dev/docs/#project/CHANGELOG.md)

## Get started

Install with Homebrew on macOS or Linux.

~~~bash
brew tap flooooooooooow/flow
brew install flow
flow version
~~~

[Run a program in the browser](https://flow.quilio.dev/docs/playground/) or [work through the book](https://flow.quilio.dev/docs/#book/README.md). For an existing project, check the [release outlook](https://flow.quilio.dev/docs/#project/release-outlook.md) before upgrading.

## Language and tooling

| Repository | Purpose |
|---|---|
| [flow](https://github.com/flooooooooooow/flow) | Language, compiler and standard library. See the [license](https://github.com/flooooooooooow/flow/blob/main/LICENSE). |
| [flow-idiomatics](https://github.com/flooooooooooow/flow-idiomatics) | Worked programs for scoped effects, memory ownership and simulation. |
| [herbie](https://github.com/flooooooooooow/herbie) | Automotive engineering and powertrain models for research. |
| [flow-eacp](https://github.com/flooooooooooow/flow-eacp) | Flow bindings for eacp windows, widgets and graphics. |
| [flow-kernel](https://github.com/flooooooooooow/flow-kernel) | Flow systems integration on a Tiny Core Linux base, with cgroups, perf and eBPF underneath. |
| [flow-skills](https://github.com/flooooooooooow/flow-skills) | References and command-line tools for working on Flow with an AI coding assistant. |
| [tree-sitter-flow](https://github.com/flooooooooooow/tree-sitter-flow) | Tree-sitter grammar for the Flow programming language. |
| [flow-tmLanguage](https://github.com/flooooooooooow/flow-tmLanguage) | TextMate grammar, `source.flow`. Linguist-ready. |
| [homebrew-flow](https://github.com/flooooooooooow/homebrew-flow) | The Homebrew tap. |

## Libraries

[Search the library map](https://flow.quilio.dev/docs/#ecosystem.md) for modules and functions. [Flow Audio](https://flow.quilio.dev/audio/) covers real-time signal processing. The simulation libraries below publish documentation separately from their private repositories.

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
| [flow-scikit](https://github.com/godofecht/flow-scikit) | Machine learning algorithms in Flow with a scikit-learn interface. |
| [flowrat](https://github.com/godofecht/flowrat) | Rat navigation and hippocampal dynamics in real time. |
| [doom-flow](https://github.com/godofecht/doom-flow) | The Doom engine, ported. |
| [flow-euler](https://github.com/godofecht/flow-euler) | Project Euler used as a compiler test suite. |

[Contributor guide](https://flow.quilio.dev/docs/#project/README.md) · [Discord](https://discord.gg/YK7VaHy24T)
