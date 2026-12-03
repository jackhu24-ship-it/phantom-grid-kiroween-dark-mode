# Spec: Interactive Live Web Evaluator Console (`docs/index.html`)

## Goal
Provide judges with an instant, zero-login functional web application hosted on GitHub Pages (`https://jackhu24-ship-it.github.io/phantom-grid-kiroween-dark-mode/`) to test the core Frankenstein Polyglot, Damping, VRAM Fuse, and ZDR capabilities directly in any browser.

## Acceptance Criteria
1. Zero external CDN or login dependency; loads cleanly over HTTPS (HTTP 200).
2. Q1 executes genuine `Float32Array` RMSNorm arithmetic and reports live throughput and numerical drift.
3. Q2 renders real-time `<canvas>` waveforms comparing raw chaos spikes against `1.35x` clamped damping (`<= 12.5 rad/s`).
4. Q3 trips the ASIL-D FSM into `E-STOP` immediately when simulated VRAM `>= 50.0 GB`.
5. Q4 performs a real `Uint8Array` 2-pass (`0xAA -> 0x00`) memory wipe, asserts `0` non-zero bytes, and signs a live SHA-256 WORM receipt via WebCrypto.
