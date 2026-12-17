# plexus-locus

Locus runs on the computer being connected. It keeps identity and MLS sessions,
checks device permissions and mounts local Plexus services.

| Sibling | What Locus needs |
| --- | --- |
| plexus-relay | Client for sealed delivery. Peer tests launch the server separately. |
| plexus-credentials | Passkey verification |
| plexus-desktop | Native capture and input for the target OS |
| plexus-dispatch | Agent terminals on supported systems |

Use the matching sibling revisions in `menger-layers/deploy/locus-sources.lock`.
Run these from this repository on Linux.

```sh
cargo build --locked --bin locus
cargo test --locked
../plexus-relay/check/build-boundaries
```

For other targets see [native builds](../menger-layers/installer/native.md).
The [provider guide](PROVIDERS.md) covers agent setup.

## Moving a paired computer

Keep the computer name, server origin, home directory and existing keys.
Stop the process after active work finishes. Install the verified replacement
and use the same resume command. The compatibility binaries `relay` and
`local-relay` share the same state. Never create a replacement key to resolve
a fingerprint mismatch. See the [upgrade guide](../menger-layers/installer/native.md#install-and-revert).

History comes from the local-relay and locus directories of simple-relay through
a24c73c. The desktop implementation has a separate history in plexus-desktop.
