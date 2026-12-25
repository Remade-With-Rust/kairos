# tools/house-gate — the house-stack compile gate

The question `docs/HOUSE-STACK.md` answers is not "does the house have a crate
for X" but "does that crate build where Kairos builds": `no_std`, on a
Cortex-M4F and an RV32 with no 64-bit atomics, at the version `Cargo.lock` records,
under this family's `deny.toml`. This workspace is that question as a command.

One member per house crate, each a `#![no_std]` shell that uses one item of
the crate, so a failure names its crate and nothing else:

| member | crate | requirement |
|---|---|---|
| `gate-alloc` | `rusty_alloc-api` | `2.8.0`, `default-features = false` (needs the two cfgs below) |
| `gate-symbols` | `rusty_symbols` | `0.1.1`, `default-features = false` |
| `gate-thoth` | `thoth` | git tag `v0.4.0`, `default-features = false` |
| `gate-json` | `rusty_json_turbo` (lib `serde_json`) | `serde_json` `1`, patched to git tag `rusty_json_turbo-v0.3.3`, `no_std + alloc` |
| `gate-zstd` | `rusty_zstd` | `0.5.5`, `no_std + alloc` |
| `gate-erasure` | `rusty_erasure-core` | `0.4.5` |
| `gate-time` | `rusty_time-core` | `0.3.3` |
| `gate-xml` | `rusty_xml` | `0.11.3` |

```sh
sh tools/house-gate/run.sh            # everything: all three workspaces
sh tools/house-gate/run.sh --quick    # bare-metal rungs and deny only
```

That script is the gate. It replaced a loop written out here, and the
reason is worth keeping: the loop named **seven** of the eight `gate-*`
members that exist, and the two host workspaces below it had been
unbuildable for a day while this file recorded passing times for them.
`run.sh` discovers the rungs off the filesystem so a new member cannot be
forgotten, and it declares `gate-xml` an EXPECTED failure so that a rung
which starts passing when it should not is red as well. It exits 1 on
either kind of surprise, and both directions are poison-tested.

`host/` is a second workspace for the crates that only make sense on a host
(`spacedb-sdk`, `ffai-core`, and the `std` builds of the others); `hostgit/`
a third for `remade-ffmpeg` (the `rff` facade, from crates.io,
`default-features = false`) and `rmap-core` (by git from the private `rusty_maps`, which
needs `CARGO_NET_GIT_FETCH_WITH_CLI=true` so the gh credentials apply). Both
compile with `cargo check` on the host (26 s and 40 s on 2026-09-10): nothing
in an RTOS links them, but the pins are proven, not read.

**Each carries its own `[workspace]` table, and must.** They are packages
inside this directory, and this directory's workspace says
`members = ["gate-*"]`, which does not match them -- so without that table
cargo walks up, finds a workspace they are not members of, and refuses to
build at all. That is exactly what it did until 2026-09-10, and the two
rungs were silently unrunnable while this README said they passed.
**A rung nobody runs is not a gate**; re-run all three workspaces when a
pin moves, not just this one.

`host` also fails `cargo deny check advisories`, and since 2026-12-24 this is
no longer only `unmaintained` notices: nine are vulnerabilities, eight in
`zip` 8.6.0 (through `candle-core`, from `ffai-core`) and one in
`crypto-bigint` 0.5.5. None is in a bare-metal graph and no Kairos deliverable
links them, which is why the gate workspace itself is clean. See
`docs/HOUSE-STACK.md`.

Verdicts and the date they were taken: `docs/HOUSE-STACK.md`. Re-run the gate
when a pin moves, and move the pin in one commit with the verdict.
