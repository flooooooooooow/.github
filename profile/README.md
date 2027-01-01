# Flow

Flow is a general-purpose programming language.

[Try Flow in your browser][play] · [Install Flow][install] · [Read the book][book] · [Language reference][reference] · [Changelog][changes]

## Start a project

| I want to | Start here |
| :--- | :--- |
| Write my first program | [Quickstart][install] or [browser playground][play] |
| Find a library | [Search the ecosystem][directory] or [look up a function][map] |
| Learn from working code | [Flow Idioms][idioms] and [example gallery][examples] |
| Connect a coding agent | [Explore the MCP tools][agents] or use [Flow Skills][skills] |
| Compare languages | [Comparison guide][compare] and [Flow vs Blood][blood] |
| Contribute a change | [Contributor guide][contribute] and [open projects][join] |

## Repositories

[Flow][flow] contains the language, standard library and development tools. For compiler work, start in [the compiler directory][compiler]. The [standalone compiler][standalone] has its own build and tests.

| Area | Projects |
| :--- | :--- |
| Installation and editors | [Homebrew][brew] · [VS Code][vscode] · [Tree-sitter][tree] · [TextMate][textmate] |
| Systems and interfaces | [Flow Kernel][kernel] · [EACP bindings][eacp] |
| Audio | [Flow Audio][audio] · [DSP benchmarks][bench] |
| Simulation | [Herbie][herbie] · [Flow Physics][physics] · [Vehicle Simulation][vehicle] |
| Graphics and telemetry | [Roadframe][engine] · [Drive UI][ui] |

## Dependencies

Each arrow runs from a library to a package that imports it. The simulation stack below includes direct dependencies declared in each package's `flow.toml`.

<!-- dependencies -->
```mermaid
flowchart TD
    herbie["Herbie"]
    flow-physics["Flow Physics"]
    herbie --> flow-physics
    flow-vehicle-sim["Vehicle Simulation"]
    herbie --> flow-vehicle-sim
    flow-physics --> flow-vehicle-sim
    flow-game-engine["Roadframe"]
    herbie --> flow-game-engine
    flow-physics --> flow-game-engine
    flow-vehicle-sim --> flow-game-engine
    flow-drive-ui["Drive UI"]
    herbie --> flow-drive-ui
    flow-physics --> flow-drive-ui
    flow-vehicle-sim --> flow-drive-ui
    flow-game-engine --> flow-drive-ui
```
<!-- end dependencies -->

[How the graph is built][graph] · [Package registry][registry] · [Release roadmap][roadmap]

## Written in Flow

Explore machine learning in [Flow Scikit][scikit], navigation in [FlowRat][rat] or the [Doom engine port][doom]. [Project Euler][euler] uses programming problems to test the compiler.

[Website][home] · [Documentation][docs] · [Discord][discord] · [License][license]

[home]: https://flow.quilio.dev/
[docs]: https://flow.quilio.dev/docs/
[play]: https://flow.quilio.dev/docs/playground/
[install]: https://flow.quilio.dev/quickstart/
[book]: https://flow.quilio.dev/docs/#book/README.md
[reference]: https://flow.quilio.dev/docs/#language/README.md
[changes]: https://flow.quilio.dev/docs/#project/CHANGELOG.md
[directory]: https://flow.quilio.dev/ecosystem/
[map]: https://flow.quilio.dev/docs/#ecosystem.md
[idioms]: https://github.com/flooooooooooow/flow-idioms
[examples]: https://flow.quilio.dev/docs/#demos/overview.md
[agents]: https://flow.quilio.dev/agents/
[skills]: https://github.com/flooooooooooow/flow-skills
[compare]: https://flow.quilio.dev/docs/#comparison.md
[blood]: https://flow.quilio.dev/docs/vs-blood/
[contribute]: https://flow.quilio.dev/docs/#project/README.md
[join]: https://flow.quilio.dev/join/
[flow]: https://github.com/flooooooooooow/flow
[compiler]: https://github.com/flooooooooooow/flow/tree/main/compiler
[standalone]: https://github.com/flooooooooooow/flow-compiler
[brew]: https://github.com/flooooooooooow/homebrew-flow
[vscode]: https://github.com/flooooooooooow/flow/tree/main/third_party/integrations/vscode/flow-language
[tree]: https://github.com/flooooooooooow/tree-sitter-flow
[textmate]: https://github.com/flooooooooooow/flow-textmate
[kernel]: https://github.com/flooooooooooow/flow-kernel
[eacp]: https://github.com/flooooooooooow/flow-eacp
[audio]: https://flow.quilio.dev/audio/
[bench]: https://flow.quilio.dev/benchmarks/
[herbie]: https://github.com/flooooooooooow/herbie
[physics]: https://flow.quilio.dev/ecosystem/flow-physics/
[vehicle]: https://flow.quilio.dev/ecosystem/flow-vehicle-sim/
[engine]: https://flow.quilio.dev/ecosystem/flow-game-engine/
[ui]: https://flow.quilio.dev/ecosystem/flow-drive-ui/
[graph]: https://github.com/flooooooooooow/.github/blob/main/README.md
[registry]: https://github.com/flooooooooooow/flow/blob/main/tools/ecosystem/registry.txt
[roadmap]: https://flow.quilio.dev/docs/#project/release-outlook.md
[scikit]: https://github.com/godofecht/flow-scikit
[rat]: https://github.com/godofecht/flowrat
[doom]: https://github.com/godofecht/doom-flow
[euler]: https://github.com/godofecht/flow-euler
[discord]: https://discord.gg/YK7VaHy24T
[license]: https://github.com/flooooooooooow/flow/blob/main/LICENSE
