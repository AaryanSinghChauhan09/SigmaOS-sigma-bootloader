# SigmaOS-sigma-bootloader

Multiboot2 boot-header and tag generator for the SigmaOS kernel research
track (`#![no_std]` crate).

- **Category:** Boot
- **Engine:** boot
- **Language:** Rust (`no_std`)
- **License:** GPL-3.0-or-later

## What it does

- Produces the Multiboot2 header embedded in the kernel image: magic
  (`0x1BAD_B002`), architecture (`i386`), header length, checksum
- Emits header tags requesting framebuffer, memory map, module loading,
  cmdline, boot-loader name, and random-seed info from the bootloader
- `Mb2Header::sigmaos_default(kernel_addr, modules)` builds the standard
  SigmaOS header; `verify()` checks magic/length/checksum;
  `to_bytes()` serializes for embedding
- Also provides the legacy Multiboot1 header (`Mb1Header`) for older
  loaders

## Scope note

This is the **custom-kernel research track** boot stub — it is *not* the
bootloader shipped in `SigmaOS-ISO` (which uses GRUB on the Arch track
and d-i grub-efi/grub-pc on the Debian track). Do not confuse with
`SigmaOS-boot-manager`/`SigmaOS-grub` (entry/config layers) or
`SigmaOS-sigma-kernel` (the kernel this header boots).

## Build & Test

```sh
cargo build --offline --lib   # no_std crate — test the lib target
cargo test --offline --lib
```

## What's next

- Declared next milestone: Integration testing
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-sigma-kernel](https://github.com/AaryanSinghChauhan09/SigmaOS-sigma-kernel) — microkernel this header boots
- [SigmaOS-initramfs](https://github.com/AaryanSinghChauhan09/SigmaOS-initramfs) — initramfs builder & hook planner
- [SigmaOS-boot-manager](https://github.com/AaryanSinghChauhan09/SigmaOS-boot-manager) — shipped-track boot entry policy
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — shipping bootloaders (GRUB/systemd-boot/d-i)
