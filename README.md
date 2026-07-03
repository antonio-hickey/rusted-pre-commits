# Rust hooks for pre-commit

[Rust](https://www.rust-lang.org) tools package for [pre-commit](https://pre-commit.com).

Forked from: [doublify's pre-commit-rust](https://github.com/doublify/pre-commit-rust) (**NOTE: Their repo is unmaintained**)

## Using rust tools with pre-commit

```yaml
-   repo: https://github.com/antonio-hickey/rusted-pre-commits
    rev: master
    hooks:
    -   id: fmt
    -   id: cargo-check
    -   id: clippy
    -   id: build
    -   id: test
```

## Mixed-edition workspaces: the `rustfmt` hook

The `fmt` hook runs `cargo fmt`, which is fine for single-edition workspaces.
In a workspace mixing crate editions (e.g. a 2021 crate and a 2024 crate),
`cargo fmt -- <file>` is unsupported ([rust-lang/rustfmt#6746]): cargo runs
rustfmt once per package with that package's `--edition`, so a file using
newer-edition syntax (e.g. let chains in 2024) fails during an older-edition
package's pass.

Use the `rustfmt` hook instead. It calls `rustfmt` directly, grouping the
changed files by their owning crate's edition (read from the nearest ancestor
`Cargo.toml`, resolving `edition.workspace`) and passing the right `--edition`
to each group. When a nightly rustfmt is available it also passes
`--skip-children` so only the changed files are formatted, not their `mod`
children; on a stable-only toolchain that flag is dropped.

```yaml
-   repo: https://github.com/antonio-hickey/rusted-pre-commits
    rev: master
    hooks:
    -   id: rustfmt
```

[rust-lang/rustfmt#6746]: https://github.com/rust-lang/rustfmt/issues/6746
