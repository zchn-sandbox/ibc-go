# Design: ICS-20 Token Transfer

> Last updated: 2026-03-15 | Status: current

## What This Is
The transfer module implements ICS-20 fungible token transfer over IBC. It allows native tokens to be sent cross-chain by escrow/release (native side) and mint/burn (remote side), with denomination tracing to track the full path of a token.

## Key Design Decisions
- **Denom trace:** IBC tokens include the full channel path in their denomination (e.g., `ibc/HASH`). The hash is derived from the full trace path. This allows trustless verification of token origin.
- **Escrow model:** When sending from the native chain, tokens are escrowed in a module account. When sending from a remote chain, tokens are burned. This maintains conservation.
- **Per-channel escrow accounts:** Each channel has a dedicated escrow account, enabling per-channel supply tracking and preventing cross-channel contamination.

## What Was Considered and Rejected
- **Global escrow account:** A single escrow for all channels was simpler but made it impossible to audit per-channel token supply.

## Invariants
- Total supply of an IBC denom on a chain equals tokens escrowed on the source chain for that denom
- Denom trace hash is deterministic and collision-resistant
- Escrow account balance ≥ sum of all outstanding packets on that channel

## Known Limitations
- IBC denom strings are long and opaque — poor UX without denom metadata
- Multi-hop forwarding (PFM) is a separate middleware, not built into the base transfer module
