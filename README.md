# MasterKey

Airgapped, custom-signed Android keyboard and isolated in-memory credential/signing vault built on [FlorisBoard](https://github.com/florisboard/florisboard) (Apache-2.0).

## Core Goals
- **Zero Network Access:** Strips `android.permission.INTERNET` at manifest merge time (`tools:node="remove"`).
- **Supply-Chain Pinning:** Unique `applicationId` compiled with a private 4096-bit RSA/Ed25519 release keystore so no upstream package can overwrite it.
- **OS-Independent Vault Mode:** Intercepts touches inside the keyboard process before `InputConnection`, routing input into zeroizable byte buffers (`Rust` + `JNI`) to unlock credentials and signing keys without touching Android `KeyStore`, `system_server` biometrics, or the system clipboard.
- **Big-Thumb Ergonomics:** Oversized Compose Vault Pad (3x4 / 4x4 grid) and expanded Snygg key hitboxes.

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the full technical specification, cryptographic primitives, and phased implementation roadmap.
