# ARMv7 release builds corrupt the redb wallet with the pinned Rust 1.90 toolchain

**Component:** build / toolchain (`rust-toolchain.toml`, `[profile.release]`), affects `arxia-storage-redb` and anything using it (`DurableWallet` on hosts, `examples/offline_settlement`)
**Commit tested:** `9fd4f52` (2026-11-26)
**Severity:** data loss / unusable wallet on 32-bit ARM Linux hosts (Raspberry Pi 2/3 in 32-bit mode, older Android phones, other ARMv7 SBCs)

## Summary

When Arxia is built for `armv7-unknown-linux-musleabihf` with the repository's pinned toolchain (Rust **1.90.0**, LLVM 20.1.8) and its release profile (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`), redb writes stale database headers. Every commit is lost, and the next open of the wallet fails:

```
error: storage error: backend fault: DB corrupted: File truncated below stored layout: file_len=40960, layout_len=1056768
```

At `opt-level = 1` with the same profile, the binary crashes with a segmentation fault instead.

The problem reproduces **with redb alone** (no Arxia code), and only when `codegen-units = 1` is used on ARMv7. It does **not** occur with the latest stable Rust (1.100.1, LLVM 23.1.5), with the same profile. It looks like a code-generation problem in the older toolchain that Arxia's release profile triggers, rather than a bug in Arxia's logic.

## Steps to reproduce (with Arxia)

1. Build the example for ARMv7 with the pinned toolchain and release profile:
   ```sh
   rustup target add armv7-unknown-linux-musleabihf
   CARGO_TARGET_ARMV7_UNKNOWN_LINUX_MUSLEABIHF_LINKER=rust-lld \
   RUSTFLAGS="-C target-feature=+crt-static" \
   cargo build --release -p offline_settlement --target armv7-unknown-linux-musleabihf
   ```
2. On an ARMv7 device, create a device and then open it again:
   ```sh
   ./offline_settlement init --data w     # prints a key
   ./offline_settlement init --data w     # fails: DB corrupted: File truncated below stored layout
   ```

**Expected:** the second command reopens the wallet and prints the same key.
**Actual:** the wallet is reported as corrupted. Any witness, wallet or receiver on such a device is unusable.

## Minimal reproduction (redb only)

`Cargo.toml`:

```toml
[package]
name = "redb-armv7-repro"
version = "0.1.0"
edition = "2021"

[dependencies]
redb = "=4.4.0"
```

`src/main.rs` (several small commits with `Durability::Immediate` into a `&[u8] -> &[u8]` table, as `arxia-storage-redb` does; close; reopen):

```rust
use redb::{Database, Durability, ReadableDatabase, ReadableTableMetadata, TableDefinition};
const T: TableDefinition<&[u8], &[u8]> = TableDefinition::new("kv");

fn main() {
    let path = std::env::args().nth(1).expect("usage: repro <path> [commits]");
    let commits: u32 = std::env::args().nth(2).map(|s| s.parse().unwrap()).unwrap_or(5);
    let _ = std::fs::remove_file(&path);
    {
        let db = Database::create(&path).expect("create");
        for i in 0..commits {
            let mut tx = db.begin_write().expect("begin_write");
            tx.set_durability(Durability::Immediate).expect("durability");
            {
                let mut t = tx.open_table(T).expect("open_table");
                t.insert(format!("key-{i}").as_bytes(), [i as u8; 200].as_slice()).expect("insert");
            }
            tx.commit().expect("commit");
        }
    }
    let len = std::fs::metadata(&path).unwrap().len();
    let hdr = std::fs::read(&path).unwrap();
    println!("commits={commits} after close: file_len={len} header[0x1c..0x20]={:02x?}", &hdr[0x1c..0x20]);
    match Database::open(&path) {
        Ok(db) => {
            let n = db.begin_read().unwrap().open_table(T).unwrap().len().unwrap();
            println!("reopen: OK, {n} entries");
        }
        Err(e) => println!("reopen: FAILED: {e}"),
    }
}
```

Build (vary the toolchain and profile with environment variables):

```sh
CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1 \
CARGO_TARGET_ARMV7_UNKNOWN_LINUX_MUSLEABIHF_LINKER=rust-lld \
RUSTFLAGS="-C target-feature=+crt-static" \
cargo +1.90.0 build --release --target armv7-unknown-linux-musleabihf
./redb-armv7-repro repro.redb 5
```

## Results

All ARMv7 binaries were run on the same device. "OK" means the database reopens with all 5 entries; "FAILED" means `DB corrupted: File truncated below stored layout: file_len=45056, layout_len=1056768`.

