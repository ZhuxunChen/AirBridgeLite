# AirBridge Lite 0.5.2 Midnight — macOS local build validation

- Build environment: an Apple Silicon Mac (arm64), Apple Swift 6.4.4 / Xcode, macOS 27.3 SDK target, deployment target macOS 14.2. Work confined to a fresh temporary build folder.
- Bundle: `AirBridgeLite052GlowUITest.app`, identifier `org.airbridgelite.glowuitest052`, version 0.5.2. No existing app or formal release changed.
- Original selected midnight source ZIP SHA-256: `271aacd13aa481d8366a3f5c501fe39add38019df34f50bf83fa93e81f4eca92`.
- Corrected source ZIP: `AirBridgeLite-0.5.2-GlowUI-midnight-source-swiftcompat.zip`, SHA-256 `d7d66d584339515b34400e6fb5eae4f5777d0218ddaa8a5b072d98923f132a49`. Exactly one archived entry changed: Sources/main.swift. Swift 6.4.4 rejected a synchronous direct call to the explicitly @MainActor synthetic-only dashboardSmokeTest; replaced with `MainActor.assumeIsolated { dashboardSmokeTest() }` at the process's main-thread CLI entry. Existing UI/model and device/audio code, icon, Rust sources, and other archive entries unchanged.

## Native build and synthetic tests — PASS
- Complete Swift typecheck, Swift 5 language mode, arm64 macOS 14.2 target.
- PCM ring: empty, mono duplication, planar stereo, wraparound, bounded overflow, refill, local-delay prebuffer, live adjustment.
- Timeline: schedule, boundary, gaps, resampling, trim, overflow/wrap.
- Source timeline numeric assertions.
- Volume model: clamping, independent readback, no double gain, mixed group levels.
- Group volume/hardware echo routing.
- Glow palette / cover dimming / IPC synthetic tests (not physical lamp).
- Fresh optimized C/Swift native executable.
- Dashboard synthetic smoke test, exact device selection including renamed/missing/duplicate device names and state/action routing. Passed before packaging and again after extracting final ZIP.
- Midnight icon generated from selected source, PNG 512x512 and ICNS 1024x1024 inspected. Plist lint passed.
- Both Mach-O executables arm64, deep strict ad-hoc signature verified.
- Final ZIP integrity and fresh extraction, deep strict signature and dashboard smoke reverified.

## Rust transport provenance — verified reused, not freshly rebuilt
The Mac does not have Rust/Cargo in common locations. An isolated temporary official toolchain download was stopped before installation because the previously built transport is byte-for-byte from the same source:
- Prior 0.5.0 CI result: GitHub Actions run 52563098587 (previously completed ARM64 build and Rust regression verification).
- Prior source ZIP SHA-256: `f90f8b9b1318f5c0376a1d6c7c990b1085a25a68248fe9c57bf2973582f2a2f9`.
- Prior app ZIP SHA-256: `150a9f3fd1ac50af426962e04a18c02bbbe016d012ba20002a8f32c568b1549d`.
- Recursive diff of both complete vendor/nyx-refrain trees produced no differences (192 files each).
- Cargo.lock SHA-256 identical: `71bf8f2c88ac7a937a16c76cba14865fdb43b87997f33197c146e6c7289d1f28`.
- prepare_sender.py SHA-256 identical: `be8ee6f692dc3600baabe4a7b8e30cbc2aac6e39d669689b3b67e35a8ecd5f5a`.
- Prior app deep strict signature verified locally. Copied identical signed nyxr ARM64 transport with SHA-256 `bd573c4a11023944a9bc2cbac0c510f12d76696992b85700364a70dfc65d7bad`; verified same digest after signing new enclosing bundle and verified local `nyxr --help`.
- No claim that Rust tests were rerun locally.

## Delivered artifact
Name: `AirBridgeLite-0.5.2-Midnight-macOS-arm64.zip`
Size: 1,964,999 bytes.
SHA-256: `b0150ee4c26fcef58f8df3eea1443ee256c98f1452ef94e5b93b158fdbc23191`.

Not installed or conventionally launched. No audio was played, no real HomePod/Bluetooth connection was made, no light brightness or device-level synchronization was tested. User real-device test is required; ad-hoc signature is not Apple notarization.
