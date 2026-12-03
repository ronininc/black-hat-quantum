# Ollama

- Part of: Black Hat Quantum application bootstrap (`app/`)
- Role: the application's bootstrap inference runtime - local models on
  the user's own machine.
- Upstream: https://github.com/ollama/ollama
- Upstream HEAD: `bb0a02c2803f90c8cad99d7bf0d03cdbc700ae7c`
- License: MIT
- Measured upstream HEAD tree: 1740 files (recursive listing, not
  truncated); no file over 100 MB; no submodule gitlinks.
- Card placed: 2026-12-02 (Black Hat Quantum app bootstrap, ronininc/black-hat-quantum)

Disposition: DEFERRED - card only, no partial tree. Reason: a full snapshot of the 1740-file tree needs ~1743 mutating API calls (one per file, plus tree, commit, and ref). At placement time the governor's remaining hourly budget was 177 calls of the 450/hour cap (the documented platform ceiling is 500/hour), shared with the palace housing slices - not enough to finish, and a partial tree is never placed. The full snapshot lands in a later paced pass, under the same governor, or not at all.

Snapshot method (when housed): upstream HEAD tree via the Git Data API,
files byte-identical; full commit history remains at the upstream URL
above. Attribution and license files are preserved as-is.
