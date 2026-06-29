# AGENTS.md

## Cursor Cloud specific instructions

LiteRPC is a Rust workspace (a specialized Solana RPC microservice for submitting/confirming
transactions). The main binary is `lite-rpc`; there is also `solana-lite-rpc-quic-forward-proxy`.
Standard build/test/lint commands live in `README.md`, the `.github/workflows/*.yml` files, and
`run_clippy_fmt.sh` — refer to those rather than duplicating them.

### Toolchain / environment (already provisioned in the snapshot)
- Rust toolchain is pinned by `rust-toolchain.toml` (1.81.0); `cargo`/`rustc` auto-select it.
- The Solana/Agave CLI (v2.0.16, matching the SDK in `Cargo.toml`) is installed at
  `~/.local/share/solana/install/active_release/bin` and added to `PATH` via `~/.bashrc`.
  It provides `solana` and `solana-test-validator`, needed for end-to-end testing.
- Non-obvious build gotcha: `cc`/`c++` resolve to clang, which selects the GCC-14 toolchain, so
  C++ deps built from source (`protobuf-src`, pulled in by `yellowstone-grpc-proto`'s build
  script) require `libstdc++-14-dev`. It is already installed; if a fresh environment ever fails a
  build with "A compiler with support for C++11 language features is required", install it.

### Running the services (for end-to-end testing)
Two services must run together; `./test.bash` automates the whole flow, or do it manually:
1. `solana-test-validator --reset` (RPC on `:8899`, WS on `:8900`). Then
   `solana config set --url http://0.0.0.0:8899`, create a keypair if needed, and
   `solana airdrop 10000`.
2. `RUST_LOG=info cargo run --bin lite-rpc` (HTTP on `[::]:8890`, WS on `[::]:8891`).
   By default `USE_GRPC=false`, so lite-rpc polls the local validator over RPC and a
   Yellowstone/gRPC source is NOT required.

### Testing notes
- `cargo test` only runs tests of workspace members. The root `tests/*.rs` files are NOT part of
  any package (the root `Cargo.toml` is workspace-only), so they are not compiled/run by cargo.
- `yarn test` (jest, in `tests/client.test.ts`) is the end-to-end check: it sends and confirms
  memo transactions through lite-rpc at `http://0.0.0.0:8890`, so the validator + lite-rpc must be
  running first.
- lite-rpc intentionally implements only a subset of RPC methods. The `solana transfer` CLI fails
  against it with `Method not found (-32601)`; submit transactions via `@solana/web3.js`
  `sendTransaction` (as the jest tests do) instead.
