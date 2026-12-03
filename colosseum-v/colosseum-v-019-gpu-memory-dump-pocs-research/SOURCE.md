# Sources — GPU memory dump PoCs (research)

Verified 2026-12-02.

## Code of record
- **LeftoverLocals — Trail of Bits** — https://github.com/trailofbits/LeftoverLocalsRelease
  The researchers' official public release of the LeftoverLocals PoC code:
  GPU kernels that dump uninitialized local memory left by other processes
  (CVE-2023-4969; Apple, Qualcomm, AMD, Imagination GPUs), including the
  co-resident LLM-response reconstruction PoC.
  - License: Apache-2.0
  - Upstream HEAD at sourcing: 2e5fc857fd6ef53c30f37c0899c03bad6c7560ef
  - Tree: 295 files
  - Mirror status: NOT mirrored in this pass — 295 files (~299 governor
    calls) exceeded the remaining GitHub content-creation hour budget at
    sourcing time. Measurements recorded here so a later palace pass can
    mirror it into this room.

## Disclosure of record
- Trail of Bits blog, 2024-01-16 —
  https://blog.trailofbits.com/2024/01/16/leftoverlocals-listening-to-llm-responses-through-leaked-gpu-local-memory/
- CERT/CC vulnerability note VU#446598 —
  https://kb.cert.org/vuls/id/446598
