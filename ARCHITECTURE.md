# MasterKey — Architecture & Security Specification

## 1. Overview & Threat Model
MasterKey forks **FlorisBoard** (Kotlin + Jetpack Compose + JNI, Apache-2.0) into a self-signed, strictly offline Android Input Method Editor (`InputMethodService`) with a built-in, OS-independent cryptographic vault and key-signing engine.

### Security Invariants
1. **Strict Network Airgap:** `AndroidManifest.xml` explicitly strips `android.permission.INTERNET` (`tools:node="remove"`), verified post-build via `apkanalyzer`. Backups occur exclusively as encrypted ciphertext blobs via Android Storage Access Framework (`ACTION_CREATE_DOCUMENT` / `ACTION_OPEN_DOCUMENT`).
2. **No OS Enclave / Biometric Coupling:** Authentication does not rely on `android.hardware.biometrics`, `androidx.biometric`, or Android `KeyStore`. Unlocking occurs entirely inside MasterKey's own user-space process via an isolated in-keyboard **Vault Mode**.
3. **Zero Clipboard Exposure:** Secrets inject directly into the target view via `InputConnection.commitText()` and never touch `ClipboardManager`.
4. **Zero JVM Heap String Leaks:** PINs, passphrases, derived keys, and decrypted secrets are never allocated as immutable `java.lang.String` / `kotlin.String` instances. Input bytes pass directly into Rust `zeroize`-backed buffers over JNI.
5. **Private Release Signing:** Built under an isolated `applicationId` (`com.peasantware.masterkey`) signed with a private offline keystore so Android's Package Manager rejects any unsigned or differently signed update.

---

## 2. System Components

### A. Input Interception Choke Point (`VaultSessionManager`)
Positioned immediately ahead of FlorisBoard's `InputEventDispatcher` / `FlorisInputConnection`:
- **Normal Mode (`isVaultModeActive == false`):** Key events flow normally through FlorisBoard's layout engine to the active `InputConnection`.
- **Vault Mode (`isVaultModeActive == true`):** Key events are swallowed before reaching `InputConnection`—the foreground app receives zero keystrokes or composition updates. Raw key codes append to a fixed-size `ByteArray` on the Kotlin side and cross JNI into `libmasterkey_vault.so`.

### B. Ergonomic Compose UI (Thumb-Friendly Hitboxes)
- **Standard Typing:** Custom Snygg stylesheet preset increasing keyboard height factor, vertical row padding, and horizontal key hitboxes while decluttering bottom-row utility keys.
- **Vault Pad Overlay:** Toggling Vault Mode swaps the cramped QWERTY view for a full-height Jetpack Compose **3x4 PIN grid** or **4x4 Hex/Symbol pad** with oversized tap targets and high-contrast visual framing so Vault Mode cannot be confused with normal app typing.

### C. Native Rust Crypto Engine (`masterkey-core` / `libmasterkey_vault`)
Compiled via Cargo + Android NDK (`arm64-v8a`, `x86_64` for emulator testing):
- **Key Derivation:** `argon2` crate (`Argon2id`, `m = 65536` KiB [64 MiB], `t = 3`, `p = 4`) deriving a 32-byte master key from the Vault Pad byte buffer and a per-vault 16-byte random salt.
- **Vault Encryption:** `chacha20poly1305` crate (`XChaCha20-Poly1305`, 24-byte random nonce, authenticated header metadata) encrypting the local credential & key store file inside `context.noBackupFilesDir` (`android:allowBackup="false"`).
- **Signing Keys (Passkeys / Challenge-Response):** `p256` (ECDSA NIST P-256 for WebAuthn/Passkeys) and `ed25519-dalek` (Ed25519 for SSH/Drawbridge/custom auth tokens). Private scalars live encrypted inside the vault blob and decrypt into `Zeroizing<[u8; 32]>` only for the duration of a signature operation.
- **Memory Scrubbing:** `zeroize` (`Zeroize`, `ZeroizeOnDrop`) wipes PIN buffers immediately upon KDF completion and wipes the unlocked master key upon:
  - `Intent.ACTION_SCREEN_OFF` broadcast
  - `onFinishInputView()` (configurable lock-on-close policy)
  - Configurable idle countdown timer (default: 60 seconds)
  - Explicit "Lock" tap on the keyboard bar

### D. Target Verification & Credential Delivery
1. **Password Injection (`InputConnection`):**
   - Reads `currentInputEditorInfo.packageName` to filter credentials scoped to the foreground app.
   - Verifies `EditorInfo.inputType` carries `TYPE_TEXT_VARIATION_PASSWORD`, `TYPE_TEXT_VARIATION_WEB_PASSWORD`, or `TYPE_TEXT_VARIATION_VISIBLE_PASSWORD` before committing secret bytes as a transient `CharBuffer`. Prompts an explicit in-keyboard confirmation tap if the target field is a non-password plaintext field.
2. **Passkey / WebAuthn Provider (`CredentialProviderService`, Android 14+):**
   - Optional service bundled inside the same offline APK.
   - Uses OS-verified `CallingAppInfo` (package name + APK signing certificate SHA-256 digest) rather than self-reported `EditorInfo` to prevent phishing by spoofed package names.
   - Signs Relying Party `clientDataHash` challenges inside `masterkey-core` once Vault Mode is unlocked.

---

## 3. Repository & Module Layout
When upstream FlorisBoard is vendored/merged onto a feature branch, MasterKey isolates custom code cleanly so upstream updates remain easy to rebase:

```text
MasterKey/
├── ARCHITECTURE.md
├── README.md
├── app/                          # FlorisBoard Android app + minimal hook in InputEventDispatcher
│   └── src/main/kotlin/com/peasantware/masterkey/
│       ├── VaultSessionManager.kt
│       ├── VaultBridge.kt        # JNI bindings to libmasterkey_vault.so
│       ├── ui/VaultPadOverlay.kt # Oversized 3x4 / 4x4 Jetpack Compose keypad
│       └── passkey/MasterKeyCredentialService.kt
└── rust/
    └── masterkey-core/           # Pure Rust Cargo workspace (argon2, chacha20poly1305, p256, ed25519-dalek, zeroize, jni)
        ├── Cargo.toml
        └── src/
            ├── lib.rs
            ├── kdf.rs
            ├── vault.rs
            ├── sign.rs
            └── jni_api.rs
```

---

## 4. Phased Implementation Plan
- **Phase 1 — Rust Cryptographic Core (`rust/masterkey-core`):** Implement Argon2id KDF, XChaCha20-Poly1305 vault container format, P-256/Ed25519 signing, `zeroize` lifecycle, and cargo unit tests.
- **Phase 2 — Upstream FlorisBoard Base & Hardening:** Pull upstream FlorisBoard tree onto a branch, re-namespace `applicationId` to `com.peasantware.masterkey`, configure release `.jks` signing via environment/properties, disable `allowBackup`, and enforce `tools:node="remove"` on `INTERNET`.
- **Phase 3 — JNI Bridge & `VaultSessionManager`:** Wire Cargo NDK build into Gradle, hook FlorisBoard's key dispatch before `InputConnection`, and register the `ACTION_SCREEN_OFF` memory-wipe receiver.
- **Phase 4 — Oversized Compose Vault UI & Credential Injection:** Build the big-button Vault Pad, credential selector bar, `EditorInfo` password-field guard, SAF encrypted backup/restore, and Android 14+ `CredentialProviderService`.
