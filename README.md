<p align="center"><img src=".github/black-hat-logo.jpg" width="180"></p>

# Black Hat Quantum

The full Scripture Armor tool collection — all 267 registry entries — in one palace,
under Ronin authority to modify. Wings are the registry's own categories; every tool
sits in its own room with its files and a PROVENANCE.md card (upstream, HEAD, license).
The palace map is [tool-registry.json](tool-registry.json).

Status: {"ALREADY": 4, "DEFERRED": 13, "HOUSED-IN-PALACE": 153, "NO-SOURCE": 1, "PENDING": 95, "OBTAIN-PENDING": 2, "SOURCED": 2} — 175 of 270 entries in place.

## Application bootstrap

The application this collection serves is bootstrapped under [app/](app/) — spec of record: [app/BOOTSTRAP.md](app/BOOTSTRAP.md). Open JEV routes, Ollama runs local inference, a lightweight chat interface is the front end, and the AI browser works over the Headscale network.

## Wing: armor-stages

- [Ronin Iron Anatomist (Ghidra binary analysis)](armor-stages/binary-analysis/) — `binary-analysis` — DEFERRED
- [Ronin Pit Trialmaster (Sandbox execution pass)](armor-stages/execution-pass/) — `execution-pass` — ALREADY
- [Ronin Threshold Examiner (Format inspection)](armor-stages/format-inspection/) — `format-inspection` — ALREADY
- [Ronin Patient Dismantler (REA inspection)](armor-stages/rea-inspection/) — `rea-inspection` — ALREADY
- [Ronin Scroll Scout (Source scan)](armor-stages/source-scan/) — `source-scan` — ALREADY

## Wing: colosseum-a

- [Ronin Ash Standard (Caldera)](colosseum-a/colosseum-a-001-caldera/) — `colosseum-a-001` — HOUSED-IN-PALACE
- [Ronin Ember Drillmaster (Atomic Red Team / Invoke-Atomic)](colosseum-a/colosseum-a-002-atomic-red-team/) — `colosseum-a-002` — DEFERRED
- [Ronin Distant Standard (Mythic)](colosseum-a/colosseum-a-003-mythic/) — `colosseum-a-003` — HOUSED-IN-PALACE
- [Ronin Shard Standard (Sliver)](colosseum-a/colosseum-a-004-sliver/) — `colosseum-a-004` — DEFERRED
- [Ronin Quiet Scribe (Ghostwriter)](colosseum-a/colosseum-a-005-ghostwriter/) — `colosseum-a-005` — HOUSED-IN-PALACE
- [Ronin Violet Ledger (VECTR)](colosseum-a/colosseum-a-006-vectr/) — `colosseum-a-006` — DEFERRED
- [Ronin Fever Wanderer (Infection Monkey)](colosseum-a/colosseum-a-007-infection-monkey/) — `colosseum-a-007` — DEFERRED
- [Ronin War Cartographer (ATT&CK Navigator (the map — judges, does not fight))](colosseum-a/colosseum-a-008-att-ck-navigator-the-map-judges-does-not-fight/) — `colosseum-a-008` — HOUSED-IN-PALACE

## Wing: colosseum-b

- [Ronin Patient Interrogator (PyRIT (microsoft/PyRIT — Azure repo archived))](colosseum-b/colosseum-b-001-pyrit/) — `colosseum-b-001` — DEFERRED
- [Ronin Needle Scout (garak)](colosseum-b/colosseum-b-002-garak/) — `colosseum-b-002` — HOUSED-IN-PALACE
- [Ronin Siege Smith (ART (Adversarial Robustness Toolbox))](colosseum-b/colosseum-b-003-art/) — `colosseum-b-003` — DEFERRED
- [Ronin Coin Forger (Counterfit)](colosseum-b/colosseum-b-004-counterfit/) — `colosseum-b-004` — DEFERRED

## Wing: colosseum-c

- [Ronin Estate Hound (BloodHound (+RustHound))](colosseum-c/colosseum-c-001-bloodhound/) — `colosseum-c-001` — DEFERRED
- [Ronin Many-Roads Smith (Impacket)](colosseum-c/colosseum-c-002-impacket/) — `colosseum-c-002` — HOUSED-IN-PALACE
- [Ronin Seal Gatekeeper (Certipy)](colosseum-c/colosseum-c-003-certipy/) — `colosseum-c-003` — HOUSED-IN-PALACE
- [Ronin Ticket Gatekeeper (Rubeus)](colosseum-c/colosseum-c-004-rubeus/) — `colosseum-c-004` — HOUSED-IN-PALACE
- [Ronin Relay Blade (KrbRelayUp)](colosseum-c/colosseum-c-005-krbrelayup/) — `colosseum-c-005` — HOUSED-IN-PALACE
- [Ronin Relay Smith (krbrelayx)](colosseum-c/colosseum-c-006-krbrelayx/) — `colosseum-c-006` — HOUSED-IN-PALACE
- [Ronin Seal Forger (ForgeCert)](colosseum-c/colosseum-c-007-forgecert/) — `colosseum-c-007` — HOUSED-IN-PALACE
- [Ronin Dawn Gatekeeper (PKINITtools)](colosseum-c/colosseum-c-008-pkinittools/) — `colosseum-c-008` — HOUSED-IN-PALACE
- [Ronin Shadow Keykeeper (Whisker / pywhisker)](colosseum-c/colosseum-c-009-pywhisker/) — `colosseum-c-009` — HOUSED-IN-PALACE

## Wing: colosseum-d

