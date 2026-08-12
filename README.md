# tree-sitter-moju

Tree-sitter grammar for **MoJu**, a design language for modeling software structure, state lifecycles, flows, architecture boundaries, verification scenarios, and design decisions.

## Language Scope

This grammar targets `.mju` files and follows the current MoJu EBNF in `moju/docs-zh/grammar-ebnf.md`.

It covers:

- concepts: `struct`, `state`, `event`, `error`, `command`, `actor`
- behavior: `lifecycle`, `flow`, `lane`, `step ... in ...`, `call`, `create`, `emit`, `on`
- verification: `verify`, `given`, `mock`, `when`, `expect`
- architecture: `layer`, `dependency_rule`, `module`, `depends`, `implements`
- decisions: `decision`

## Flow Swimlanes

The grammar recognizes semantic flow swimlanes and step assignments:

```mju
flow CreateGateway {
  lane Client for Control.CustomerServiceEngineer
  lane GatewayService for Control.GatewayService

  actor Control.CustomerServiceEngineer
  trigger Control.CreateGateway

  step CreateInstance in GatewayService {
  }

  step Confirm in Client {
  }
}
```

`lane Name for Participant` is a flow-level declaration. `step Name in Lane` references the declared lane by identifier. The legacy body form `step Name { lane LaneName }` remains part of the grammar for compatibility. Semantic checks such as duplicate lanes, supported participant kinds, and undeclared lane references are performed by `moju-core`, not Tree-sitter.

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
parser.set_language(&tree_sitter_moju::language()).unwrap();
let tree = parser.parse("struct Order { unique id }", None).unwrap();
println!("{}", tree.root_node().to_sexp());
```
