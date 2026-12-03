# Black Hat Quantum — Application Bootstrap

This is the bootstrap spec of record for the eventual Black Hat Quantum
application. The `app/` section of this repo holds the application's
runtime layer; the palace rooms around it hold the capability library
the application draws on.

The application's image is the black-hat mark at
[.github/black-hat-logo.jpg](../.github/black-hat-logo.jpg).

## Not for sale

Black Hat Quantum is not a product and is never offered for sale. It is
Ronin Inc's internal capability arsenal — a working collection held
under Ronin's own authority, for Ronin's own use.

## The layers

- **Open JEV — routing and scribe.** Open JEV is Ronin Inc's own system,
  the routing layer from the Kingmaker engine. It routes requests,
  dispatches work, and writes the record. It is not a brain; the brains
  are what it routes to. Its place in this bootstrap is reserved in
  [app/open-jev/](open-jev/).
- **Ollama — local inference runtime.** The application bootstraps
  against Ollama: models run locally, on the user's own machine. Its
  place in this bootstrap is [app/ollama/](ollama/).
- **Chat interface — the front end.** A lightweight chat interface is
  the whole front door. The user talks; the system routes.
- **AI browser — on the Headscale network.** The governed K browser
  operates over the Headscale network: the mesh is generated around the
  device at install, the device itself is its server, and that mesh is
  the transport. The tools in the palace are reached through it.

## Activation model

The user makes one request through the chat interface, and every tool
in the palace activates — the full collection stands armed on a single
request. Open JEV routes the request across the activated tools. The
user never invokes tools one by one.

## Capability library

The 267 housed tools in this repo's registry rooms are the capability
library this bootstrap draws on. Each room carries its PROVENANCE.md
card (upstream, HEAD, license); the palace map is
[tool-registry.json](../tool-registry.json).

## Target hardware — standalone, on small hardware

The application is standalone and runs on small hardware —
cyberdeck-class devices. Everything is on-device, with no cloud
dependency: the chat interface, Open JEV, Ollama's local models,
and the AI browser all run locally, and the tools are activated
from the housed collection on the device itself.

## Status

Bootstrap of record, 2026-12-02. This section specifies the
application's shape and reserves its parts; it is not an
implementation. The Ollama source snapshot is housed — the full upstream HEAD tree
(1,740 files) is mirrored in [app/ollama/](ollama/), verified
byte-complete by blob-SHA comparison; see its PROVENANCE.md.
