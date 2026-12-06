# tfsql

Query Terraform state and plan files with SQL.

`tfq` loads state files into an in-memory table engine ([GlueSQL](https://github.com/gluesql/gluesql)) so you can ask questions across many workspaces at once:

```sh
tfq "select type, count(*) from resources group by type" a.tfstate b.tfstate
```

> **Status: early development.** Nothing described under "Planned usage" works yet. Phase 1 (querying local `.tfstate` files) is tracked in [#1](https://github.com/0xidelabs/tfsql/issues/1).

## Planned usage

```sh
# resource counts per type across several state files
tfq "select type, count(*) from resources group by type" a.tfstate b.tfstate

# everything in one workspace, filtered by provider
tfq "select address from resources where provider like '%aws%'" prod/terraform.tfstate
```

Each input file becomes a *workspace*, named after its parent directory or file name, so one query can span many of them.

## Tables

### `resources` (Phase 1)

One row per resource instance.

| column         | type | notes                                     |
|----------------|------|-------------------------------------------|
| `workspace`    | TEXT | derived from the input path               |
| `address`      | TEXT | e.g. `module.net.aws_vpc.main[0]`         |
| `module`       | TEXT | empty for the root module                 |
| `mode`         | TEXT | `managed` or `data`                       |
| `type`         | TEXT | e.g. `aws_security_group`                 |
| `name`         | TEXT |                                           |
| `provider`     | TEXT |                                           |
| `instance_key` | TEXT | `count` / `for_each` key, if any          |
| `attrs`        | TEXT | raw instance attributes as JSON (for now) |

The schema is a draft and may change while Phase 1 is in progress.

## Project layout

A Cargo workspace with three crates:

```
crates/
├── tfq-loader/   # state parsing, workspace naming
├── tfq-engine/   # row flattening, schema, GlueSQL wrapper
└── tfq-cli/      # argument parsing, output, the `tfq` binary
```

`tfq-cli` depends on `tfq-engine`, which depends on `tfq-loader`. Only `tfq-engine` depends on GlueSQL, so the query engine can be replaced without touching the loader or the CLI.

## Development

```sh
cargo build --workspace
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all --check
```

CI runs the same checks, plus line coverage with [`cargo-llvm-cov`](https://github.com/taiki-e/cargo-llvm-cov).

## Roadmap

- [ ] Phase 1: query local `.tfstate` files (`resources` table)
- [ ] Terraform plan JSON and a `changes` table
- [ ] Remote sources (S3, Terraform Cloud)
- [ ] `security_rules` table, e.g. which security groups allow `0.0.0.0/0`
- [ ] Redaction of sensitive values