| Toolchain | Target | opt-level | LTO | codegen-units | Result |
|---|---|---|---|---|---|
| 1.90.0 (LLVM 20.1.8) | armv7 musleabihf | 3 | off | 16 (default) | OK |
| 1.90.0 | armv7 musleabihf | 0 | off | 16 | OK |
| 1.90.0 | armv7 musleabihf | 3 | thin | 16 | OK |
| 1.90.0 | armv7 musleabihf | 3 | fat | 16 | OK |
| 1.90.0 | armv7 musleabihf | 3 | off | **1** | **FAILED** |
| 1.90.0 | armv7 musleabihf | 3 | **fat** | **1** (Arxia's profile) | **FAILED**; with 1 commit the table is missing on reopen (`TableDoesNotExist`) |
| 1.90.0 | armv7 musleabihf | 1 | fat | 1 | **segmentation fault** |
| 1.90.0 | i686 musl | 3 | fat | 1 | OK |
| 1.90.0 | x86_64 gnu | 3 | fat | 1 | OK |
| **1.100.1 (LLVM 23.1.5)** | armv7 musleabihf | 3 | fat | 1 | **OK** |
| **1.100.1** | armv7 musleabihf | 1 | fat | 1 | **OK** |

With Arxia itself: `offline_settlement` built with Rust 1.100.1 and the unchanged release profile creates and reopens wallets correctly on the same device. The 1.90.0 build fails as described above.

The 1.100.1 build was also tested in real use. It ran a witness on the same device as one of four equal-weight witnesses (finality needs 3 of 4), with bundles and confirmations carried between three LoRa radios over Reticulum. Across several separate runs of `offline_settlement`, its wallet state persisted correctly. The witness:

- confirmed an honest payment, which then settled with 3 of 4 confirmations;
- refused a double spend of the same funds from a restored wallet backup with `nonce conflict`, which kept that payment at 1 of 4.

## What was observed

- In the failing build, every header redb writes to offset 0 has the **initial** content: the layout field still describes the 1 MiB starting size (`header[0x1c..0x20] = 01 01 00 00`) and both commit slots are empty. The data pages are written correctly, and the file is correctly shrunk on close. The header then describes a 1 MiB layout for a 45 KiB file, which redb rightly rejects as corruption.
- Tracing redb's file backend showed the **same sequence of I/O operations** on ARMv7 and x86_64 (`set_len`, `pwrite`, `fdatasync`), and every one succeeded. A standalone test of repeated `write_all_at` at offset 0, `set_len` shrink and reopen works correctly on the device. The kernel and file system are not the cause.
- The difference is in the header content computed in memory, so the fault is in generated code, not in I/O.

Not established: whether this is an LLVM ARM code-generation bug fixed between LLVM 20 and 23, or undefined behaviour in a dependency that only this optimisation configuration exposes. The fact that a newer toolchain fixes it with an identical profile points to the former. No bisection of toolchain versions was done.

## Environment

- Device: MediaTek MT6582, 4 × Cortex-A7 (ARMv7, `CPU part 0xc07`), features `neon vfpv3 vfpv4 idiva idivt`
- OS: Android 5.0, Linux kernel 3.10.54; binary run from a Termux shell on ext4
- Binaries: static (`armv7-unknown-linux-musleabihf`, `+crt-static`, linked with `rust-lld`)
- Build host: x86_64 Linux; Rust 1.90.0 (pinned by `rust-toolchain.toml`) and 1.100.1
- redb 4.4.0 (from `Cargo.lock`)

## Suggested fixes

1. **Update the pinned toolchain** in `rust-toolchain.toml`. With 1.100.1 the same profile produces correct ARMv7 binaries.
2. Until then, document that 32-bit ARM host builds need `codegen-units` greater than 1 (or a newer toolchain). For example, a target-specific profile override, or `CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16` for such builds.
3. **Add an ARMv7 check to CI** that runs the storage and wallet tests (for example the `arxia-storage-redb` tests and `examples/offline_settlement` tests) on an `armv7` target under QEMU user-mode emulation. The existing CI only checks that the portable core compiles for embedded targets, so a miscompile like this one would not be caught.
4. Optionally, report the minimal reproduction to redb as an FYI, so they can add a 32-bit ARM run to their own CI.

## Unrelated note found along the way

redb takes byte-range locks with `F_OFD_SETLK`, which Linux added in 3.15; this device runs 3.10. That is **not** the cause of the corruption: patching the calls to classic `F_SETLK` changed nothing, and unpatched redb works on this kernel when built with a newer toolchain (or without `codegen-units = 1`). redb's fallback for kernels without OFD locks appears to handle it.
