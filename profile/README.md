# Flow

Flow is a general-purpose programming language.

[Try Flow in your browser][play] · [Install Flow][install] · [Read the book][book] · [Language reference][reference] · [Changelog][changes]

## Start a project

| I want to | Start here |
| :--- | :--- |
| Write my first program | [Quickstart][install] or [browser playground][play] |
| Help without coding | [Try a browser check](https://flow.quilio.dev/help/#check) or [draft a suggestion with Freebuff](https://flow.quilio.dev/help/#freebuff) |
| Find a library | [Search the ecosystem][directory] or [look up a function][map] |
| Learn from working code | [Flow Idioms][idioms] and [example gallery][examples] |
| Connect a coding agent | [Explore the MCP tools][agents] or use [Flow Skills][skills] |
| Compare languages | [Comparison guide][compare] and [Flow vs Blood][blood] |
| Contribute a change | [Contributor guide][contribute] and [open projects][join] |

## Repositories by domain

Select a domain to browse its projects. On GitHub, filter repositories by topic, for example [developer tools](https://github.com/orgs/flooooooooooow/repositories?q=topic%3Aflow-domain-developer-tools). Private libraries link to their published guides. For compiler changes in the Flow CLI, start in [the main compiler directory][compiler].

<!-- domains -->

| Domain | Repositories and library guides |
|---|---|
| [Audio and DSP](https://flow.quilio.dev/ecosystem/?domain=audio-and-dsp#projects) | [Flow Audio](https://flow.quilio.dev/audio/) |
| [Developer tools](https://flow.quilio.dev/ecosystem/?domain=developer-tools#projects) | [Flow Skills](https://github.com/flooooooooooow/flow-skills) · [Homebrew](https://github.com/flooooooooooow/homebrew-flow) · [Organization Profile](https://github.com/flooooooooooow/.github) · [TextMate Grammar](https://github.com/flooooooooooow/flow-textmate) · [Tree-sitter Grammar](https://github.com/flooooooooooow/tree-sitter-flow) |
| [Graphics and UI](https://flow.quilio.dev/ecosystem/?domain=graphics-and-ui#projects) | [Doom in Flow](https://github.com/godofecht/doom-flow) · [Drive UI](https://flow.quilio.dev/ecosystem/flow-drive-ui/) · [EACP Bindings](https://github.com/flooooooooooow/flow-eacp) · [Roadframe](https://flow.quilio.dev/ecosystem/flow-game-engine/) |
| [Language](https://flow.quilio.dev/ecosystem/?domain=language#projects) | [Flow](https://github.com/flooooooooooow/flow) · [Flow Idioms](https://github.com/flooooooooooow/flow-idioms) · [Standalone Compiler](https://github.com/flooooooooooow/flow-compiler) |
| [Machine learning](https://flow.quilio.dev/ecosystem/?domain=machine-learning#projects) | [Flow Scikit](https://github.com/godofecht/flow-scikit) · [FlowRat](https://github.com/godofecht/flowrat) |
| [Mathematics](https://flow.quilio.dev/ecosystem/?domain=mathematics#projects) | [Flow Numerics](https://flow.quilio.dev/docs/#packages/flow-numerics.md) · [Project Euler](https://github.com/godofecht/flow-euler) |
| [Simulation](https://flow.quilio.dev/ecosystem/?domain=simulation#projects) | [Flow Physics](https://flow.quilio.dev/ecosystem/flow-physics/) · [Herbie](https://github.com/flooooooooooow/herbie) · [Vehicle Simulation](https://flow.quilio.dev/ecosystem/flow-vehicle-sim/) |
| [Systems](https://flow.quilio.dev/ecosystem/?domain=systems#projects) | [Flow Kernel](https://github.com/flooooooooooow/flow-kernel) |

<!-- end domains -->

[VS Code extension][vscode] · [DSP benchmarks][bench] · [Search GitHub repositories](https://github.com/orgs/flooooooooooow/repositories)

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
[compiler]: https://github.com/flooooooooooow/flow/tree/main/compiler
[vscode]: https://github.com/flooooooooooow/flow/tree/main/third_party/integrations/vscode/flow-language
[bench]: https://flow.quilio.dev/benchmarks/
[graph]: https://github.com/flooooooooooow/.github/blob/main/README.md
[registry]: https://github.com/flooooooooooow/flow/blob/main/tools/ecosystem/registry.txt
[roadmap]: https://flow.quilio.dev/docs/#project/release-outlook.md
[discord]: https://discord.gg/YK7VaHy24T
[license]: https://github.com/flooooooooooow/flow/blob/main/LICENSE
