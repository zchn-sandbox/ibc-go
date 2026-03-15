# Design: IBC Core

> Last updated: 2026-03-15 | Status: current

## What This Is
IBC Core implements the Inter-Blockchain Communication protocol at the transport layer. It handles client state management (ICS-02), connection handshakes (ICS-03), and channel/packet relay (ICS-04). Application-layer modules (transfer, ICA) build on top of IBC Core.

## Key Design Decisions
- **Keeper per ICS layer:** IBCKeeper is composed of ClientKeeper, ConnectionKeeper, and ChannelKeeper. Each manages its own state namespace and can be upgraded independently.
- **Light client as module:** Since ibc-go v4, light clients (07-tendermint, 08-wasm) are pluggable modules registered with the ClientKeeper. This allows new client types without forking core.
- **Port/channel abstraction:** Applications bind to named ports (e.g. "transfer", "icahost") and don't know about the underlying connections. The channel layer handles multiplexing.
- **Packet commitment scheme:** Packets are committed as hashes in the KV store. Relayers prove inclusion of the commitment via merkle proofs to the receiving chain.

## What Was Considered and Rejected
- **Single monolithic keeper:** Separating into Client/Connection/Channel keepers was chosen to make the state machine boundaries explicit and testable in isolation.

## Invariants
- A packet sequence is strictly monotonically increasing per channel
- A connection can only be in states: INIT, TRYOPEN, OPEN, CLOSED
- A channel can only be in states: INIT, TRYOPEN, OPEN, CLOSED
- Light client consensus states are immutable once stored

## Known Limitations
- Channel upgrades (ICS-04 upgrade protocol) added in v8 — older chains cannot participate
- Wasm light clients require governance to store the Wasm bytecode before use
