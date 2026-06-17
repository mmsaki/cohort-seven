# zeth — Week 3 (EPF7): verified mainnet state download

**Project:** [zeth](https://github.com/mmsaki/zeth) — a from-scratch Zig Ethereum execution client.

**Context:** the wider goal is a full Zig Ethereum stack — zeth on the execution
side, [zeam](https://github.com/blockblaz) + [zig-libp2p](https://github.com/blockblaz/zig-libp2p)
on the consensus side. This week zeth crossed from "speaks the protocol" to
"verifiably pulls real mainnet state."

## Headline: verified mainnet state download

zeth dials a synced mainnet geth, completes the eth/69 + snap/1 handshake, and
downloads account state over snap/1 — and every chunk is cryptographically
verified against the live mainnet state root before it is kept. Against a recent
mainnet block (~25.34M):

- 4,104 accounts, range-proof-verified vs the state root
- 287/287 contract storage tries verified
- 809/809 contract bytecodes verified (keccak-checked)

What unblocked this was fixing the snap range-proof verifier. zeth's
`unsetInternal` was a simplified port of geth's; rewriting it faithfully
(fork-finding + the five short-node cases) got close, but real geth proofs still
failed. The root cause was one line in the sparse-trie re-insertion: a
single-nibble extension child was wrapped in an empty-key short node instead of
attached directly, so re-inserted ranges hashed wrong. With that fixed, real
geth bounded proofs verify, with a regression test from a captured mainnet fixture.

## Performance

Cross-client EVM benchmark (identical programs, gas as a correctness oracle):

- zeth beats geth ~1.6x on every gas-matched workload
- competitive with reth — reth is ~10-20% faster on pure compute, zeth is faster
  on keccak and the state-op paths
- evmone (C++) still leads, as expected

Honest scope: this is EVM-program throughput, not full mainnet-block execution —
that needs an executable mainnet state, which is the next milestone.

## Also landed

- Mainnet EIP-2124 forkid (live geth accepts our Status); holds peers
- Conformance fixes: precompile fork-gating + gas (EIP-1108/198/2565/152),
  transaction-type fork gating (a type-4 set-code tx no longer executes
  pre-Prague), EIP-7702 empty-authorization rejection, EIP-4844 balance check
  now uses the blob fee cap
- snap/1 `GetTrieNodes` codec — the foundation for the heal phase

## Next

- Executable mainnet state: snap → an incremental hashed-key trie + the heal loop
  (re-fetch trie nodes as the pivot advances). Codec is in; the loop is next.
  This is the gap between "verified download" and "full sync."
- Modern mainnet-block execution benchmark (gated on the executable state above)
- Pre-merge historical conformance gaps (Frontier CREATE/opcodes, an EIP-6780
  selfdestruct edge case)