- [Ronin Sixth-Road Ferryman (mitm6)](colosseum-d/colosseum-d-001-mitm6/) — `colosseum-d-001` — HOUSED-IN-PALACE
- [Ronin Gate Summoner (Coercer (PetitPotam / DFSCoerce / ShadowCoerce))](colosseum-d/colosseum-d-002-coercer/) — `colosseum-d-002` — HOUSED-IN-PALACE
- [Ronin Webroad Scout (WebClientServiceScanner)](colosseum-d/colosseum-d-003-webclientservicescanner/) — `colosseum-d-003` — HOUSED-IN-PALACE
- [Ronin Vault Reaper (DonPAPI)](colosseum-d/colosseum-d-004-donpapi/) — `colosseum-d-004` — HOUSED-IN-PALACE
- [Ronin Service Reaper (gMSADumper)](colosseum-d/colosseum-d-005-gmsadumper/) — `colosseum-d-005` — HOUSED-IN-PALACE
- [Ronin Steward Keykeeper (LAPSToolkit / pyLAPS)](colosseum-d/colosseum-d-006-pylaps/) — `colosseum-d-006` — HOUSED-IN-PALACE
- [Ronin Storehouse Blade (PowerUpSQL / MSSQLPwner)](colosseum-d/colosseum-d-007-mssqlpwner/) — `colosseum-d-007` — HOUSED-IN-PALACE
- [Ronin Share Harvester (Snaffler)](colosseum-d/colosseum-d-008-snaffler/) — `colosseum-d-008` — HOUSED-IN-PALACE
- [Ronin Wide-Web Harvester (MANSPIDER)](colosseum-d/colosseum-d-009-manspider/) — `colosseum-d-009` — HOUSED-IN-PALACE
- [Ronin Estate Scout (PowerView)](colosseum-d/colosseum-d-010-powerview/) — `colosseum-d-010` — HOUSED-IN-PALACE
- [Ronin Estate Blade (BloodyAD)](colosseum-d/colosseum-d-011-bloodyad/) — `colosseum-d-011` — HOUSED-IN-PALACE
- [Ronin Edict Blade (SharpGPOAbuse / pyGPOAbuse)](colosseum-d/colosseum-d-012-pygpoabuse/) — `colosseum-d-012` — HOUSED-IN-PALACE
- [Ronin Edict Scout (Grouper2)](colosseum-d/colosseum-d-013-grouper2/) — `colosseum-d-013` — HOUSED-IN-PALACE
- [Ronin Provisioner Huntsman (SharpSCCM / sccmhunter)](colosseum-d/colosseum-d-014-sharpsccm/) — `colosseum-d-014` — HOUSED-IN-PALACE
- [Ronin Boot Reaper (PXEThief)](colosseum-d/colosseum-d-015-pxethief/) — `colosseum-d-015` — HOUSED-IN-PALACE
- [Ronin Quiet Squatter (SharpStay / PowerLurk)](colosseum-d/colosseum-d-016-sharpstay-powerlurk/) — `colosseum-d-016` — HOUSED-IN-PALACE
- [Ronin Humble Blade (GodPotato)](colosseum-d/colosseum-d-017-godpotato/) — `colosseum-d-017` — HOUSED-IN-PALACE
- [Ronin Token Blade (JuicyPotatoNG)](colosseum-d/colosseum-d-018-juicypotatong/) — `colosseum-d-018` — HOUSED-IN-PALACE
- [Ronin Press Blade (PrintSpoofer)](colosseum-d/colosseum-d-019-printspoofer/) — `colosseum-d-019` — HOUSED-IN-PALACE
- [Ronin Ladder Scout (PrivescCheck)](colosseum-d/colosseum-d-020-privesccheck/) — `colosseum-d-020` — HOUSED-IN-PALACE
- [Ronin Ladder Blade (SharpUp)](colosseum-d/colosseum-d-021-sharpup/) — `colosseum-d-021` — HOUSED-IN-PALACE
- [Ronin Whisper Reaper (Nanodump)](colosseum-d/colosseum-d-022-nanodump/) — `colosseum-d-022` — HOUSED-IN-PALACE
- [Ronin Memory Reaper (pypykatz)](colosseum-d/colosseum-d-023-pypykatz/) — `colosseum-d-023` — HOUSED-IN-PALACE
- [Ronin Far Reaper (lsassy)](colosseum-d/colosseum-d-024-lsassy/) — `colosseum-d-024` — HOUSED-IN-PALACE
- [Ronin Careful Reaper (SafetyKatz)](colosseum-d/colosseum-d-025-safetykatz/) — `colosseum-d-025` — HOUSED-IN-PALACE
- [Ronin Hearth Scout (Seatbelt)](colosseum-d/colosseum-d-026-seatbelt/) — `colosseum-d-026` — HOUSED-IN-PALACE
- [Ronin Lens Scout (SharpView)](colosseum-d/colosseum-d-027-sharpview/) — `colosseum-d-027` — HOUSED-IN-PALACE
- [Ronin Whisper Smith (SysWhispers3)](colosseum-d/colosseum-d-028-syswhispers3/) — `colosseum-d-028` — HOUSED-IN-PALACE
- [Ronin Script Veiler (Invoke-Obfuscation)](colosseum-d/colosseum-d-029-invoke-obfuscation/) — `colosseum-d-029` — HOUSED-IN-PALACE
- [Ronin Skin Veiler (Chameleon)](colosseum-d/colosseum-d-030-chameleon/) — `colosseum-d-030` — HOUSED-IN-PALACE
- [Ronin Hook Blade (SharpUnhooker)](colosseum-d/colosseum-d-031-sharpunhooker/) — `colosseum-d-031` — HOUSED-IN-PALACE
- [Ronin Thunder Veiler (Perun's Fart)](colosseum-d/colosseum-d-032-art/) — `colosseum-d-032` — HOUSED-IN-PALACE
- [Ronin Inspector Blade (AMSI.fail)](colosseum-d/colosseum-d-033-amsi-fail/) — `colosseum-d-033` — HOUSED-IN-PALACE
- [Ronin Eye Veiler (EtwPatcher)](colosseum-d/colosseum-d-034-etwpatcher/) — `colosseum-d-034` — HOUSED-IN-PALACE
- [Ronin Sandstorm Blade (EDRSandblast)](colosseum-d/colosseum-d-035-edrsandblast/) — `colosseum-d-035` — HOUSED-IN-PALACE
- [Ronin Rear Blade (Backstab)](colosseum-d/colosseum-d-036-backstab/) — `colosseum-d-036` — HOUSED-IN-PALACE
- [Ronin Ledger Smith (Terminus)](colosseum-d/colosseum-d-037-terminus/) — `colosseum-d-037` — HOUSED-IN-PALACE
- [Ronin Doorway Scout (Spartacus)](colosseum-d/colosseum-d-038-art/) — `colosseum-d-038` — HOUSED-IN-PALACE
- [Ronin Quiet Thief (Robber)](colosseum-d/colosseum-d-039-robber/) — `colosseum-d-039` — HOUSED-IN-PALACE
- [Ronin Pipe Scout (PipeViewer)](colosseum-d/colosseum-d-040-pipeviewer/) — `colosseum-d-040` — HOUSED-IN-PALACE
- [Ronin Deep-Pipe Scout (NamedPipeProwler)](colosseum-d/colosseum-d-041-prowler/) — `colosseum-d-041` — NO-SOURCE
- [Ronin Serpent Ferryman (SSH-Snake)](colosseum-d/colosseum-d-042-ssh-snake/) — `colosseum-d-042` — HOUSED-IN-PALACE
- [Ronin Keychain Thief (ssh-agent-hijack)](colosseum-d/colosseum-d-043-ssh-agent-hijack/) — `colosseum-d-043` — HOUSED-IN-PALACE
- [Ronin Granary Scout (showmount / nfspy)](colosseum-d/colosseum-d-044-showmount/) — `colosseum-d-044` — HOUSED-IN-PALACE

## Wing: colosseum-e

- [Ronin Cloud Cartographer (ROADtools)](colosseum-e/colosseum-e-001-roadtools/) — `colosseum-e-001` — HOUSED-IN-PALACE
- [Ronin Graph Ferryman (GraphRunner)](colosseum-e/colosseum-e-002-graphrunner/) — `colosseum-e-002` — HOUSED-IN-PALACE
- [Ronin Cloud Smith (AADInternals)](colosseum-e/colosseum-e-003-aadinternals/) — `colosseum-e-003` — HOUSED-IN-PALACE
- [Ronin Token Gatekeeper (TokenTactics)](colosseum-e/colosseum-e-004-tokentactics/) — `colosseum-e-004` — HOUSED-IN-PALACE
- [Ronin Letter Reaper (MailSniper)](colosseum-e/colosseum-e-005-mailsniper/) — `colosseum-e-005` — HOUSED-IN-PALACE
- [Ronin Letter Blade (Ruler)](colosseum-e/colosseum-e-006-ruler/) — `colosseum-e-006` — HOUSED-IN-PALACE
- [Ronin Cloud Standard (MAAD-AF)](colosseum-e/colosseum-e-007-maad-af/) — `colosseum-e-007` — HOUSED-IN-PALACE
- [Ronin Fine-Rain Scout (o365spray)](colosseum-e/colosseum-e-008-o365spray/) — `colosseum-e-008` — HOUSED-IN-PALACE
- [Ronin Second-Gate Scout (MFASweep)](colosseum-e/colosseum-e-009-mfasweep/) — `colosseum-e-009` — HOUSED-IN-PALACE
- [Ronin Sky Scout (SkyArk)](colosseum-e/colosseum-e-010-skyark/) — `colosseum-e-010` — HOUSED-IN-PALACE
- [Ronin River Standard (Pacu)](colosseum-e/colosseum-e-011-pacu/) — `colosseum-e-011` — HOUSED-IN-PALACE
- [Ronin Many-Clouds Scout (ScoutSuite)](colosseum-e/colosseum-e-012-scoutsuite/) — `colosseum-e-012` — HOUSED-IN-PALACE
- [Ronin Cloud Hound (CloudFox)](colosseum-e/colosseum-e-013-cloudfox/) — `colosseum-e-013` — HOUSED-IN-PALACE
- [Ronin Cloud Watchman (Prowler)](colosseum-e/colosseum-e-014-prowler/) — `colosseum-e-014` — DEFERRED
- [Ronin Console Gatekeeper (aws_consoler)](colosseum-e/colosseum-e-015-aws-consoler/) — `colosseum-e-015` — HOUSED-IN-PALACE
- [Ronin Open-Sky Scout (CloudEnum)](colosseum-e/colosseum-e-016-cloudenum/) — `colosseum-e-016` — HOUSED-IN-PALACE
- [Ronin Bucket Harvester (S3Scanner)](colosseum-e/colosseum-e-017-s3scanner/) — `colosseum-e-017` — HOUSED-IN-PALACE

## Wing: colosseum-f

- [Ronin Query Blade (GraphQLmap / Clairvoyance)](colosseum-f/colosseum-f-001-clairvoyance/) — `colosseum-f-001` — HOUSED-IN-PALACE
- [Ronin Query Scout (InQL)](colosseum-f/colosseum-f-002-inql/) — `colosseum-f-002` — HOUSED-IN-PALACE
- [Ronin Volley Blade (BatchQL)](colosseum-f/colosseum-f-003-batchql/) — `colosseum-f-003` — HOUSED-IN-PALACE
- [Ronin Query Watchman (GraphQL-Cop)](colosseum-f/colosseum-f-004-graphql-cop/) — `colosseum-f-004` — HOUSED-IN-PALACE
- [Ronin Token Locksmith (jwt_tool)](colosseum-f/colosseum-f-005-jwt-tool/) — `colosseum-f-005` — HOUSED-IN-PALACE
- [Ronin Hidden-Road Scout (Kiterunner)](colosseum-f/colosseum-f-006-kiterunner/) — `colosseum-f-006` — HOUSED-IN-PALACE
- [Ronin Hidden-Param Scout (Arjun)](colosseum-f/colosseum-f-007-arjun/) — `colosseum-f-007` — HOUSED-IN-PALACE
- [Ronin Command Blade (Commix)](colosseum-f/colosseum-f-008-commix/) — `colosseum-f-008` — HOUSED-IN-PALACE
- [Ronin Filepath Blade (LFISuite / Kadimus)](colosseum-f/colosseum-f-009-lfisuite-kadimus/) — `colosseum-f-009` — HOUSED-IN-PALACE
- [Ronin Script Blade (XSStrike)](colosseum-f/colosseum-f-010-xsstrike/) — `colosseum-f-010` — HOUSED-IN-PALACE
- [Ronin Permission Scout (Autorize)](colosseum-f/colosseum-f-011-autorize/) — `colosseum-f-011` — HOUSED-IN-PALACE
- [Ronin Storm Blade (Turbo Intruder)](colosseum-f/colosseum-f-012-turbo-intruder/) — `colosseum-f-012` — HOUSED-IN-PALACE
- [Ronin Template Blade (SSTImap / Tplmap)](colosseum-f/colosseum-f-013-sstimap/) — `colosseum-f-013` — HOUSED-IN-PALACE
- [Ronin Loose-Cellar Blade (NoSQLMap / nosqli)](colosseum-f/colosseum-f-014-nosqlmap/) — `colosseum-f-014` — HOUSED-IN-PALACE
- [Ronin Directory Blade (LDAPFragger)](colosseum-f/colosseum-f-015-ldapfragger/) — `colosseum-f-015` — HOUSED-IN-PALACE
- [Ronin Scroll Blade (XXEinjector)](colosseum-f/colosseum-f-016-xxeinjector/) — `colosseum-f-016` — HOUSED-IN-PALACE
- [Ronin Branch Shaker (ppfuzz)](colosseum-f/colosseum-f-017-ppfuzz/) — `colosseum-f-017` — HOUSED-IN-PALACE
- [Ronin Borrowed Ferryman (Gopherus / SSRFmap)](colosseum-f/colosseum-f-018-ssrfmap/) — `colosseum-f-018` — HOUSED-IN-PALACE
- [Ronin Hidden-Cargo Ferryman (HTTP Request Smuggler / smuggler.py)](colosseum-f/colosseum-f-019-http-request-smuggler/) — `colosseum-f-019` — HOUSED-IN-PALACE
- [Ronin Passport Gatekeeper (SAMLRaider)](colosseum-f/colosseum-f-020-samlraider/) — `colosseum-f-020` — HOUSED-IN-PALACE
- [Ronin Covenant Gatekeeper (OAuth-Tester / Burp OAuth scanner)](colosseum-f/colosseum-f-021-burp-oauth-scanner/) — `colosseum-f-021` — HOUSED-IN-PALACE
- [Ronin Crossroads Scout (Corsy / CORScanner)](colosseum-f/colosseum-f-022-corsy-corscanner/) — `colosseum-f-022` — HOUSED-IN-PALACE
- [Ronin Messenger Watchman (PostMessage-Tracker)](colosseum-f/colosseum-f-023-postmessage-tracker/) — `colosseum-f-023` — HOUSED-IN-PALACE
- [Ronin Exposed-Store Harvester (git-dumper / GitTools)](colosseum-f/colosseum-f-024-git-dumper/) — `colosseum-f-024` — HOUSED-IN-PALACE
- [Ronin Leavings Harvester (ds_store_exp)](colosseum-f/colosseum-f-025-ds-store-exp/) — `colosseum-f-025` — HOUSED-IN-PALACE
- [Ronin Vacant-Lot Blade (Subzy / subjack)](colosseum-f/colosseum-f-026-subjack/) — `colosseum-f-026` — HOUSED-IN-PALACE
- [Ronin Wall Veiler (BypassWAF)](colosseum-f/colosseum-f-027-bypasswaf/) — `colosseum-f-027` — HOUSED-IN-PALACE
- [Ronin Wall Scout (wafw00f)](colosseum-f/colosseum-f-028-wafw00f/) — `colosseum-f-028` — HOUSED-IN-PALACE
- [Ronin Deep-Well Harvester (ParamMiner)](colosseum-f/colosseum-f-029-paramminer/) — `colosseum-f-029` — HOUSED-IN-PALACE
- [Ronin Rebinding Ferryman (Singularity of Origin)](colosseum-f/colosseum-f-030-singularity/) — `colosseum-f-030` — HOUSED-IN-PALACE
- [Ronin Shadow Servant (ShadowWorkers)](colosseum-f/colosseum-f-031-shadowworkers/) — `colosseum-f-031` — HOUSED-IN-PALACE
- [Ronin Gadget Smith (ysoserial)](colosseum-f/colosseum-f-032-ysoserial/) — `colosseum-f-032` — HOUSED-IN-PALACE
- [Ronin Chain Smith (ysoserial.net)](colosseum-f/colosseum-f-033-ysoserial-net/) — `colosseum-f-033` — HOUSED-IN-PALACE
- [Ronin Pearl-Chain Smith (phpggc)](colosseum-f/colosseum-f-034-phpggc/) — `colosseum-f-034` — HOUSED-IN-PALACE
- [Ronin Marshal Smith (marshalsec)](colosseum-f/colosseum-f-035-marshalsec/) — `colosseum-f-035` — HOUSED-IN-PALACE
- [Ronin State Locksmith (Blacklist3r / ViewGen)](colosseum-f/colosseum-f-036-blacklist3r/) — `colosseum-f-036` — HOUSED-IN-PALACE
- [Ronin Rogue-Host Blade (redis-rogue-server / RedisWriteFile)](colosseum-f/colosseum-f-037-redis-rogue-server-rediswritefile/) — `colosseum-f-037` — HOUSED-IN-PALACE

## Wing: colosseum-g

- [Ronin Deep-Digging Harvester (TruffleHog)](colosseum-g/colosseum-g-001-trufflehog/) — `colosseum-g-001` — DEFERRED
- [Ronin Leak Watchman (Gitleaks)](colosseum-g/colosseum-g-002-gitleaks/) — `colosseum-g-002` — HOUSED-IN-PALACE
- [Ronin Forge Scout (GitRob)](colosseum-g/colosseum-g-003-gitrob/) — `colosseum-g-003` — HOUSED-IN-PALACE
- [Ronin Namesake Blade (Confused)](colosseum-g/colosseum-g-004-confused/) — `colosseum-g-004` — HOUSED-IN-PALACE

## Wing: colosseum-h

- [Ronin Harbor Blade (Peirates)](colosseum-h/colosseum-h-001-peirates/) — `colosseum-h-001` — HOUSED-IN-PALACE
- [Ronin Crate Smith (CDK)](colosseum-h/colosseum-h-002-cdk/) — `colosseum-h-002` — HOUSED-IN-PALACE
- [Ronin Harbor Huntsman (kube-hunter)](colosseum-h/colosseum-h-003-kube-hunter/) — `colosseum-h-003` — HOUSED-IN-PALACE
- [Ronin Deep-Crate Scout (deepce)](colosseum-h/colosseum-h-004-deepce/) — `colosseum-h-004` — HOUSED-IN-PALACE
- [Ronin Crate Watchman (CDK-Zero / amicontained)](colosseum-h/colosseum-h-005-cdk/) — `colosseum-h-005` — HOUSED-IN-PALACE
- [Ronin Harbor Watchman (trivy-operator)](colosseum-h/colosseum-h-006-trivy-operator/) — `colosseum-h-006` — HOUSED-IN-PALACE
- [Ronin Cluster Watchman (Kubescape)](colosseum-h/colosseum-h-007-kubescape/) — `colosseum-h-007` — DEFERRED
- [Ronin Registry Ferryman (ORAS)](colosseum-h/colosseum-h-008-oras/) — `colosseum-h-008` — HOUSED-IN-PALACE
- [Ronin Image Smith (crane)](colosseum-h/colosseum-h-009-crane/) — `colosseum-h-009` — HOUSED-IN-PALACE
- [Ronin Runner Blade (Gato / Gato-X)](colosseum-h/colosseum-h-010-gato-x/) — `colosseum-h-010` — HOUSED-IN-PALACE
- [Ronin Cache Blade (Pipeline-Goat / Cacheract)](colosseum-h/colosseum-h-011-pipeline-goat-cacheract/) — `colosseum-h-011` — DEFERRED
- [Ronin Stores Watchman (Dependency-Check / OSV-Scanner)](colosseum-h/colosseum-h-012-dependency-check/) — `colosseum-h-012` — HOUSED-IN-PALACE
- [Ronin Honest Sealer (Cosign / Rekor (audit mode))](colosseum-h/colosseum-h-013-cosign/) — `colosseum-h-013` — HOUSED-IN-PALACE

## Wing: colosseum-i

- [Ronin Whole-Estate Scout (PEASS-ng)](colosseum-i/colosseum-i-001-peass-ng/) — `colosseum-i-001` — HOUSED-IN-PALACE
- [Ronin Field Scout (LinEnum)](colosseum-i/colosseum-i-002-linenum/) — `colosseum-i-002` — HOUSED-IN-PALACE
- [Ronin Smart Field Scout (LSE)](colosseum-i/colosseum-i-003-marshalsec/) — `colosseum-i-003` — HOUSED-IN-PALACE
- [Ronin Patient Watchman (pspy)](colosseum-i/colosseum-i-004-pspy/) — `colosseum-i-004` — HOUSED-IN-PALACE
- [Ronin Inside Blade (Traitor)](colosseum-i/colosseum-i-005-traitor/) — `colosseum-i-005` — HOUSED-IN-PALACE
- [Ronin Master's-Key Blade (Sudomy / Sudo_Killer)](colosseum-i/colosseum-i-006-sudo-killer/) — `colosseum-i-006` — HOUSED-IN-PALACE
- [Ronin Chain Locksmith (Chainbreaker)](colosseum-i/colosseum-i-007-chainbreaker/) — `colosseum-i-007` — PENDING
- [Ronin Orchard Smith (SwiftBelt)](colosseum-i/colosseum-i-008-swiftbelt/) — `colosseum-i-008` — HOUSED-IN-PALACE
- [Ronin Hearth Reaper (LaZagne)](colosseum-i/colosseum-i-009-lazagne/) — `colosseum-i-009` — HOUSED-IN-PALACE
- [Ronin Browser Reaper (HackBrowserData / SharpChromium)](colosseum-i/colosseum-i-010-hackbrowserdata/) — `colosseum-i-010` — PENDING
- [Ronin Strongbox Reaper (KeeThief / KeeFarce)](colosseum-i/colosseum-i-011-keethief-keefarce/) — `colosseum-i-011` — PENDING
- [Ronin Gentle Reaper (Mimikittenz / SharpDPAPI)](colosseum-i/colosseum-i-012-sharpdpapi/) — `colosseum-i-012` — PENDING
- [Ronin Needle Blade (linux-inject / dlinject)](colosseum-i/colosseum-i-013-dlinject/) — `colosseum-i-013` — PENDING
- [Ronin Root Veiler (Diamorphine / Reptile)](colosseum-i/colosseum-i-014-diamorphine/) — `colosseum-i-014` — PENDING
- [Ronin Kernel Watchman (bpftool / Tracee / eBPF-Kit)](colosseum-i/colosseum-i-015-bpftool/) — `colosseum-i-015` — PENDING

## Wing: colosseum-j

- [Ronin Tunnel Ferryman (Ligolo-ng)](colosseum-j/colosseum-j-001-ligolo-ng/) — `colosseum-j-001` — PENDING
- [Ronin Stone Ferryman (Chisel)](colosseum-j/colosseum-j-002-chisel/) — `colosseum-j-002` — PENDING
- [Ronin Loom Ferryman (sshuttle)](colosseum-j/colosseum-j-003-sshuttle/) — `colosseum-j-003` — PENDING
- [Ronin Low-Road Blade (Yersinia)](colosseum-j/colosseum-j-004-yersinia/) — `colosseum-j-004` — PENDING
- [Ronin River Ferryman (bettercap)](colosseum-j/colosseum-j-005-bettercap/) — `colosseum-j-005` — PENDING
- [Ronin Net Ferryman (Ettercap)](colosseum-j/colosseum-j-006-bettercap/) — `colosseum-j-006` — PENDING
- [Ronin Face Veiler (macchanger)](colosseum-j/colosseum-j-007-macchanger/) — `colosseum-j-007` — HOUSED-IN-PALACE
- [Ronin Packet Smith (Scapy (infrastructure))](colosseum-j/colosseum-j-008-scapy-infrastructure/) — `colosseum-j-008` — PENDING
- [Ronin Gate-Road Scout (ike-scan)](colosseum-j/colosseum-j-009-ike-scan/) — `colosseum-j-009` — PENDING
- [Ronin Quiet-String Scout (SNMPwn / onesixtyone)](colosseum-j/colosseum-j-010-onesixtyone/) — `colosseum-j-010` — PENDING
- [Ronin Village Scout (arp-scan)](colosseum-j/colosseum-j-011-arp-scan/) — `colosseum-j-011` — PENDING
- [Ronin Name Scout (fierce)](colosseum-j/colosseum-j-012-fierce/) — `colosseum-j-012` — HOUSED-IN-PALACE
- [Ronin Deep-Name Scout (dnsrecon)](colosseum-j/colosseum-j-013-dnsrecon/) — `colosseum-j-013` — PENDING
- [Ronin Sixth-Road Smith (THC-IPv6)](colosseum-j/colosseum-j-014-thc-ipv6/) — `colosseum-j-014` — PENDING
- [Ronin False-Signpost Ferryman (EvilDNS / dnschef)](colosseum-j/colosseum-j-015-dnschef/) — `colosseum-j-015` — PENDING
- [Ronin Border Cartographer (BGPSim / GoBGP)](colosseum-j/colosseum-j-016-bgpsim/) — `colosseum-j-016` — PENDING

## Wing: colosseum-k

- [Ronin Air Locksmith (Aircrack-ng)](colosseum-k/colosseum-k-001-aircrack-ng/) — `colosseum-k-001` — PENDING
- [Ronin Handshake Harvester (hcxdumptool)](colosseum-k/colosseum-k-002-hcxdumptool/) — `colosseum-k-002` — PENDING
- [Ronin False-Beacon Herald (Wifiphisher / EAPHammer)](colosseum-k/colosseum-k-003-wifiphisher/) — `colosseum-k-003` — PENDING
- [Ronin Wave Smith (GNU Radio)](colosseum-k/colosseum-k-004-gnuradio/) — `colosseum-k-004` — PENDING
- [Ronin Wave Scout (Universal Radio Hacker)](colosseum-k/colosseum-k-005-universal-radio-hacker/) — `colosseum-k-005` — PENDING
- [Ronin Emanation Watchman (TempestSDR)](colosseum-k/colosseum-k-006-tempestsdr/) — `colosseum-k-006` — PENDING
- [Ronin Sky-Fall Harvester (SatDump)](colosseum-k/colosseum-k-007-satdump/) — `colosseum-k-007` — PENDING
- [Ronin Sky-Lane Watchman (Dump1090)](colosseum-k/colosseum-k-008-dump1090/) — `colosseum-k-008` — PENDING
- [Ronin High-Orbit Harvester (gr-iridium)](colosseum-k/colosseum-k-009-gr-iridium/) — `colosseum-k-009` — PENDING
- [Ronin Sea-Lane Watchman (AIS-catcher)](colosseum-k/colosseum-k-010-ais-catcher/) — `colosseum-k-010` — PENDING
- [Ronin Meter Watchman (rtl-amr)](colosseum-k/colosseum-k-011-rtlamr/) — `colosseum-k-011` — PENDING
- [Ronin False-Star Smith (gps-sdr-sim (shielded lab only))](colosseum-k/colosseum-k-012-gps-sdr-sim/) — `colosseum-k-012` — HOUSED-IN-PALACE

## Wing: colosseum-l

- [Ronin Pocket Examiner (MobSF)](colosseum-l/colosseum-l-001-mobsf/) — `colosseum-l-001` — PENDING
- [Ronin Deft Needle (Frida)](colosseum-l/colosseum-l-002-frida/) — `colosseum-l-002` — PENDING
- [Ronin Pocket Scout (Objection)](colosseum-l/colosseum-l-003-objection/) — `colosseum-l-003` — PENDING

## Wing: colosseum-m

- [Ronin Mill Blade (ISF)](colosseum-m/colosseum-m-001-isf/) — `colosseum-m-001` — HOUSED-IN-PALACE
- [Ronin Mill Scout (PLCScan)](colosseum-m/colosseum-m-002-plcscan/) — `colosseum-m-002` — HOUSED-IN-PALACE
- [Ronin Hall Smith (BAC0)](colosseum-m/colosseum-m-003-bac0/) — `colosseum-m-003` — PENDING
- [Ronin Hall Scout (KNXmap)](colosseum-m/colosseum-m-004-knxmap/) — `colosseum-m-004` — PENDING

## Wing: colosseum-o

- [Ronin Many-Doors Ferryman (DET)](colosseum-o/colosseum-o-001-det/) — `colosseum-o-001` — PENDING
- [Ronin Parcel Ferryman (PyExfil)](colosseum-o/colosseum-o-002-pyexfil/) — `colosseum-o-002` — PENDING
- [Ronin Name-Road Ferryman (dnscat2)](colosseum-o/colosseum-o-003-dnscat2/) — `colosseum-o-003` — PENDING
- [Ronin Sealed-Name Ferryman (godoh)](colosseum-o/colosseum-o-004-godoh/) — `colosseum-o-004` — HOUSED-IN-PALACE
- [Ronin Ink Veiler (Steghide)](colosseum-o/colosseum-o-005-steghide/) — `colosseum-o-005` — HOUSED-IN-PALACE
- [Ronin Cloak Veiler (Cloakify)](colosseum-o/colosseum-o-006-cloakify/) — `colosseum-o-006` — HOUSED-IN-PALACE
- [Ronin Soundless Ferryman (quiet)](colosseum-o/colosseum-o-007-quiet/) — `colosseum-o-007` — HOUSED-IN-PALACE
- [Ronin Sound Ferryman (ggwave)](colosseum-o/colosseum-o-008-ggwave/) — `colosseum-o-008` — HOUSED-IN-PALACE

## Wing: colosseum-p

- [Ronin Tireless Shaker (AFL++)](colosseum-p/colosseum-p-001-aflplusplus/) — `colosseum-p-001` — PENDING
- [Ronin Patient Shaker (honggfuzz)](colosseum-p/colosseum-p-002-honggfuzz/) — `colosseum-p-002` — PENDING
- [Ronin Shaker Smith (LibAFL)](colosseum-p/colosseum-p-003-libafl/) — `colosseum-p-003` — PENDING

## Wing: colosseum-q

- [Ronin Wide Harvester (SpiderFoot)](colosseum-q/colosseum-q-001-spiderfoot/) — `colosseum-q-001` — PENDING
- [Ronin Web Cartographer (Maltego CE)](colosseum-q/colosseum-q-002-maltego-ce/) — `colosseum-q-002` — OBTAIN-PENDING
- [Ronin Alias Hound (Maigret)](colosseum-q/colosseum-q-003-maigret/) — `colosseum-q-003` — PENDING
- [Ronin Patient Hound (Sherlock)](colosseum-q/colosseum-q-004-sherlock/) — `colosseum-q-004` — HOUSED-IN-PALACE

## Wing: colosseum-r

- [Ronin False-Gate Herald (Evilginx)](colosseum-r/colosseum-r-001-evilginx/) — `colosseum-r-001` — PENDING
- [Ronin Campaign Herald (GoPhish)](colosseum-r/colosseum-r-002-gophish/) — `colosseum-r-002` — PENDING
- [Ronin Face Maskmaker (FaceFusion)](colosseum-r/colosseum-r-003-facefusion/) — `colosseum-r-003` — PENDING
- [Ronin Voice Maskmaker (RVC)](colosseum-r/colosseum-r-004-rvc/) — `colosseum-r-004` — PENDING
- [Ronin Living Maskmaker (DeepFaceLive)](colosseum-r/colosseum-r-005-deepfacelive/) — `colosseum-r-005` — PENDING
- [Ronin Road Interpreter (Bob)](colosseum-r/colosseum-r-006-bob/) — `colosseum-r-006` — PENDING

## Wing: colosseum-s

- [Ronin Herd Shepherd (PowerCLI / vCenter tools)](colosseum-s/colosseum-s-001-powercli-vcenter-tools/) — `colosseum-s-001` — OBTAIN-PENDING
- [Ronin Basement Gatekeeper (ipmitool / BMC audit scripts)](colosseum-s/colosseum-s-002-ipmitool/) — `colosseum-s-002` — PENDING
- [Ronin Paper Blade (PRET)](colosseum-s/colosseum-s-003-pret/) — `colosseum-s-003` — PENDING
- [Ronin Voice-Road Scout (SIPVicious)](colosseum-s/colosseum-s-004-sipvicious/) — `colosseum-s-004` — PENDING
- [Ronin Image Examiner (DICOM tools / PyDicom)](colosseum-s/colosseum-s-005-pydicom/) — `colosseum-s-005` — PENDING
- [Ronin Clinic Interpreter (HL7apy)](colosseum-s/colosseum-s-006-hl7apy/) — `colosseum-s-006` — PENDING
- [Ronin Counting-House Blade (PyRFC / Bizploit / Meta-SAP)](colosseum-s/colosseum-s-007-pyrfc-bizploit-meta-sap/) — `colosseum-s-007` — PENDING
- [Ronin Coin-Road Interpreter (ISO8583 tools / PyISO8583)](colosseum-s/colosseum-s-008-pyiso8583/) — `colosseum-s-008` — PENDING
- [Ronin Iron-Hall Scout (Nmap NSE mainframe scripts)](colosseum-s/colosseum-s-009-nmap-nse-mainframe/) — `colosseum-s-009` — PENDING
- [Ronin Iron-Hall Blade (TShOcker)](colosseum-s/colosseum-s-010-tshocker/) — `colosseum-s-010` — PENDING

## Wing: colosseum-t

- [Ronin Badge Locksmith (Proxmark3 (Iceman))](colosseum-t/colosseum-t-001-proxmark3-iceman/) — `colosseum-t-001` — PENDING
- [Ronin Pulse Watchman (ChipWhisperer)](colosseum-t/colosseum-t-002-chipwhisperer/) — `colosseum-t-002` — PENDING
- [Ronin Chip Smith (OpenOCD)](colosseum-t/colosseum-t-003-openocd/) — `colosseum-t-003` — PENDING
- [Ronin Firmware Smith (Flashrom)](colosseum-t/colosseum-t-004-flashrom/) — `colosseum-t-004` — PENDING
- [Ronin Signal Watchman (PulseView / sigrok)](colosseum-t/colosseum-t-005-pulseview-sigrok/) — `colosseum-t-005` — PENDING
- [Ronin Bench Ferryman (Bus Pirate / Shikra)](colosseum-t/colosseum-t-006-bus-pirate/) — `colosseum-t-006` — PENDING
- [Ronin Direct Blade (PCILeech)](colosseum-t/colosseum-t-007-pcileech/) — `colosseum-t-007` — PENDING
- [Ronin Plug Blade (P4wnP1 A.L.O.A.)](colosseum-t/colosseum-t-008-p4wnp1/) — `colosseum-t-008` — PENDING
- [Ronin Keystroke Blade (Hak5 (Rubber Ducky / Bash Bunny))](colosseum-t/colosseum-t-009-hak5/) — `colosseum-t-009` — HOUSED-IN-PALACE
- [Ronin Poison-Plug Blade (PoisonTap)](colosseum-t/colosseum-t-010-poisontap/) — `colosseum-t-010` — PENDING
- [Ronin Tag Locksmith (RFIDler)](colosseum-t/colosseum-t-011-rfidler/) — `colosseum-t-011` — PENDING
- [Ronin Touch Ferryman (NFCGate)](colosseum-t/colosseum-t-012-nfcgate/) — `colosseum-t-012` — PENDING
- [Ronin Kite Shepherd (MAVProxy)](colosseum-t/colosseum-t-013-mavproxy/) — `colosseum-t-013` — PENDING
- [Ronin Kite Watchman (DJI DroneID-Receiver)](colosseum-t/colosseum-t-014-dji-droneid-receiver/) — `colosseum-t-014` — PENDING
- [Ronin Cart Smith (can-utils)](colosseum-t/colosseum-t-015-can-utils/) — `colosseum-t-015` — PENDING
- [Ronin Cart Scout (CaringCaribou)](colosseum-t/colosseum-t-016-caringcaribou/) — `colosseum-t-016` — PENDING
- [Ronin Practice-Cart Smith (Kayak / UDSim)](colosseum-t/colosseum-t-017-kayak-udsim/) — `colosseum-t-017` — PENDING
- [Ronin Hammer Blade (rowhammer-test / TRRespass)](colosseum-t/colosseum-t-018-rowhammer-test-trrespass/) — `colosseum-t-018` — PENDING

## Wing: colosseum-u

- [Ronin Trial-House Mason (DetectionLab)](colosseum-u/colosseum-u-001-detectionlab/) — `colosseum-u-001` — PENDING
- [Ronin Layered Watchman (Security Onion)](colosseum-u/colosseum-u-002-security-onion/) — `colosseum-u-002` — PENDING
- [Ronin Tower Mason (srsRAN / Open5GS)](colosseum-u/colosseum-u-003-open5gs/) — `colosseum-u-003` — PENDING
- [Ronin Signal Blade (SigPloit)](colosseum-u/colosseum-u-004-sigploit/) — `colosseum-u-004` — HOUSED-IN-PALACE
- [Ronin Servant Scout (ROS-PenTesting / ROS2-Security-Tools)](colosseum-u/colosseum-u-005-ros-pentesting-ros2-security-tools/) — `colosseum-u-005` — PENDING
- [Ronin Grid Mason (GridLAB-D)](colosseum-u/colosseum-u-006-gridlab-d/) — `colosseum-u-006` — PENDING

## Wing: colosseum-v

- [Ronin Seal-Number Locksmith (RsaCtfTool)](colosseum-v/colosseum-v-001-rsactftool/) — `colosseum-v-001` — PENDING
- [Ronin Padding Locksmith (PadBuster)](colosseum-v/colosseum-v-002-padbuster/) — `colosseum-v-002` — HOUSED-IN-PALACE
- [Ronin Dice Locksmith (Untwister)](colosseum-v/colosseum-v-003-untwister/) — `colosseum-v-003` — HOUSED-IN-PALACE
- [Ronin Logic Smith (Z3 (infrastructure))](colosseum-v/colosseum-v-004-z3-infrastructure/) — `colosseum-v-004` — PENDING
- [Ronin Post-Quantum Gatekeeper (OQS-OpenSSL)](colosseum-v/colosseum-v-005-oqs-openssl/) — `colosseum-v-005` — PENDING
- [Ronin Foundation Examiner (CHIPSEC)](colosseum-v/colosseum-v-006-chipsec/) — `colosseum-v-006` — PENDING
- [Ronin Honey Scout (Honeyscanner)](colosseum-v/colosseum-v-007-honeyscanner/) — `colosseum-v-007` — PENDING
- [Ronin Contract Examiner (Slither)](colosseum-v/colosseum-v-008-slither/) — `colosseum-v-008` — PENDING
- [Ronin Contract Smith (Foundry)](colosseum-v/colosseum-v-009-foundry/) — `colosseum-v-009` — PENDING
- [Ronin Deep Contract Examiner (Mythril)](colosseum-v/colosseum-v-010-mythril/) — `colosseum-v-010` — HOUSED-IN-PALACE
- [Ronin Extension Examiner (CRXcavator)](colosseum-v/colosseum-v-011-crxcavator/) — `colosseum-v-011` — HOUSED-IN-PALACE
- [Ronin Extension Anatomist (ExtAnalysis)](colosseum-v/colosseum-v-012-extanalysis/) — `colosseum-v-012` — HOUSED-IN-PALACE
- [Ronin Assembly Dismantler (dnSpyEx / ILSpy)](colosseum-v/colosseum-v-013-dnspyex/) — `colosseum-v-013` — PENDING
- [Ronin Bundle Smith (asar)](colosseum-v/colosseum-v-014-asar/) — `colosseum-v-014` — PENDING
- [Ronin Memory Diver (Volatility 3)](colosseum-v/colosseum-v-015-volatility3/) — `colosseum-v-015` — PENDING
- [Ronin Registry Diver (RegRipper / samdump2)](colosseum-v/colosseum-v-016-regripper/) — `colosseum-v-016` — PENDING
- [Ronin Moat Ferryman (air-gap covert-channel PoCs (research))](colosseum-v/colosseum-v-017-air-gap-covert-channel-pocs-research/) — `colosseum-v-017` — SOURCED
- [Ronin Lamp Watchman (LED/optical PoCs (research))](colosseum-v/colosseum-v-018-led-optical-pocs-research/) — `colosseum-v-018` — SOURCED
- [Ronin Canvas Diver (GPU memory dump PoCs (research))](colosseum-v/colosseum-v-019-gpu-memory-dump-pocs-research/) — `colosseum-v-019` — HOUSED-IN-PALACE
- [Ronin Ward Interpreter (CareLink/Medtronic decoders (lab research))](colosseum-v/colosseum-v-020-carelink-medtronic-decoders-lab-research/) — `colosseum-v-020` — HOUSED-IN-PALACE
- [Ronin Quantum-Key Smith (OpenQKD harnesses (category))](colosseum-v/colosseum-v-021-openqkd-harnesses-category/) — `colosseum-v-021` — HOUSED-IN-PALACE

## Wing: companions

- [Ronin Inner-Crate Watchman (amicontained (companion of CDK-Zero slot))](companions/extra-amicontained-amicontained/) — `extra-amicontained` — PENDING
- [Ronin Quarry Examiner (open·kritt)](companions/extra-openkritt-open-kritt/) — `extra-openkritt` — HOUSED-IN-PALACE
- [Ronin Many-Hammer Blade (TRRespass (companion of rowhammer-test slot))](companions/extra-trrespass-trrespass/) — `extra-trrespass` — PENDING

Snapshots are HEAD trees via the Git Data API (byte-identical, verified per room); full commit history remains at each upstream. The 19 individual mirror repos created earlier under ronininc remain untouched pending the owner's ruling.
