# Flow organization profile

GitHub displays [profile/README.md](profile/README.md) on the [organization page](https://github.com/flooooooooooow). Update the link definitions at the end of that file when a project moves.

## Refresh the simulation diagram

The [ecosystem tool](https://github.com/flooooooooooow/flow/tree/main/tools/ecosystem) reads the repositories in its registry and resolves direct dependencies from their manifests. You need read access to the registered repositories. Run these commands from a Flow checkout, with this repository in a sibling directory named `.github`.

```sh
profile="$(cd ../.github && pwd)"
layers="$(mktemp)"
flow tool ecosystem layers > "$layers" &&
  flow tool "$profile/graph.flow" "$layers" "$profile/profile/README.md" --write
flow tool "$profile/graph.flow" "$layers" "$profile/profile/README.md" --check
rm "$layers"
```

Review the diagram after each manifest change. The generator selects the simulation libraries by package identifier. If a library joins the stack, update the labels and expected membership in [graph.flow](graph.flow). Keep version pins in the consuming manifests.

To see which packages a change to Herbie reaches, run `flow tool ecosystem affected herbie` from the Flow checkout.
