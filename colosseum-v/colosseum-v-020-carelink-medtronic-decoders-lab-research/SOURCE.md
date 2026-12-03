# Sources — CareLink/Medtronic decoders (lab research)

Verified 2026-12-02.

## Decoder of record
- **decocare — OpenAPS project** — https://github.com/openaps/decocare
  The canonical open decoder for Medtronic CareLink: a Python serial driver
  and protocol decoder for the CareLink USB (mm comlink2) protocol used by
  Medtronic insulin pumps / CGM — the decoder the Nightscout/OpenAPS
  community built on.
  - Upstream HEAD at sourcing: bb2aa1ec879d8fd6c9856e30c8f95b09002603f6
  - License: NOASSERTION (GitHub license detection; see repo)
  - Tree: 2,655 files — exceeds the palace snapshot cap (2,500 files), so
    this repo cannot be mirrored through the palace lane under current
    rules. This room holds its source record.

## Companion decoder (RF side)
- **minimed_rf — Pete Schwamb (ps2)** — https://github.com/ps2/minimed_rf
  Decoding the radio protocol used by Medtronic pumps, Enlite CGM and
  MySentry monitors (the RF counterpart to decocare's USB side).
  - Upstream HEAD at sourcing: 3a2dc81dec23cdb5bcbc90a02898453d79ecddce
  - License: none stated in repo
  - Tree: 155 files — mirror candidate for a later palace pass (~159
    governor calls exceeded the remaining hour budget at sourcing time).
