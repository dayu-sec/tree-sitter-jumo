# tree-sitter-jumo

Tree-sitter grammar for **Jumo**, a design language for modeling software structure, state lifecycles, flows, architecture boundaries, verification scenarios, and design decisions.

## Language Scope

This grammar targets `.mju` files and follows the current Jumo EBNF in `jumo/docs-zh/grammar-ebnf.md`.

It covers:

- concepts: `struct`, `state`, `event`, `error`, `command`, `actor`
- behavior: `lifecycle`, `flow`, `lane`, `step ... in ... by ...`, `step<stop|exit>`, `input`, `call`, `create`, `emit`, `on`
- verification: `verify`, `given`, `mock`, `when`, `expect`
- architecture: `layer`, `dependency_rule`, `module`, `depends`, `implements`
- decisions: `decision`

## Flow Swimlanes

The grammar recognizes semantic flow swimlanes and step assignments:

```mju
flow GatewayOnboardingFlow {
  lane Engineer for Control.CustomerServiceEngineer
  lane Center for Control.GatewayService

  actor Control.CustomerServiceEngineer

  step CreateInstance in CustomerServiceEngineer by AdminCreateGatewayInstance {
  }

  // A later command trigger is a linear driver and keeps the predecessor edge.
  step RefreshGateway in CustomerServiceEngineer by AdminRefreshGateway {
  }

  step InstallGatewayContainer in Center by GatewayContainerInstallRequested {
  }
}
```

`lane Name for Participant` is a flow-level declaration. `step Name in Lane` may reference a declared lane or a flow participant directly. The first `by Command` marks the flow entry and allows the legacy flow-level `trigger` statement to be omitted; later `by Event` declarations start independent signal-driven roots, while later `by Command` declarations are linear driver steps that keep the implicit fallthrough edge from their predecessor. The legacy body form `step Name { lane LaneName }` remains part of the grammar for compatibility. Semantic checks such as duplicate lanes, unsupported participants, mismatched entry triggers, command/event trigger roles, and `by` inside react steps are performed by `jumo-core`, not Tree-sitter.

## Development

```sh
tree-sitter generate
tree-sitter parse examples/order-system.mju
tree-sitter test
cargo test
```

## Rust Usage

```rust
let mut parser = tree_sitter::Parser::new();
parser.set_language(&tree_sitter_jumo::language()).unwrap();
let tree = parser.parse("struct Order { unique id }", None).unwrap();
println!("{}", tree.root_node().to_sexp());
```
